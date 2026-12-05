---
type: Architecture Decision Record
title: "ADR-0009: 役割と権限の分離を、エンジンが強制する"
description: 役割ごとに使えるツール・書き込み範囲・読める情報・出せる判定をハーネスのデータとして定義し、コアがそれを強制する。
tags: [adr, roles, permissions, safety]
status: stable
generated: { by: claude-code/claude-opus-5-5, at: 2026-12-06T00:00:00+09:00 }
verified:
  - { by: human:user, at: 2026-12-06T07:55:12+09:00 }
sources:
  - id: design-session
    resource: このリポジトリで行った設計検討の Claude Code セッション（2026-12-05〜06）
    title: 設計方針の検討セッション
  - id: current-sdlc
    resource: ../references/current-sdlc.md
    title: 現在の SDLC（planning-session / implementation-session）
---

# 状態

採用（2026-12-06、人間が承認）

# 背景

- 現在の SDLC は、「役割と権限の分離」を出発点の考え方の一つにしている。これをスキル、メインエージェントとの会話セッション、サブエージェントという構成で実現している[^current-sdlc]。
- 構成やプロンプトによる分離は確率的である。implementer がルールを無視した振る舞いをした場面も、実際に何度かあった（[ADR-0005](./0005-workflow-as-code.md)）。

# 決定

- 役割（planner、orchestrator、implementer、validator、reviewer など）ごとに、次の項目をハーネスのデータとして定義する（[ADR-0004](./0004-versioned-harness-and-improvement-scope.md)）。
  - 使えるツール
  - 書き込める範囲
  - 読める情報
  - 出せる判定
- コアは、エージェントを呼び出すたびに役割を割り当て、定義から外れる操作を拒否する。役割の分離は、プロンプトによる注意ではなく、環境による強制で保証する（[ADR-0008](./0008-gate-and-deny-policy-as-harness.md) の「環境で拒否」）。
- 例：
  - implementer は、割り当てられた範囲の外に書き込めない。テストや検証設定にも書き込めない。
  - validator と reviewer は読み取り専用で、判定を返すだけにする。
  - 実装したエージェントに自分の Task を検証させないことは、エンジンが毎回新しいエージェントを割り当てることで保証する。
- 全イベントの出所には、「どの役割の、どのエージェントか」を記録する（[ADR-0006](./0006-signal-provenance-and-trust-tiers.md)）。
- 役割の定義を変えることはハーネスの変更なので、改善ループが提案し、人間の承認を経て適用する。ただし、役割の権限のうち環境での拒否にあたる部分を緩める変更は、人間だけが反映できる（[ADR-0008](./0008-gate-and-deny-policy-as-harness.md)）。

# 理由

- 権限の分離が確実に守られる。
- 実装役が検証の基準を都合よく変える、といった問題を構造的に防げる。
- 出所の記録に役割が含まれるので、役割ごとの成績（初回検証の成功率、判定の精度など）を測れる。

# 検討した代替案

- **現状どおり、サブエージェントの定義とプロンプトで分離する**：遵守が確率的で、違反を後から検出することしかできない。

# 影響

- 良い点：権限の分離が確実になり、役割ごとの計測ができる。
- 悪い点：役割と権限の定義を設計・保守する必要がある。定義が厳しすぎると作業が止まる。その場合は、例外を認めるのではなく、定義の方を見直す（[ADR-0005](./0005-workflow-as-code.md)）。エージェントが権限に阻まれた事実はイベントとして記録し、見直しの材料にする。

# 人間の判断（原文）

> 私の現在のSDLCの出発点は、「役割と権限の分離」と「コンテキスト管理」という考えが念頭にあります。この考えを、スキル、メインエージェントとの会話セッション、サブエージェントという形で構築しています。

> ADR-0009、ADR-0010を作成してください。内容は問題ないです。細かい文言は書き起こした後に最終チェックします

[^current-sdlc]: 現在の SDLC（planning-session / implementation-session）
