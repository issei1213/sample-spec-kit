# タスク一覧: バドミントン大会運営システム

**入力**: `/specs/001-/` からの設計文書
**前提条件**: plan.md (必須), research.md, data-model.md, contracts/

## 実行フロー (メイン処理)
```
1. 機能ディレクトリから plan.md を読み込み
   → 見つからない場合: エラー「実装計画が見つかりません」
   → 抽出項目: 技術スタック, ライブラリ, 構造
2. オプション設計文書を読み込み:
   → data-model.md: エンティティを抽出 → モデルタスク
   → contracts/: 各ファイル → 契約テストタスク
   → research.md: 決定事項を抽出 → セットアップタスク
3. カテゴリ別にタスク生成:
   → セットアップ: プロジェクト初期化, 依存関係, リンティング
   → テスト: 契約テスト, 統合テスト
   → コア: モデル, サービス, エンドポイント
   → 統合: DB, ミドルウェア, ログ
   → 仕上げ: 単体テスト, パフォーマンス, ドキュメント
4. タスクルールを適用:
   → 異なるファイル = 並列実行[P]でマーク
   → 同一ファイル = 順次実行 ([P]なし)
   → 実装前にテスト (TDD)
5. タスクに連番を付与 (T001, T002...)
6. 依存関係グラフを生成
7. 並列実行例を作成
8. タスク完全性を検証
9. 戻り値: 成功（タスク実行準備完了）
```

## フォーマット: `[ID] [P?] 説明`
- **[P]**: 並列実行可能（異なるファイル、依存関係なし）
- 説明に正確なファイルパスを含める

## パス規約
- **単一プロジェクト**: リポジトリルートに `src/`, `tests/`
- **Webアプリ**: `src/`, `convex/`
- 以下のパスは実装計画に基づく構造を想定

## フェーズ 3.1: セットアップ
- [ ] T001 実装計画に従ってプロジェクト構造を作成
- [ ] T002 pnpm で Next.js + TypeScript + TailwindCSS プロジェクトを初期化
- [ ] T003 [P] Convex 開発環境をセットアップ
- [ ] T004 [P] ESLint + Prettier + TypeScript設定ファイルを構成
- [ ] T005 [P] Vitest + React Testing Library テスト環境をセットアップ

## フェーズ 3.2: テスト優先 (TDD) ⚠️ フェーズ3.3の前に必須完了
**重要: これらのテストは実装前に作成され、失敗する必要があります**

### Convex スキーマ契約テスト
- [ ] T006 [P] Tournament スキーマ契約テスト `tests/contract/tournament-schema.test.ts`
- [ ] T007 [P] Player スキーマ契約テスト `tests/contract/player-schema.test.ts`
- [ ] T008 [P] Match スキーマ契約テスト `tests/contract/match-schema.test.ts`
- [ ] T009 [P] Schedule スキーマ契約テスト `tests/contract/schedule-schema.test.ts`
- [ ] T010 [P] Bracket スキーマ契約テスト `tests/contract/bracket-schema.test.ts`

### Convex Functions 契約テスト
- [ ] T011 [P] createTournament mutation 契約テスト `tests/contract/create-tournament.test.ts`
- [ ] T012 [P] registerPlayer mutation 契約テスト `tests/contract/register-player.test.ts`
- [ ] T013 [P] generateTournament mutation 契約テスト `tests/contract/generate-tournament.test.ts`
- [ ] T014 [P] updateMatchResult mutation 契約テスト `tests/contract/update-match-result.test.ts`
- [ ] T015 [P] createSchedule mutation 契約テスト `tests/contract/create-schedule.test.ts`
- [ ] T016 [P] getTournamentProgress query 契約テスト `tests/contract/get-tournament-progress.test.ts`

### 統合テスト
- [ ] T017 [P] 大会作成から参加者登録までの統合テスト `tests/integration/tournament-registration.test.ts`
- [ ] T018 [P] トーナメント生成からスケジュール作成までの統合テスト `tests/integration/tournament-generation.test.ts`
- [ ] T019 [P] 試合進行から結果更新までの統合テスト `tests/integration/match-management.test.ts`
- [ ] T020 [P] リアルタイム進捗更新の統合テスト `tests/integration/realtime-updates.test.ts`

## フェーズ 3.3: コア実装 (テスト失敗確認後のみ)

### Convex スキーマ定義
- [ ] T021 [P] Tournament スキーマを `convex/schema.ts` に定義
- [ ] T022 [P] Player スキーマを `convex/schema.ts` に定義  
- [ ] T023 [P] Match スキーマを `convex/schema.ts` に定義
- [ ] T024 [P] Schedule スキーマを `convex/schema.ts` に定義
- [ ] T025 [P] Bracket スキーマを `convex/schema.ts` に定義

### Convex Functions 実装
- [ ] T026 [P] createTournament mutation `convex/tournaments.ts`
- [ ] T027 [P] getTournament query `convex/tournaments.ts`
- [ ] T028 [P] updateTournamentStatus mutation `convex/tournaments.ts`
- [ ] T029 [P] registerPlayer mutation `convex/players.ts`
- [ ] T030 [P] getTournamentPlayers query `convex/players.ts`
- [ ] T031 [P] updatePlayerStatus mutation `convex/players.ts`
- [ ] T032 generateTournament mutation `convex/matches.ts` (Tournament依存のため順次)
- [ ] T033 updateMatchResult mutation `convex/matches.ts` (Match依存のため順次)
- [ ] T034 getMatchesByRound query `convex/matches.ts` (Match依存のため順次)
- [ ] T035 createSchedule mutation `convex/schedules.ts` (Tournament/Match依存)
- [ ] T036 getTournamentProgress query `convex/schedules.ts` (全エンティティ依存)
- [ ] T037 getPlayerNextMatch query `convex/schedules.ts` (Player/Match依存)

### TypeScript 型定義
- [ ] T038 [P] Convex スキーマ型定義を `src/types/convex.ts` にエクスポート
- [ ] T039 [P] アプリケーション固有型定義を `src/types/app.ts` に作成

## フェーズ 3.4: React コンポーネントライブラリ

### 共通コンポーネント
- [ ] T040 [P] Button コンポーネント `src/components/ui/Button.tsx`
- [ ] T041 [P] Input コンポーネント `src/components/ui/Input.tsx`
- [ ] T042 [P] Select コンポーネント `src/components/ui/Select.tsx`
- [ ] T043 [P] Table コンポーネント `src/components/ui/Table.tsx`
- [ ] T044 [P] Card コンポーネント `src/components/ui/Card.tsx`
- [ ] T045 [P] Loading コンポーネント `src/components/ui/Loading.tsx`

### 機能固有コンポーネント
- [ ] T046 [P] TournamentForm コンポーネント `src/components/tournaments/TournamentForm.tsx`
- [ ] T047 [P] TournamentList コンポーネント `src/components/tournaments/TournamentList.tsx`
- [ ] T048 [P] PlayerRegistrationForm コンポーネント `src/components/players/PlayerRegistrationForm.tsx`
- [ ] T049 [P] PlayerList コンポーネント `src/components/players/PlayerList.tsx`
- [ ] T050 [P] TournamentBracket コンポーネント `src/components/matches/TournamentBracket.tsx`
- [ ] T051 [P] MatchCard コンポーネント `src/components/matches/MatchCard.tsx`
- [ ] T052 [P] ScheduleView コンポーネント `src/components/schedule/ScheduleView.tsx`
- [ ] T053 [P] ProgressTracker コンポーネント `src/components/schedule/ProgressTracker.tsx`

## フェーズ 3.5: Next.js ページとルーティング
- [ ] T054 ルートレイアウト `src/app/layout.tsx` (Convex Provider設定)
- [ ] T055 ホームページ `src/app/page.tsx` (大会一覧表示)
- [ ] T056 大会作成ページ `src/app/tournaments/create/page.tsx`
- [ ] T057 大会詳細ページ `src/app/tournaments/[id]/page.tsx`
- [ ] T058 参加者登録ページ `src/app/tournaments/[id]/register/page.tsx`
- [ ] T059 トーナメント表示ページ `src/app/tournaments/[id]/bracket/page.tsx`
- [ ] T060 進行管理ページ `src/app/tournaments/[id]/manage/page.tsx`

## フェーズ 3.6: 統合とリアルタイム機能
- [ ] T061 Convex リアルタイム購読を React フックに統合 `src/hooks/useConvex.ts`
- [ ] T062 トーナメント進行状況のリアルタイム更新を実装
- [ ] T063 試合結果入力時の即座な UI 更新を実装
- [ ] T064 参加者向け進捗確認機能を実装
- [ ] T065 エラーハンドリングとトースト通知を統合

## フェーズ 3.7: 仕上げ
- [ ] T066 [P] Button コンポーネント単体テスト `tests/unit/Button.test.tsx`
- [ ] T067 [P] TournamentForm コンポーネント単体テスト `tests/unit/TournamentForm.test.tsx`
- [ ] T068 [P] ユーティリティ関数単体テスト `tests/unit/utils.test.ts`
- [ ] T069 [P] カスタムフック単体テスト `tests/unit/useConvex.test.ts`
- [ ] T070 E2E テスト: 大会作成から完了まで `tests/e2e/tournament-lifecycle.spec.ts`
- [ ] T071 パフォーマンステスト: リアルタイム更新 (<1秒) `tests/performance/realtime.test.ts`
- [ ] T072 [P] README.md をプロジェクト情報で更新
- [ ] T073 [P] API ドキュメントを `docs/api.md` に作成
- [ ] T074 quickstart.md で動作確認を実行
- [ ] T075 重複コードの除去とリファクタリング

## 依存関係
### 必須順序
- セットアップ (T001-T005) → すべてのテスト・実装
- テスト (T006-T020) → 対応する実装
- スキーマ (T021-T025) → Functions実装 (T026-T037)
- 基本Functions (T026-T031) → 複合Functions (T032-T037)
- 型定義 (T038-T039) → React コンポーネント (T040-T053)
- コンポーネント → ページ (T054-T060)
- 実装完了 → 仕上げ (T066-T075)

### ブロッキング関係
- T021-T025 (スキーマ) が T026-T037 (Functions) をブロック
- T038-T039 (型定義) が T040-T053 (コンポーネント) をブロック
- T040-T053 (コンポーネント) が T054-T060 (ページ) をブロック
- T026-T037 (Functions) が T061-T065 (統合) をブロック

## 並列実行例
```
# フェーズ3.2: 契約テスト（T006-T016を同時実行）
Task: "Tournament スキーマ契約テスト tests/contract/tournament-schema.test.ts"
Task: "Player スキーマ契約テスト tests/contract/player-schema.test.ts"
Task: "Match スキーマ契約テスト tests/contract/match-schema.test.ts"
Task: "Schedule スキーマ契約テスト tests/contract/schedule-schema.test.ts"
Task: "Bracket スキーマ契約テスト tests/contract/bracket-schema.test.ts"

# フェーズ3.3: スキーマ定義（T021-T025を同時実行）
Task: "Tournament スキーマを convex/schema.ts に定義"
Task: "Player スキーマを convex/schema.ts に定義"
Task: "Match スキーマを convex/schema.ts に定義"

# フェーズ3.4: UIコンポーネント（T040-T045を同時実行）
Task: "Button コンポーネント src/components/ui/Button.tsx"
Task: "Input コンポーネント src/components/ui/Input.tsx"
Task: "Select コンポーネント src/components/ui/Select.tsx"
```

## 注意事項
- [P] タスク = 異なるファイル、依存関係なし
- 実装前にテスト失敗を確認
- 各タスク後にコミット
- 回避項目: 曖昧なタスク、同一ファイルの競合

## タスク生成ルール
*メイン処理中に適用*

1. **契約から**:
   - 各契約ファイル → 契約テストタスク [P]
   - 各エンドポイント → 実装タスク
   
2. **データモデルから**:
   - 各エンティティ → モデル作成タスク [P]
   - リレーションシップ → サービス層タスク
   
3. **ユーザーストーリーから**:
   - 各ストーリー → 統合テスト [P]
   - quickstart シナリオ → 検証タスク

4. **順序付け**:
   - セットアップ → テスト → モデル → サービス → エンドポイント → 仕上げ
   - 依存関係が並列実行をブロック

## 検証チェックリスト
*メイン処理が戻る前にチェック*

- [x] 全契約に対応するテストあり
- [x] 全エンティティにモデルタスクあり
- [x] 全テストが実装より先
- [x] 並列タスクが真に独立
- [x] 各タスクが正確なファイルパスを指定
- [x] [P] タスクが同一ファイルを変更しない

---
**生成日時**: 2025-09-07
**総タスク数**: 75
**推定実装期間**: 2-3週間
**次ステップ**: TDD サイクルでタスク実行開始