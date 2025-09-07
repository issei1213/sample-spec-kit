# Implementation Plan: バドミントン大会運営システム

**Branch**: `001-` | **Date**: 2025-09-07 | **Spec**: [spec.md](spec.md)
**Input**: Feature specification from `/specs/001-/spec.md`

## Execution Flow (/plan command scope)
```
1. Load feature spec from Input path
   → If not found: ERROR "No feature spec at {path}"
2. Fill Technical Context (scan for NEEDS CLARIFICATION)
   → Detect Project Type from context (web=frontend+backend, mobile=app+api)
   → Set Structure Decision based on project type
3. Evaluate Constitution Check section below
   → If violations exist: Document in Complexity Tracking
   → If no justification possible: ERROR "Simplify approach first"
   → Update Progress Tracking: Initial Constitution Check
4. Execute Phase 0 → research.md
   → If NEEDS CLARIFICATION remain: ERROR "Resolve unknowns"
5. Execute Phase 1 → contracts, data-model.md, quickstart.md, agent-specific template file (e.g., `CLAUDE.md` for Claude Code, `.github/copilot-instructions.md` for GitHub Copilot, or `GEMINI.md` for Gemini CLI).
6. Re-evaluate Constitution Check section
   → If new violations: Refactor design, return to Phase 1
   → Update Progress Tracking: Post-Design Constitution Check
7. Plan Phase 2 → Describe task generation approach (DO NOT create tasks.md)
8. STOP - Ready for /tasks command
```

**IMPORTANT**: The /plan command STOPS at step 7. Phases 2-4 are executed by other commands:
- Phase 2: /tasks command creates tasks.md
- Phase 3-4: Implementation execution (manual or via tools)

## Summary
バドミントン大会運営システム - プレイヤー参加申込、トーナメント自動生成、試合進行管理、リアルタイム進捗確認機能を提供。技術スタック: Vite + React + TypeScript + TailwindCSS (フロントエンド), Convex (データベース), pnpm (パッケージマネージャー)。

## Technical Context
**Language/Version**: TypeScript 5.0+, Node.js 18+  
**Primary Dependencies**: React 18, Vite 4+, TailwindCSS 3, Convex  
**Storage**: Convex (リアルタイムデータベース)  
**Testing**: Vitest, React Testing Library  
**Target Platform**: Webアプリケーション (モダンブラウザ対応)
**Project Type**: web (フロントエンド重点 + Convex バックエンド)  
**Performance Goals**: リアルタイム更新 (<1秒), 同時アクセス 100ユーザー  
**Constraints**: 最小限ライブラリ使用, モバイル対応レスポンシブデザイン  
**Scale/Scope**: 大会参加者 100名程度, 同時進行試合 10試合程度
**Package Manager**: pnpm

## Constitution Check
*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

**Simplicity**:
- Projects: 1 (Webアプリ + Convex)
- Using framework directly? Yes (React, Convex直接使用)
- Single data model? Yes (Convex単一スキーマ)
- Avoiding patterns? Yes (複雑なパターンは回避)

**Architecture**:
- EVERY feature as library? Yes (コンポーネントライブラリ化)
- Libraries listed: tournament-lib (トーナメント管理), schedule-lib (スケジュール管理), player-lib (参加者管理)
- CLI per library: N/A (Web アプリケーション)
- Library docs: llms.txt format planned? Yes

**Testing (NON-NEGOTIABLE)**:
- RED-GREEN-Refactor cycle enforced? Yes
- Git commits show tests before implementation? Yes
- Order: Contract→Integration→E2E→Unit strictly followed? Yes
- Real dependencies used? Yes (Convex実データベース)
- Integration tests for: new libraries, contract changes, shared schemas? Yes
- FORBIDDEN: Implementation before test, skipping RED phase

**Observability**:
- Structured logging included? Yes (console.log structure)
- Frontend logs → backend? Yes (Convex functions)
- Error context sufficient? Yes

**Versioning**:
- Version number assigned? 1.0.0
- BUILD increments on every change? Yes
- Breaking changes handled? Yes

## Project Structure

### Documentation (this feature)
```
specs/001-/
├── plan.md              # This file (/plan command output)
├── research.md          # Phase 0 output (/plan command)
├── data-model.md        # Phase 1 output (/plan command)
├── quickstart.md        # Phase 1 output (/plan command)
├── contracts/           # Phase 1 output (/plan command)
└── tasks.md             # Phase 2 output (/tasks command - NOT created by /plan)
```

### Source Code (repository root)
```
# Web application structure
src/
├── components/          # Reactコンポーネント
├── pages/              # ページコンポーネント
├── lib/                # ビジネスロジックライブラリ
├── hooks/              # カスタムフック
├── utils/              # ユーティリティ
└── types/              # TypeScript型定義

convex/
├── schema.ts           # データスキーマ
├── functions/          # Convex関数
└── mutations/          # データ変更関数

tests/
├── contract/           # コントラクトテスト
├── integration/        # 統合テスト
└── unit/              # ユニットテスト
```

**Structure Decision**: Web application (Option 2 variation - React frontend + Convex backend)

## Phase 0: Outline & Research

必要な研究項目:
1. Convex実装パターンとベストプラクティス
2. トーナメント表生成アルゴリズム（シングルエリミネーション）
3. リアルタイム進捗更新のUI/UXパターン
4. React + TypeScript + TailwindCSSの最適な構成
5. pnpmワークスペース設定（必要に応じて）

**Output**: research.md with all NEEDS CLARIFICATION resolved

## Phase 1: Design & Contracts
*Prerequisites: research.md complete*

1. **Extract entities from feature spec** → `data-model.md`:
   - Tournament (大会), Player (参加者), Match (試合), Schedule (スケジュール)
   - Convexスキーマ形式で定義
   - リレーションシップとvalidation rules

2. **Generate API contracts** (Convex functions):
   - 参加者登録: registerPlayer
   - トーナメント作成: generateTournament
   - 試合結果入力: updateMatchResult
   - 進捗確認: getTournamentStatus
   - Output: `/contracts/convex-functions.md`

3. **Generate contract tests**:
   - Convex関数の入出力テスト
   - 各機能要件に対応するテストケース

4. **Extract test scenarios**:
   - ユーザーストーリーからE2Eテストシナリオ生成
   - quickstart.mdで動作確認手順

5. **Update CLAUDE.md**: 
   - プロジェクト情報、技術スタック、最近の変更を記録

**Output**: data-model.md, /contracts/*, failing tests, quickstart.md, CLAUDE.md

## Phase 2: Task Planning Approach
*This section describes what the /tasks command will do - DO NOT execute during /plan*

**Task Generation Strategy**:
- Convex schema定義タスク
- React コンポーネント作成タスク (参加申込、トーナメント表示、進捗確認)
- Convex functions実装タスク
- 統合テスト作成・実行タスク
- E2Eテスト作成・実行タスク

**Ordering Strategy**:
- 1. Convex schema & functions (コントラクトテスト付き)
- 2. Core componentsライブラリ (ユニットテスト付き)
- 3. Pages & routing (統合テスト付き)
- 4. E2Eテストシナリオ実装

**Estimated Output**: 20-25 numbered, ordered tasks in tasks.md

## Phase 3+: Future Implementation
*These phases are beyond the scope of the /plan command*

**Phase 3**: Task execution (/tasks command creates tasks.md)  
**Phase 4**: Implementation (execute tasks.md following constitutional principles)  
**Phase 5**: Validation (run tests, execute quickstart.md, performance validation)

## Complexity Tracking
*憲法チェックで違反がないため、この項目は空*

## Progress Tracking
*This checklist is updated during execution flow*

**Phase Status**:
- [x] Phase 0: Research complete (/plan command)
- [x] Phase 1: Design complete (/plan command)
- [x] Phase 2: Task planning complete (/plan command - describe approach only)
- [ ] Phase 3: Tasks generated (/tasks command)
- [ ] Phase 4: Implementation complete
- [ ] Phase 5: Validation passed

**Gate Status**:
- [x] Initial Constitution Check: PASS
- [x] Post-Design Constitution Check: PASS
- [x] All NEEDS CLARIFICATION resolved
- [x] Complexity deviations documented (None required)

---
*Based on Constitution v2.1.1 - See `/memory/constitution.md`*