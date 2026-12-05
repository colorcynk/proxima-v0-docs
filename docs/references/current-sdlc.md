---
type: Reference
title: 現在の SDLC（planning-session / implementation-session）
description: 2026-12-05 時点の、Claude Code のスキルとサブエージェントによる開発ワークフローの要約。本ツールが出発点とするもの。
tags: [reference, sdlc]
status: stable
generated: { by: claude-code/claude-opus-5-5, at: 2026-12-05T01:35:00+09:00 }
verified:
  - { by: human:user, at: 2026-12-06T08:14:04+09:00 }
stale_after: 2027-03-05
sources:
  - id: planning-skill
    resource: ~/.claude/skills/planning-session/SKILL.md
    title: planning-session スキル
  - id: implementation-skill
    resource: ~/.claude/skills/implementation-session/SKILL.md
    title: implementation-session スキル
  - id: execution-protocol
    resource: ~/.claude/skills/implementation-session/references/execution-protocol.md
    title: Implementation Execution Protocol
  - id: artifact-contracts
    resource: ~/.claude/skills/planning-session/references/artifact-contracts.md
    title: Planning Artifact Contracts
  - id: agents
    resource: ~/.claude/agents/
    title: カスタムサブエージェント定義
---

# 概要

中規模以上の開発を、2つのスキルと8つのカスタムサブエージェントで進める。成果物は OKF v0.2 形式の Markdown で、実行状態は Plan ファイルに記録する。正本は上記の `sources` であり、この文書は 2026-12-05 時点の要約である。

# planning-session

成果物は、人間が承認した仕様（`docs/specs/<feature>.md`）と、レビューを通過した Plan（`docs/plans/<feature>.md`）[^planning-skill]。

1. 作業の枠組みを決める（成果、範囲、制約、仕様の種類）
2. 証拠を集める（`researcher` が外部の事実、`explorer` がリポジトリを調べる）
3. 仕様を書き、人間の承認を得る（承認は必須。承認後に `status: stable` と `human:<id>` の verified を付ける）
4. Plan を書く（Feature・Phase・Task の各 Contract、依存関係、受け入れ基準、検証コマンド、リスク、Execution State）
5. セッションモードを決める（`single` または `per-phase`。Phase 数と Task 数で推奨を出す）
6. `plan-reviewer` による敵対的レビュー（同じ原因の指摘は3回まで）
7. 軽微な指摘を review-notes に回す
8. 実装用のブランチを作り、成果物をコミットする

planning と implementation は別の会話で行う。

# implementation-session

レビュー済みの Plan を、Task・Phase・Feature の3段階の品質ゲートで実行する[^implementation-skill]。

- **Task**：`implementer` が実装（書き込み範囲は排他的に割り当てる）→ 毎回新しい `task-validator` が検証 → 結果は `PASS`、`FAIL`、`BLOCKED` のいずれか
- **Phase**：全 Task が `validated` になったら `phase-validator` が検証 → 結果は `PASS`、`FAIL_LOCAL`、`FAIL_PLAN`（`replanner` へ）、`BLOCKED` のいずれか
- **Feature**：`final-evaluator` が判定 → 結果は `GO`、`GO_WITH_RISKS`（人間が受け入れを判断）、`NO_GO` のいずれか
- **状態遷移**：Task は `pending` → `in_progress` → `implemented` → `validated`[^execution-protocol]
- **共通の規則**：同じ原因による修正は3回まで。Plan が実行状態の唯一の受け渡し手段で、会話の記憶には頼らない。コミットは `per-phase` の Phase 完了時だけ
- **Phase Handoff**：Phase ごとに、決定、インターフェース、見つかった制約、未解決のリスク、先送りした項目、検証メモ、コミットを追記する

# サブエージェント

`researcher`、`explorer`、`plan-reviewer`、`implementer`、`task-validator`、`phase-validator`、`replanner`、`final-evaluator`[^agents]

# 出所の記録

- 成果物の書式は OKF v0.2 に従う[^artifact-contracts]。
- 人間による検証は `human:<id>`、エージェントによる検証は `<agent-name>/<model-id>` で記録する。
- この仕組みは、[ADR-0006](../adr/0006-signal-provenance-and-trust-tiers.md) の出所の区別の土台として使える。ただし、文面を書いたのは AI である点に注意する。

[^planning-skill]: planning-session スキル
[^implementation-skill]: implementation-session スキル
[^execution-protocol]: Implementation Execution Protocol
[^artifact-contracts]: Planning Artifact Contracts
[^agents]: カスタムサブエージェント定義
