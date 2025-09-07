# データモデル設計書

**プロジェクト**: バドミントン大会運営システム  
**作成日**: 2025-09-07  
**技術**: Convex + TypeScript

## 概要

バドミントン大会運営システムのデータモデルをConvexスキーマ形式で定義。リアルタイム性、型安全性、拡張性を重視した設計。

## エンティティ関係図

```
Tournament (大会)
├── Players (参加者) [1:N]
├── Matches (試合) [1:N]
├── Schedule (スケジュール) [1:1]
└── Bracket (トーナメント表) [1:1]

Match (試合)
├── Player1 (選手1) [N:1]
├── Player2 (選手2) [N:1]
└── Tournament (大会) [N:1]
```

## Convexスキーマ定義

### 1. Tournament (大会)

```typescript
// convex/schema.ts
tournament: defineTable({
  // 基本情報
  name: v.string(),                    // 大会名
  description: v.optional(v.string()), // 大会説明
  organizer: v.string(),               // 主催者
  
  // 日程・状態
  eventDate: v.number(),               // 開催日 (timestamp)
  registrationStart: v.number(),       // 受付開始 (timestamp)
  registrationEnd: v.number(),         // 受付終了 (timestamp)
  status: v.union(
    v.literal("draft"),                // 草案
    v.literal("registration"),         // 受付中
    v.literal("preparing"),            // 準備中
    v.literal("in_progress"),          // 進行中
    v.literal("completed"),            // 完了
    v.literal("cancelled")             // 中止
  ),
  
  // 設定
  maxParticipants: v.number(),         // 最大参加者数
  currentParticipants: v.number(),     // 現在の参加者数
  courtCount: v.number(),              // 利用可能コート数
  matchDuration: v.number(),           // 試合時間(分)
  breakDuration: v.number(),           // 休憩時間(分)
  
  // メタデータ
  createdAt: v.number(),
  updatedAt: v.number()
}).index("by_status", ["status"])
  .index("by_event_date", ["eventDate"]);
```

### 2. Player (参加者)

```typescript
player: defineTable({
  // 基本情報
  name: v.string(),                    // 氏名
  email: v.string(),                   // メールアドレス
  phone: v.optional(v.string()),       // 電話番号
  
  // 大会情報
  tournamentId: v.id("tournament"),    // 参加大会ID
  registrationNumber: v.number(),      // 受付番号
  
  // ステータス
  status: v.union(
    v.literal("registered"),           // 登録済み
    v.literal("confirmed"),            // 参加確定
    v.literal("withdrawn"),            // 棄権
    v.literal("disqualified")          // 失格
  ),
  
  // 追加情報
  skillLevel: v.optional(v.union(
    v.literal("beginner"),             // 初心者
    v.literal("intermediate"),         // 中級者
    v.literal("advanced")              // 上級者
  )),
  notes: v.optional(v.string()),       // 備考
  
  // メタデータ
  registeredAt: v.number(),
  updatedAt: v.number()
}).index("by_tournament", ["tournamentId"])
  .index("by_status", ["status"])
  .index("by_email", ["email"]);
```

### 3. Match (試合)

```typescript
match: defineTable({
  // 関連情報
  tournamentId: v.id("tournament"),    // 大会ID
  roundNumber: v.number(),             // ラウンド番号 (1=1回戦, 2=2回戦...)
  matchNumber: v.number(),             // 試合番号
  
  // 対戦者
  player1Id: v.optional(v.id("player")), // 選手1ID (BYEの場合null)
  player2Id: v.optional(v.id("player")), // 選手2ID (BYEの場合null)
  
  // 試合結果
  winner: v.optional(v.union(
    v.literal("player1"),              // 選手1勝利
    v.literal("player2"),              // 選手2勝利
    v.literal("bye")                   // 不戦勝
  )),
  
  // スコア (21-19, 21-15 形式)
  score: v.optional(v.object({
    player1Games: v.array(v.number()), // 選手1の各ゲームスコア
    player2Games: v.array(v.number()), // 選手2の各ゲームスコア
    totalGames: v.number()             // 総ゲーム数
  })),
  
  // 試合状況
  status: v.union(
    v.literal("scheduled"),            // 予定
    v.literal("in_progress"),          // 進行中
    v.literal("completed"),            // 完了
    v.literal("walkover"),             // 不戦勝
    v.literal("cancelled")             // 中止
  ),
  
  // スケジュール
  scheduledTime: v.optional(v.number()), // 予定開始時刻
  actualStartTime: v.optional(v.number()), // 実際の開始時刻
  actualEndTime: v.optional(v.number()),   // 実際の終了時刻
  courtNumber: v.optional(v.number()),     // 割当コート番号
  
  // 次回戦への進出
  nextMatchId: v.optional(v.id("match")), // 勝者が進む試合ID
  
  // メタデータ
  createdAt: v.number(),
  updatedAt: v.number()
}).index("by_tournament", ["tournamentId"])
  .index("by_round", ["tournamentId", "roundNumber"])
  .index("by_status", ["status"])
  .index("by_scheduled_time", ["scheduledTime"]);
```

### 4. Schedule (スケジュール)

```typescript
schedule: defineTable({
  // 関連情報
  tournamentId: v.id("tournament"),    // 大会ID
  
  // タイムテーブル設定
  startTime: v.number(),               // 大会開始時刻
  endTime: v.number(),                 // 大会終了時刻
  lunchBreak: v.optional(v.object({
    start: v.number(),                 // 昼食休憩開始
    end: v.number()                    // 昼食休憩終了
  })),
  
  // 進行状況
  currentRound: v.number(),            // 現在のラウンド
  currentMatchBatch: v.number(),       // 現在の試合バッチ
  estimatedEndTime: v.number(),        // 予想終了時刻
  
  // 遅延管理
  totalDelay: v.number(),              // 累積遅延時間(分)
  delayReason: v.optional(v.string()), // 遅延理由
  
  // ステータス
  status: v.union(
    v.literal("not_started"),          // 未開始
    v.literal("on_schedule"),          // 予定通り
    v.literal("delayed"),              // 遅延
    v.literal("break"),                // 休憩中
    v.literal("completed")             // 完了
  ),
  
  // メタデータ
  createdAt: v.number(),
  updatedAt: v.number()
}).index("by_tournament", ["tournamentId"]);
```

### 5. Bracket (トーナメント表)

```typescript
bracket: defineTable({
  // 関連情報
  tournamentId: v.id("tournament"),    // 大会ID
  
  // 構造情報
  totalRounds: v.number(),             // 総ラウンド数
  totalMatches: v.number(),            // 総試合数
  participantCount: v.number(),        // 参加者数
  
  // トーナメント形式
  type: v.literal("single_elimination"), // シングルエリミネーション
  hasThirdPlaceMatch: v.boolean(),        // 3位決定戦の有無
  
  // 進行状況
  completedRounds: v.number(),         // 完了ラウンド数
  completedMatches: v.number(),        // 完了試合数
  
  // 順位結果
  finalRanking: v.optional(v.array(v.object({
    rank: v.number(),                  // 順位
    playerId: v.id("player"),          // 参加者ID
    matchesWon: v.number(),            // 勝利数
    matchesLost: v.number(),           // 敗戦数
    gamesWon: v.number(),              // ゲーム勝利数
    gamesLost: v.number()              // ゲーム敗戦数
  }))),
  
  // メタデータ
  generatedAt: v.number(),
  updatedAt: v.number()
}).index("by_tournament", ["tournamentId"]);
```

## バリデーションルール

### Tournament
- `name`: 3-100文字、必須
- `maxParticipants`: 4-128の偶数、2の累乗推奨
- `eventDate` > `registrationEnd` > `registrationStart`
- `courtCount`: 1-20の範囲
- `matchDuration`: 15-120分の範囲

### Player  
- `email`: 有効なメールアドレス形式
- `name`: 1-50文字、必須
- `registrationNumber`: 大会内で一意
- 同一大会への重複登録禁止

### Match
- `player1Id`, `player2Id`: 同一大会の参加者
- `score.totalGames`: 1-5の奇数
- `roundNumber`: 1 ≤ roundNumber ≤ log2(participants)
- `scheduledTime`: 大会期間内
- 同時刻同コートの重複予約禁止

### Schedule
- `startTime` < `endTime`
- `currentRound`: 1 ≤ currentRound ≤ totalRounds
- `totalDelay` ≥ 0

### Bracket
- `participantCount` ≤ tournament.maxParticipants
- `totalRounds` = ceil(log2(participantCount))
- `totalMatches` = participantCount - 1

## 状態遷移

### Tournament Status
```
draft → registration → preparing → in_progress → completed
  ↓                                      ↓
cancelled ←―――――――――――――――――――――――――――――┘
```

### Match Status  
```
scheduled → in_progress → completed
     ↓            ↓           ↑
  walkover ――→ cancelled ――――┘
```

### Player Status
```
registered → confirmed → (試合進行)
     ↓           ↓
withdrawn → disqualified
```

## インデックス戦略

### パフォーマンス最適化
- **Tournament**: status, eventDate による検索最適化
- **Player**: tournament, status, email による高速検索
- **Match**: tournament+round, scheduledTime による効率的クエリ
- **リアルタイム購読**: status変更時の即座な更新

### クエリ例
```typescript
// 進行中の大会一覧
ctx.db.query("tournament")
  .withIndex("by_status", q => q.eq("status", "in_progress"))

// 特定ラウンドの試合一覧  
ctx.db.query("match")
  .withIndex("by_round", q => 
    q.eq("tournamentId", tournamentId)
     .eq("roundNumber", roundNumber)
  )

// 次の予定試合
ctx.db.query("match")
  .withIndex("by_scheduled_time", q => 
    q.gte("scheduledTime", Date.now())
  )
  .order("asc")
  .take(10)
```

## セキュリティ考慮事項

### データアクセス制御
- **Tournament**: 公開情報、管理者のみ編集可能
- **Player**: 本人・管理者のみアクセス可能
- **Match**: 結果は公開、進行管理は管理者のみ
- **個人情報**: email, phoneは厳格にアクセス制限

### バリデーション
- スキーマレベル: 型・形式チェック
- ビジネスロジック: 重複・整合性チェック
- フロントエンド: UXを考慮したリアルタイムvalidation

---
**Status**: ✅ Complete  
**Next**: Contract generation (Convex functions)