# バドミントン大会運営システム - AI開発アシスタント設定

## プロジェクト概要

**プロジェクト名**: バドミントン大会運営システム  
**現在のフェーズ**: 実装計画完了、タスク生成準備中  
**技術スタック**: React + TypeScript + TailwindCSS + Convex + pnpm

## 技術アーキテクチャ

### フロントエンド
- **フレームワーク**: React 18 + Next.js 15 (App Router)
- **言語**: TypeScript 5.0+
- **スタイリング**: TailwindCSS v4 + shadcn/ui
- **状態管理**: React Query + Zustand (軽量構成)
- **アニメーション**: Framer Motion (マイクロインタラクション)

### バックエンド
- **データベース**: Convex (リアルタイム、型安全)
- **認証**: Convex Auth または Clerk連携
- **API**: Convex Functions (mutations/queries)

### 開発環境
- **パッケージマネージャー**: pnpm v8+
- **テスト**: Vitest + React Testing Library
- **品質管理**: ESLint + Prettier + TypeScript

## 主要機能

1. **参加者管理**: 大会への参加申込み、状態管理
2. **トーナメント生成**: シングルエリミネーション形式の自動生成
3. **スケジュール管理**: 試合タイムテーブル作成、進行管理
4. **リアルタイム進捗**: 試合状況の即座な更新、参加者への通知
5. **順位管理**: 最終順位の自動計算、結果表示

## データモデル (Convex Schema)

### 主要エンティティ
- **Tournament**: 大会情報 (name, eventDate, status, participants)
- **Player**: 参加者情報 (name, email, registrationNumber, status)
- **Match**: 試合情報 (players, score, status, scheduledTime)
- **Schedule**: スケジュール (startTime, currentRound, totalDelay)
- **Bracket**: トーナメント表 (structure, progress, finalRanking)

### 状態遷移
- Tournament: draft → registration → preparing → in_progress → completed
- Match: scheduled → in_progress → completed
- Player: registered → confirmed → (試合参加)

## 最近の変更履歴

### 2025-09-07 - 実装計画完了
- ✅ 技術研究完了 (research.md)
- ✅ データモデル設計完了 (data-model.md)  
- ✅ API契約定義完了 (contracts/convex-functions.md)
- ✅ クイックスタートガイド作成 (quickstart.md)
- 📋 次: タスク生成フェーズ (/tasks command)

## 重要な制約・ガイドライン

### 憲法準拠事項
- **シンプリシティ**: 最小限ライブラリ、複雑なパターン回避
- **テスト駆動**: RED-GREEN-Refactor厳格実施
- **ライブラリ化**: 機能をライブラリとして独立実装

### パフォーマンス目標
- リアルタイム更新: < 1秒
- 初回ローディング: < 3秒
- 同時アクセス: 100ユーザー対応
- バンドルサイズ: < 500KB

### セキュリティ要件
- XSS/CSRF対策: Next.js標準保護
- データ検証: スキーマ + フロントエンド validation
- 個人情報保護: email/phoneアクセス制限

## AI開発支援ガイドライン

- @specs で作成されるファイルはすべて日本語で作成してください
- Convex関数は型安全性を重視し、適切なvalidationを実装
- UIコンポーネントはAtomic Design原則に従って設計
- リアルタイム機能はConvexのlive queriesを活用
- エラーハンドリングは一貫したフォーマットで実装
- コメントは日本語で、ビジネスロジックの意図を明確に説明

## ファイル構造

```
specs/001-/
├── spec.md              # 機能仕様書
├── plan.md              # 実装計画書  
├── research.md          # 技術研究書
├── data-model.md        # データモデル設計
├── contracts/           # API契約定義
│   └── convex-functions.md
├── quickstart.md        # 動作確認手順
└── tasks.md            # タスク一覧 (未作成)

src/ (予定)
├── components/          # Reactコンポーネント
├── pages/              # Next.jsページ
├── lib/                # ビジネスロジック
├── hooks/              # カスタムフック
└── types/              # TypeScript型定義

convex/ (予定)
├── schema.ts           # Convexスキーマ
├── functions/          # Convex関数
└── mutations/          # データ変更関数
```

---
**バージョン**: 1.0.1 | **最終更新**: 2025-09-07 | **次フェーズ**: タスク生成
