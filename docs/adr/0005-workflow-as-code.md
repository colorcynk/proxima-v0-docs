---
type: Architecture Decision Record
title: "ADR-0005: ワークフローの規則をプロンプトではなくコードで保証する"
description: 現在の SDLC がプロンプトで守らせている状態遷移や不変条件を Julia の状態遷移として実装し、LLM には判断だけを任せる。
tags: [adr, workflow, verification]
status: stable
generated: { by: claude-code/claude-opus-5-5, at: 2026-12-06T00:00:00+09:00 }
verified:
  - { by: human:user, at: 2026-12-06T08:14:04+09:00 }
sources:
  - id: design-session
    resource: このリポジトリで行った設計検討の Claude Code セッション（2026-12-05）
    title: 設計方針の検討セッション
  - id: current-sdlc
    resource: ../references/current-sdlc.md
    title: 現在の SDLC（planning-session / implementation-session）
  - id: chatgpt-agentic-sdlc
    resource: ../references/chatgpt-agentic-sdlc.md
    title: Agentic SDLC 改善案（ChatGPT との会話の要約）
---

# 状態

採用（2026-12-06、人間が承認）

# 背景

現在の SDLC では、次のような規則を、LLM が指示に従うことで守らせている[^current-sdlc]。

- Task の状態遷移（`pending` → `in_progress` → `implemented` → `validated`）と Phase の状態遷移
- 同じ原因による修正は3回まで。3回目で止めて人間に尋ねる
- 検証は毎回新しいエージェントで行い、実装役に自分の Task を検証させない
- 実装役ごとに書き込み範囲を排他的に割り当てる
- コミットは `per-phase` モードの Phase 完了時だけ。push はしない（この規則は制限しすぎだったため、[ADR-0008](./0008-gate-and-deny-policy-as-harness.md) で見直した。新ツールでは main への push と merge だけを環境で拒否し、ブランチへの push と PR の作成は自動化する）
- 仕様が人間の承認済みで、Plan がレビューを通過していなければ、実装を始めない

プロンプトによる強制は確率的である。守られたかどうかも、会話を読まなければ分からない。

# 決定

- 上の規則を、ワークフロー層の状態遷移とその不変条件として Julia で実装する。
- LLM には、計画の作成、実装、検証の判定、失敗の分類など、判断が必要な部分だけを任せる。
- 状態遷移はすべてイベントとして記録する（[ADR-0003](../adr/0003-event-log-from-day-one.md)）。
- ワークフロー定義はハーネスのデータとして持ち、版を管理する（[ADR-0004](../adr/0004-versioned-harness-and-improvement-scope.md)）。エンジンはそれを解釈して実行する。
- 遷移は「(状態, イベント)」に対する多重ディスパッチで実装する。

# 理由

- 規則が確実に守られる。
- 状態遷移がイベントとして正確に残るので、試行回数や初回検証の成功率などの計測が信頼できるものになる。
- ChatGPT との会話で整理された Memory の成熟段階でいう Level 3「仕組みにする」を、SDLC 自身に当てはめることになる[^chatgpt-agentic-sdlc]。

# 検討した代替案

- **現状どおりスキル（プロンプト）で駆動する**：柔軟だが、遵守が確率的で計測も不正確になる。
- **すべてをコードで固定する**：LLM の判断の余地がなくなる。ワークフローの改善もコード変更になり、[ADR-0004](../adr/0004-versioned-harness-and-improvement-scope.md) の範囲限定と相性が悪い。

# 影響

- 良い点：規則の遵守が確実になり、計測が正確になる。
- 悪い点：ワークフロー定義の表現力を設計する必要がある。定義で表現できない例外的な進め方がしにくくなる。
- 例外の扱い：例外を許容しにくいことは意図した性質である。規則が実情に合わないときは、例外を認めるのではなく、規則の方を見直す。エージェントが規則に阻まれた事実はイベントとして記録し、規則を見直す材料にする。
- やること：ワークフロー定義の形式（YAML か TOML か）を決める（[未決事項](../open-questions.md)）。ハーネスの定義にマクロは使わない（[ADR-0004](./0004-versioned-harness-and-improvement-scope.md)）。

# 人間の判断（原文）

> ADR-0005については是非提案通りにしてほしい。実際、現在のSDLCではimplementerエージェントがルールを無視した挙動を行った、というようなシーンに何度か遭遇している。それが大きな問題になったことがないのも事実ではあるが、規則は守られるべきであるし、そのために例外許容がしにくく問題が起きたら規則の方を見直す、という方が望ましいと考える

[^current-sdlc]: 現在の SDLC（planning-session / implementation-session）
[^chatgpt-agentic-sdlc]: Agentic SDLC 改善案（ChatGPT との会話の要約）
