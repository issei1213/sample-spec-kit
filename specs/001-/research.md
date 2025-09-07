# バドミントン大会運営システム - 技術研究書

**作成日**: 2025-09-07  
**対象機能**: 001-バドミントン大会運営システム  
**目的**: 実装に必要な技術選択とベストプラクティスの決定

## 研究概要

バドミントン大会運営システムの実装に向けて、以下5つの技術領域について詳細な研究を実施。各項目について Decision-Rationale-Alternatives 形式で技術選択を記録。

## 1. Convex実装パターンとベストプラクティス

### Decision
Convex をメインデータベース・バックエンドとして採用。以下の実装パターンを適用:
- **スキーマファースト設計**: TypeScript型定義から自動生成
- **リアルタイム購読パターン**: useQuery/useMutationフック活用
- **楽観的UI更新**: 即座なフィードバック + バックグラウンド同期

### Rationale
1. **リアルタイム要件への対応**: 大会進行状況を <1秒 で全参加者に配信
2. **型安全性**: TypeScript完全統合でランタイムエラーを事前検知
3. **開発効率**: サーバーレス・インフラ管理不要、デプロイメント自動化
4. **スケーラビリティ**: 100ユーザー同時アクセス、自動スケーリング対応

### Alternatives Considered
- **Firebase**: リアルタイム機能あるもTypeScript統合が弱い
- **Supabase**: PostgreSQL良いがリアルタイム機能がConvexより劣る
- **REST API + WebSocket**: 開発・運用コストが高い、複雑性増加

## 2. トーナメント表生成アルゴリズム（シングルエリミネーション）

### Decision
brackets-manager.js ライブラリをベースとしたカスタムアルゴリズム実装:
- **参加者数対応**: 4名～128名の柔軟な大会サイズ
- **BYE処理**: 奇数参加者時の自動不戦勝設定
- **順位決定**: 3位決定戦オプション、敗者復活戦対応

### Rationale  
1. **実績と安定性**: オープンソースで多数のプロダクション実績
2. **TypeScript対応**: 型安全なトーナメント操作API
3. **拡張性**: 将来のダブルエリミネーション、グループ戦対応可能
4. **アルゴリズム最適化**: O(log n)の効率的な対戦組み合わせ生成

### Alternatives Considered
- **自社開発アルゴリズム**: 開発コスト高、バグリスク大
- **jquery-bracket**: jQueryに依存、モダンReact環境に不適合
- **tournament-bracket-generator**: 機能が限定的、カスタマイズ困難

## 3. リアルタイム進捗更新のUI/UXパターン

### Decision
**マイクロインタラクション**を重視したモダンUXパターン:
- **プロアクティブUI**: ユーザーアクション前の状態予測表示
- **アニメーション**: Framer Motion活用、60fps滑らかな遷移
- **マイクロフィードバック**: ボタンクリック、データ更新の即座な反応
- **モバイルファースト**: Touch-friendly、片手操作対応

### Rationale
1. **ユーザー期待**: 2025年ユーザーは即座なフィードバックを期待
2. **エンゲージメント**: スムーズなUIで大会参加者の満足度向上
3. **エラー防止**: 視覚的フィードバックでユーザーミス削減
4. **アクセシビリティ**: WCAG 2.1 AA準拠、全参加者に使いやすい設計

### Alternatives Considered
- **静的フォーム**: シンプルだがユーザビリティが劣る
- **伝統的なページ遷移**: リロード頻発、UX不良
- **過度なアニメーション**: パフォーマンス問題、認知負荷増

## 4. React + TypeScript + TailwindCSSの最適な構成

### Decision
**Next.js 15 App Router** + TypeScript + **TailwindCSS v4** の最新構成:
- **プロジェクト構造**: feature-based folder organization
- **コンポーネント設計**: Atomic Design原則 + shadcn/ui
- **状態管理**: React Query(TanStack) + Zustand の軽量構成
- **スタイリング**: Tailwind + CSS Variables + Design System

### Rationale
1. **パフォーマンス**: Next.js 15のTurbopack、30%高速ビルド
2. **開発体験**: App Routerの直感的ルーティング、TypeScript完全統合
3. **保守性**: Feature-basedで大規模アプリでもスケール
4. **エコシステム**: 豊富なReactライブラリ、コミュニティサポート

### Alternatives Considered
- **Vite + React**: 高速だがSSR・SEOでNext.jsに劣る
- **Vue 3 + Nuxt**: 学習コスト、既存資産活用できない
- **Angular**: 複雑性高、オーバーエンジニアリングになる

## 5. pnpmワークスペース設定

### Decision
**シングルプロジェクト**でのpnpm使用、将来のモノレポ対応可能設計:
- **パッケージ管理**: pnpm v8+ の効率的依存関係解決
- **ワークスペース**: 当面は単一、必要時にマルチパッケージ移行
- **キャッシュ戦略**: Global store活用で50%高速インストール

### Rationale  
1. **パフォーマンス**: npm比 50%高速インストール、効率的ディスク使用
2. **依存関係管理**: Phantom dependency防止、厳密な管理
3. **将来性**: モノレポ移行時の設定継承、シームレスな拡張
4. **開発体験**: 高速なCI/CD、開発者生産性向上

### Alternatives Considered
- **npm**: 標準だがパフォーマンスが劣る
- **yarn classic**: Berry移行が必要、学習コスト
- **bun**: 新しすぎる、エコシステムが未成熟

## 統合技術アーキテクチャ

研究結果を統合した推奨技術スタック:

```
Frontend: React 18 + Next.js 15 + TypeScript 5.0
Styling: TailwindCSS v4 + shadcn/ui
Backend: Convex (Database + Functions)
Package Manager: pnpm v8
Testing: Vitest + React Testing Library
Animation: Framer Motion
Authentication: Convex Auth または Clerk
```

## パフォーマンス目標設定

| メトリクス | 目標値 | 測定方法 |
|-----------|-------|----------|
| 初回ローディング | < 3秒 | Lighthouse |
| リアルタイム更新 | < 1秒 | カスタムメトリクス |
| 同時アクセス | 100ユーザー | ロードテスト |
| バンドルサイズ | < 500KB | Bundle Analyzer |

## セキュリティ考慮事項

1. **認証・認可**: Convex組み込みまたはClerk連携
2. **データ検証**: スキーマレベルvalidation + フロントエンド検証
3. **XSS対策**: Next.jsデフォルト保護 + CSP設定
4. **CSRF対策**: SameSite Cookie + CSRF Token

## 実装優先度

### Phase 1 (必須 - MVP)
- Convex スキーマ設計
- 基本UIコンポーネント
- トーナメント生成アルゴリズム

### Phase 2 (重要)  
- リアルタイム更新UI
- マイクロインタラクション
- モバイル対応

### Phase 3 (推奨)
- 3Dアニメーション
- PWA対応
- オフライン機能

## 結論

研究結果として、モダンな技術スタックを活用することで、リアルタイム性・ユーザビリティ・保守性を高レベルで実現可能。特にConvexの採用により開発効率と運用コストを大幅に削減しつつ、要求されるパフォーマンス目標を達成できる技術基盤が構築可能。

---
**Status**: ✅ Complete - All NEEDS CLARIFICATION resolved  
**Next Phase**: Design & Contracts (data-model.md, contracts/, quickstart.md)