# Convex Functions契約定義書

**プロジェクト**: バドミントン大会運営システム  
**作成日**: 2025-09-07  
**技術**: Convex Functions + TypeScript

## 概要

バドミントン大会運営システムの全API契約をConvex Functions形式で定義。各機能要件に対応するfunction仕様を詳記。

## API カテゴリ

### 1. Tournament Management (大会管理)
### 2. Player Management (参加者管理)  
### 3. Match Management (試合管理)
### 4. Schedule Management (スケジュール管理)
### 5. Real-time Updates (リアルタイム更新)

---

## 1. Tournament Management

### 1.1 createTournament (大会作成)

**Type**: Mutation  
**Purpose**: 新規大会を作成

```typescript
// convex/tournaments.ts
export const createTournament = mutation({
  args: {
    name: v.string(),
    description: v.optional(v.string()),
    organizer: v.string(),
    eventDate: v.number(),
    registrationStart: v.number(),
    registrationEnd: v.number(),
    maxParticipants: v.number(),
    courtCount: v.number(),
    matchDuration: v.number(),
    breakDuration: v.number()
  },
  handler: async (ctx, args) => {
    // Validation
    if (args.registrationStart >= args.registrationEnd) {
      throw new Error("Registration start must be before end");
    }
    if (args.registrationEnd >= args.eventDate) {
      throw new Error("Registration must end before event date");
    }
    if (args.maxParticipants < 4 || args.maxParticipants > 128) {
      throw new Error("Max participants must be between 4 and 128");
    }
    
    const tournamentId = await ctx.db.insert("tournament", {
      ...args,
      status: "draft",
      currentParticipants: 0,
      createdAt: Date.now(),
      updatedAt: Date.now()
    });
    
    return tournamentId;
  }
});
```

### 1.2 getTournament (大会詳細取得)

**Type**: Query  
**Purpose**: 大会詳細情報を取得

```typescript
export const getTournament = query({
  args: { tournamentId: v.id("tournament") },
  handler: async (ctx, args) => {
    const tournament = await ctx.db.get(args.tournamentId);
    if (!tournament) {
      throw new Error("Tournament not found");
    }
    return tournament;
  }
});
```

### 1.3 updateTournamentStatus (大会状態更新)

**Type**: Mutation  
**Purpose**: 大会状態を更新（受付開始、進行中、完了など）

```typescript
export const updateTournamentStatus = mutation({
  args: {
    tournamentId: v.id("tournament"),
    status: v.union(
      v.literal("draft"),
      v.literal("registration"),
      v.literal("preparing"), 
      v.literal("in_progress"),
      v.literal("completed"),
      v.literal("cancelled")
    )
  },
  handler: async (ctx, args) => {
    await ctx.db.patch(args.tournamentId, {
      status: args.status,
      updatedAt: Date.now()
    });
    return { success: true };
  }
});
```

---

## 2. Player Management

### 2.1 registerPlayer (参加者登録)

**Type**: Mutation  
**Purpose**: 大会への参加申込み

```typescript
// convex/players.ts  
export const registerPlayer = mutation({
  args: {
    tournamentId: v.id("tournament"),
    name: v.string(),
    email: v.string(),
    phone: v.optional(v.string()),
    skillLevel: v.optional(v.union(
      v.literal("beginner"),
      v.literal("intermediate"), 
      v.literal("advanced")
    )),
    notes: v.optional(v.string())
  },
  handler: async (ctx, args) => {
    // Tournament validation
    const tournament = await ctx.db.get(args.tournamentId);
    if (!tournament) {
      throw new Error("Tournament not found");
    }
    if (tournament.status !== "registration") {
      throw new Error("Registration is not open");
    }
    if (tournament.currentParticipants >= tournament.maxParticipants) {
      throw new Error("Tournament is full");
    }
    
    // Duplicate check
    const existing = await ctx.db
      .query("player")
      .withIndex("by_tournament", q => q.eq("tournamentId", args.tournamentId))
      .filter(q => q.eq(q.field("email"), args.email))
      .first();
    
    if (existing) {
      throw new Error("Already registered with this email");
    }
    
    // Generate registration number
    const registrationNumber = tournament.currentParticipants + 1;
    
    const playerId = await ctx.db.insert("player", {
      ...args,
      registrationNumber,
      status: "registered",
      registeredAt: Date.now(),
      updatedAt: Date.now()
    });
    
    // Update tournament participant count
    await ctx.db.patch(args.tournamentId, {
      currentParticipants: tournament.currentParticipants + 1,
      updatedAt: Date.now()
    });
    
    return { playerId, registrationNumber };
  }
});
```

### 2.2 getTournamentPlayers (参加者一覧取得)

**Type**: Query  
**Purpose**: 大会参加者一覧を取得

```typescript
export const getTournamentPlayers = query({
  args: { 
    tournamentId: v.id("tournament"),
    includePersonalInfo: v.optional(v.boolean()) 
  },
  handler: async (ctx, args) => {
    const players = await ctx.db
      .query("player")
      .withIndex("by_tournament", q => q.eq("tournamentId", args.tournamentId))
      .collect();
    
    // Personal info filtering based on permissions
    if (!args.includePersonalInfo) {
      return players.map(player => ({
        _id: player._id,
        name: player.name,
        registrationNumber: player.registrationNumber,
        status: player.status,
        skillLevel: player.skillLevel
      }));
    }
    
    return players;
  }
});
```

### 2.3 updatePlayerStatus (参加者状態更新)

**Type**: Mutation  
**Purpose**: 参加者状態を更新（確定、棄権、失格）

```typescript
export const updatePlayerStatus = mutation({
  args: {
    playerId: v.id("player"),
    status: v.union(
      v.literal("registered"),
      v.literal("confirmed"),
      v.literal("withdrawn"),
      v.literal("disqualified")
    ),
    reason: v.optional(v.string())
  },
  handler: async (ctx, args) => {
    await ctx.db.patch(args.playerId, {
      status: args.status,
      notes: args.reason,
      updatedAt: Date.now()
    });
    return { success: true };
  }
});
```

---

## 3. Match Management

### 3.1 generateTournament (トーナメント生成)

**Type**: Mutation  
**Purpose**: 参加者からトーナメント表を自動生成

```typescript
// convex/matches.ts
export const generateTournament = mutation({
  args: {
    tournamentId: v.id("tournament"),
    hasThirdPlaceMatch: v.optional(v.boolean())
  },
  handler: async (ctx, args) => {
    const tournament = await ctx.db.get(args.tournamentId);
    if (!tournament) {
      throw new Error("Tournament not found");
    }
    
    // Get confirmed players
    const players = await ctx.db
      .query("player")
      .withIndex("by_tournament", q => q.eq("tournamentId", args.tournamentId))
      .filter(q => q.eq(q.field("status"), "confirmed"))
      .collect();
    
    if (players.length < 4) {
      throw new Error("Need at least 4 players to generate tournament");
    }
    
    // Calculate tournament structure
    const totalRounds = Math.ceil(Math.log2(players.length));
    const totalMatches = players.length - 1;
    
    // Create bracket record
    const bracketId = await ctx.db.insert("bracket", {
      tournamentId: args.tournamentId,
      totalRounds,
      totalMatches,
      participantCount: players.length,
      type: "single_elimination",
      hasThirdPlaceMatch: args.hasThirdPlaceMatch || false,
      completedRounds: 0,
      completedMatches: 0,
      generatedAt: Date.now(),
      updatedAt: Date.now()
    });
    
    // Generate first round matches
    const shuffledPlayers = [...players].sort(() => Math.random() - 0.5);
    const matches = [];
    
    for (let i = 0; i < shuffledPlayers.length; i += 2) {
      const player1 = shuffledPlayers[i];
      const player2 = shuffledPlayers[i + 1] || null; // null for BYE
      
      const matchId = await ctx.db.insert("match", {
        tournamentId: args.tournamentId,
        roundNumber: 1,
        matchNumber: Math.floor(i / 2) + 1,
        player1Id: player1._id,
        player2Id: player2?._id,
        status: player2 ? "scheduled" : "walkover",
        winner: player2 ? undefined : "player1",
        createdAt: Date.now(),
        updatedAt: Date.now()
      });
      
      matches.push(matchId);
    }
    
    return { bracketId, firstRoundMatches: matches };
  }
});
```

### 3.2 updateMatchResult (試合結果更新)

**Type**: Mutation  
**Purpose**: 試合結果を入力してトーナメントを進行

```typescript
export const updateMatchResult = mutation({
  args: {
    matchId: v.id("match"),
    winner: v.union(v.literal("player1"), v.literal("player2")),
    score: v.object({
      player1Games: v.array(v.number()),
      player2Games: v.array(v.number()),
      totalGames: v.number()
    }),
    actualStartTime: v.optional(v.number()),
    actualEndTime: v.optional(v.number())
  },
  handler: async (ctx, args) => {
    const match = await ctx.db.get(args.matchId);
    if (!match) {
      throw new Error("Match not found");
    }
    
    if (match.status === "completed") {
      throw new Error("Match already completed");
    }
    
    // Update match result
    await ctx.db.patch(args.matchId, {
      winner: args.winner,
      score: args.score,
      status: "completed",
      actualStartTime: args.actualStartTime || Date.now(),
      actualEndTime: args.actualEndTime || Date.now(),
      updatedAt: Date.now()
    });
    
    // Advance winner to next round (if exists)
    const winnerId = args.winner === "player1" ? match.player1Id : match.player2Id;
    
    if (match.nextMatchId) {
      const nextMatch = await ctx.db.get(match.nextMatchId);
      if (nextMatch) {
        // Update next match with winner
        const updateField = nextMatch.player1Id === null ? "player1Id" : "player2Id";
        await ctx.db.patch(match.nextMatchId, {
          [updateField]: winnerId,
          updatedAt: Date.now()
        });
      }
    }
    
    return { success: true, advancedPlayer: winnerId };
  }
});
```

### 3.3 getMatchesByRound (ラウンド別試合取得)

**Type**: Query  
**Purpose**: 指定ラウンドの試合一覧を取得

```typescript
export const getMatchesByRound = query({
  args: {
    tournamentId: v.id("tournament"),
    roundNumber: v.number()
  },
  handler: async (ctx, args) => {
    const matches = await ctx.db
      .query("match")
      .withIndex("by_round", q => 
        q.eq("tournamentId", args.tournamentId)
         .eq("roundNumber", args.roundNumber)
      )
      .collect();
    
    // Populate player information
    const matchesWithPlayers = await Promise.all(
      matches.map(async (match) => {
        const player1 = match.player1Id ? await ctx.db.get(match.player1Id) : null;
        const player2 = match.player2Id ? await ctx.db.get(match.player2Id) : null;
        
        return {
          ...match,
          player1: player1 ? { name: player1.name, registrationNumber: player1.registrationNumber } : null,
          player2: player2 ? { name: player2.name, registrationNumber: player2.registrationNumber } : null
        };
      })
    );
    
    return matchesWithPlayers;
  }
});
```

---

## 4. Schedule Management

### 4.1 createSchedule (スケジュール作成)

**Type**: Mutation  
**Purpose**: 試合タイムテーブルを作成

```typescript
// convex/schedules.ts
export const createSchedule = mutation({
  args: {
    tournamentId: v.id("tournament"),
    startTime: v.number(),
    endTime: v.number(),
    lunchBreak: v.optional(v.object({
      start: v.number(),
      end: v.number()
    }))
  },
  handler: async (ctx, args) => {
    const tournament = await ctx.db.get(args.tournamentId);
    if (!tournament) {
      throw new Error("Tournament not found");
    }
    
    // Get all matches to schedule
    const matches = await ctx.db
      .query("match")
      .withIndex("by_tournament", q => q.eq("tournamentId", args.tournamentId))
      .collect();
    
    // Calculate time slots
    const matchDuration = tournament.matchDuration;
    const breakDuration = tournament.breakDuration;
    const courtCount = tournament.courtCount;
    
    let currentTime = args.startTime;
    let currentBatch = 1;
    
    // Schedule matches by round
    const roundMatches = new Map<number, typeof matches>();
    matches.forEach(match => {
      const round = match.roundNumber;
      if (!roundMatches.has(round)) {
        roundMatches.set(round, []);
      }
      roundMatches.get(round)!.push(match);
    });
    
    // Schedule each round
    for (const [round, roundMatchList] of roundMatches) {
      const batches = Math.ceil(roundMatchList.length / courtCount);
      
      for (let batch = 0; batch < batches; batch++) {
        const batchMatches = roundMatchList.slice(batch * courtCount, (batch + 1) * courtCount);
        
        for (let i = 0; i < batchMatches.length; i++) {
          const match = batchMatches[i];
          await ctx.db.patch(match._id, {
            scheduledTime: currentTime,
            courtNumber: i + 1,
            updatedAt: Date.now()
          });
        }
        
        currentTime += (matchDuration + breakDuration) * 60 * 1000; // Convert to ms
        
        // Handle lunch break
        if (args.lunchBreak && currentTime >= args.lunchBreak.start && currentTime <= args.lunchBreak.end) {
          currentTime = args.lunchBreak.end;
        }
      }
    }
    
    // Create schedule record
    const scheduleId = await ctx.db.insert("schedule", {
      tournamentId: args.tournamentId,
      startTime: args.startTime,
      endTime: args.endTime,
      lunchBreak: args.lunchBreak,
      currentRound: 1,
      currentMatchBatch: 1,
      estimatedEndTime: currentTime,
      totalDelay: 0,
      status: "not_started",
      createdAt: Date.now(),
      updatedAt: Date.now()
    });
    
    return { scheduleId, estimatedEndTime: currentTime };
  }
});
```

### 4.2 getTournamentProgress (大会進捗取得)

**Type**: Query  
**Purpose**: リアルタイムの大会進行状況を取得

```typescript
export const getTournamentProgress = query({
  args: { tournamentId: v.id("tournament") },
  handler: async (ctx, args) => {
    const tournament = await ctx.db.get(args.tournamentId);
    const schedule = await ctx.db
      .query("schedule")
      .withIndex("by_tournament", q => q.eq("tournamentId", args.tournamentId))
      .first();
    
    const matches = await ctx.db
      .query("match")
      .withIndex("by_tournament", q => q.eq("tournamentId", args.tournamentId))
      .collect();
    
    const completedMatches = matches.filter(m => m.status === "completed").length;
    const inProgressMatches = matches.filter(m => m.status === "in_progress").length;
    const upcomingMatches = matches.filter(m => m.status === "scheduled").length;
    
    const currentRound = Math.max(...matches.map(m => m.roundNumber));
    const totalRounds = Math.ceil(Math.log2(tournament?.currentParticipants || 0));
    
    return {
      tournament: {
        name: tournament?.name,
        status: tournament?.status,
        currentParticipants: tournament?.currentParticipants
      },
      schedule: {
        status: schedule?.status,
        currentRound: schedule?.currentRound,
        totalDelay: schedule?.totalDelay,
        estimatedEndTime: schedule?.estimatedEndTime
      },
      progress: {
        currentRound,
        totalRounds,
        completedMatches,
        inProgressMatches,
        upcomingMatches,
        totalMatches: matches.length,
        completionPercentage: Math.round((completedMatches / matches.length) * 100)
      }
    };
  }
});
```

---

## 5. Real-time Updates

### 5.1 subscribeToTournamentUpdates (リアルタイム購読)

**Type**: Query with Live Updates  
**Purpose**: 大会状況のリアルタイム購読

```typescript
// クライアントサイドでの使用例
export const subscribeToTournamentUpdates = query({
  args: { tournamentId: v.id("tournament") },
  handler: async (ctx, args) => {
    // Live query - automatically updates when data changes
    const progress = await getTournamentProgress(ctx, args);
    const nextMatches = await ctx.db
      .query("match")
      .withIndex("by_scheduled_time", q => q.gte("scheduledTime", Date.now()))
      .order("asc")
      .take(5);
    
    return {
      ...progress,
      nextMatches,
      lastUpdated: Date.now()
    };
  }
});
```

### 5.2 getPlayerNextMatch (参加者の次回対戦取得)

**Type**: Query  
**Purpose**: 特定参加者の次回対戦情報を取得

```typescript
export const getPlayerNextMatch = query({
  args: { 
    playerId: v.id("player"),
    tournamentId: v.id("tournament")
  },
  handler: async (ctx, args) => {
    const nextMatch = await ctx.db
      .query("match")
      .withIndex("by_tournament", q => q.eq("tournamentId", args.tournamentId))
      .filter(q => 
        q.or(
          q.eq(q.field("player1Id"), args.playerId),
          q.eq(q.field("player2Id"), args.playerId)
        )
      )
      .filter(q => 
        q.or(
          q.eq(q.field("status"), "scheduled"),
          q.eq(q.field("status"), "in_progress")
        )
      )
      .first();
    
    if (!nextMatch) {
      return null;
    }
    
    // Get opponent information
    const opponentId = nextMatch.player1Id === args.playerId 
      ? nextMatch.player2Id 
      : nextMatch.player1Id;
    
    const opponent = opponentId ? await ctx.db.get(opponentId) : null;
    
    return {
      match: nextMatch,
      opponent: opponent ? {
        name: opponent.name,
        registrationNumber: opponent.registrationNumber
      } : null,
      isPlayer1: nextMatch.player1Id === args.playerId
    };
  }
});
```

## エラーハンドリング

### 標準エラーレスポンス
```typescript
// Error response format
type ErrorResponse = {
  error: string;
  code: 'VALIDATION_ERROR' | 'NOT_FOUND' | 'PERMISSION_DENIED' | 'CONFLICT';
  details?: Record<string, any>;
}
```

### 共通エラーパターン
- **VALIDATION_ERROR**: 入力値検証エラー
- **NOT_FOUND**: リソースが見つからない
- **PERMISSION_DENIED**: 権限不足
- **CONFLICT**: データ競合（重複登録など）

## 性能考慮事項

### インデックス活用
- 全クエリで適切なインデックスを使用
- 複合インデックスで検索性能を最適化
- リアルタイム購読のパフォーマンス向上

### バッチ処理
- 大量データ処理時のタイムアウト回避
- 段階的な処理実行
- プログレス表示対応

---
**Status**: ✅ Complete  
**Next**: Contract tests & quickstart.md