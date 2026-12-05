---
type: Vision
title: Proxima ビジョン
description: 自分用の「自己改善する開発システム」の中核となる CLI エージェントツールの目的・前提・成功の姿・非目標。
tags: [vision]
status: stable
generated: { by: claude-code/claude-opus-5-5, at: 2026-12-05T01:35:00+09:00 }
verified:
  - { by: human:user, at: 2026-12-06T08:14:04+09:00 }
sources:
  - id: design-session
    resource: このリポジトリで行った設計検討の Claude Code セッション（2026-12-05）
    title: 設計方針の検討セッション
  - id: chatgpt-agentic-sdlc
    resource: ./references/chatgpt-agentic-sdlc.md
    title: Agentic SDLC 改善案（ChatGPT との会話の要約）
  - id: current-sdlc
    resource: ./references/current-sdlc.md
    title: 現在の SDLC（planning-session / implementation-session）
---

# 目的

Proxima（リポジトリ名に基づく仮称）は、次のシステムの中核を担う CLI エージェントツールである。

> AIエージェントがソフトウェア開発を行い、その開発経験から学習し、開発方法そのものを改善し続けるシステム[^design-session]

Claude Code のように日常の開発で使える操作感を持ちながら、開発の記録・検証・学習・プロセス改善を一体として扱う。CLI はこのシステムを操作する画面の一つであり、システムそのものではない。

# 前提

- **自分用である。** 配布はしない。評価の軸は「自分がどれだけ満足できるか」。
- **好みの基準。** 最も好きなのは Claude Code、次点は Hermes Agent。ほかに Gemini CLI、Antigravity、Codex、Crush を使ったことがある。
- **Julia の思想を活かす。** コアは Julia で書き、Julia が苦手な部分（端末 UI など）は他言語に任せる。
- **出発点は現在の SDLC。** `planning-session`、`implementation-session` とそのサブエージェント群[^current-sdlc]を作り直すのではなく、検証・学習・改善の仕組みを外側に加えて進化させる[^chatgpt-agentic-sdlc]。

# 3つの能力

| 能力 | 内容 | 担う層（[アーキテクチャ](./architecture.md)） |
| --- | --- | --- |
| 開発 | 要求を理解し、計画・設計・実装する | 実行層、ワークフロー層 |
| 検証 | 成果を確かめ、問題を特定して修正し、品質を保証する | ワークフロー層（検証器、承認ゲート） |
| 進化 | 経験から学び、知識を蓄積し、開発方法そのものを改善する | 進化層（イベントストア、Memory、改善ループ） |

# 成功の姿

- 日常の開発で、Claude Code の代わりに使いたいと思える操作感がある。
- 開発中のすべての実行が出所付きで記録され、後から分析できる。
- 人間による差し戻しや介入の回数が、ハーネスの改善によって時間とともに減っていく。これは人間と環境の信号で測り、AI の判定では測らない（[ADR-0006](./adr/0006-signal-provenance-and-trust-tiers.md)）。
- ハーネスへの改善はすべて人間の承認を経て適用され、版が管理され、元に戻せる（[ADR-0004](./adr/0004-versioned-harness-and-improvement-scope.md)）。

# 非目標

- 配布、マルチユーザー対応、チームでの利用（当面）。
- Anthropic の大規模な仕組み（本番トラフィックのシャドー実行など）をそのまま再現すること。
- エージェントの数を増やすこと自体。
- AI の判定だけで自己改善が完結すること。

# 人間の判断（原文）

[ADR-0006](./adr/0006-signal-provenance-and-trust-tiers.md) に従い、この文書の根拠となった人間の発言を原文のまま残す。上の本文は AI による要約である。

> 私はJulia言語の思想が大好きなので、CLIでAIエージェントを動かすツールを「Julia + 他の言語」を組み合わせて作ることを考えています。Claude CodeやHermes Agentのようなものをイメージしています。Julia が好きとは言え、単独ではデザイン性やユーザビリティの高いツールは難しいのか思っており、Julia が苦手な部分は多言語を用いる想定です。

> 前提として、配布することは考えておらず、自分用のツールとして開発予定です。よって、UIも使い勝手もどれだけ自分が満足できるか、が重要です。
> 私はCLIツールとしてはClaude Code, Hermes, Gemini, Antigravity, Codex, Crushを触ったことがあります。最も好きなのはClaude Codeで、次点はHermesです。

> 会話にもある通り、欲しいのは「AIエージェントがソフトウェア開発を行い、その開発経験から学習し、開発方法そのものを改善し続けるシステム」であり、このツールはその中核を担うものとして作りたいと考えています。最初からこれを考慮して設計を考えたいです。

[^design-session]: 設計方針の検討セッション
[^current-sdlc]: 現在の SDLC（planning-session / implementation-session）
[^chatgpt-agentic-sdlc]: Agentic SDLC 改善案（ChatGPT との会話の要約）
