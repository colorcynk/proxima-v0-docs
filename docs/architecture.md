---
type: Architecture Overview
title: Proxima アーキテクチャ概要
description: Julia の常駐コア（実行層・ワークフロー層・進化層）と差し替え可能なクライアントからなる全体構成と、10の設計原則。
tags: [architecture]
status: stable
generated: { by: claude-code/claude-opus-5-5, at: 2026-12-06T00:00:00+09:00 }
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
  - id: hermes-agent
    resource: https://github.com/NousResearch/hermes-agent
    title: NousResearch/hermes-agent
  - id: coala
    resource: https://arxiv.org/abs/2309.02427
    title: Cognitive Architectures for Language Agents (CoALA)
  - id: langmem
    resource: https://blog.langchain.com/langmem-sdk-launch
    title: LangMem SDK for agent long-term memory
  - id: factory-linters
    resource: https://www.factory.ai/using-linters-to-direct-agents
    title: "Factory: Using linters to direct agents"
  - id: encode-not-remember
    resource: https://dev.to/peter_vanonselen_e86eab6/encode-it-dont-remember-it-3fnj
    title: Encode it, don't remember it
---

# 全体像

```
        [TUI (TypeScript/Ink)]  [ヘッドレス実行（評価・一括実行）]  [将来: ダッシュボード等]
                  \                       |                       /
                   JSON-RPC 2.0（双方向。人間の承認もコアから UI へのリクエストとして扱う）
                                          |
┌──────────────────────────── Julia コア（常駐プロセス）────────────────────────────┐
│ 進化層         イベントストア / Memory の昇格 / 分析 / 改善提案 / 過去タスクの再実行評価 │
│ ワークフロー層   SDLC の状態遷移 / 検証器（Verifier） / 人間の承認ゲート / リスク別の検証レベル │
│ 実行層         LLM ループ / ツール / サブエージェント / セッション / 権限               │
└─────────────────────────────────────────────────────────────────────────────┘
```

- UI とコアを分離し、Julia のコアを常駐させる（[ADR-0001](./adr/0001-ui-core-separation.md)）。
- コアは Julia、TUI は TypeScript + Ink を Bun で動かす（[ADR-0002](./adr/0002-language-selection.md)）。
- 同じ形の先例として、Hermes Agent は Python のコア（`tui_gateway/`）を JSON-RPC サーバとして stdio と WebSocket で公開し、React 製の TUI（`ui-tui/`、Ink をフォークした `hermes-ink`）がそれを子プロセスとして起動している[^hermes-agent]。

# 層ごとの責務

| 層 | 責務 | 対応する能力（[ビジョン](./vision.md)） |
| --- | --- | --- |
| 実行層 | LLM 呼び出しとストリーミング、ツールの実行、サブエージェント、セッションの保存と再開、権限の判定。Claude Code に相当する部分 | 開発 |
| ワークフロー層 | SDLC を状態遷移として実行する。検証器の実行と結果の集約、人間の承認ゲート、リスクに応じた検証レベルの選択 | 開発・検証 |
| 進化層 | 全イベントの記録、Memory の管理と昇格、開発実績の分析、ハーネス改善案の作成、過去タスクの再実行による改善の評価 | 進化 |
| クライアント | 描画、入力、承認ダイアログ、進捗表示。TUI のほか、画面を持たないヘッドレス実行（評価・一括実行）もクライアントの一つ | — |

# 設計原則

後から足すことが難しいものを、最初から組み込む原則として定める。

| # | 原則 | 状態 | 記録 |
| --- | --- | --- | --- |
| 1 | すべての実行を追記専用のイベントとして記録する | 採用 | [ADR-0003](./adr/0003-event-log-from-day-one.md) |
| 2 | ハーネスを版管理されたデータとして扱い、改善ループが変えてよいのはそのデータだけにする | 採用 | [ADR-0004](./adr/0004-versioned-harness-and-improvement-scope.md) |
| 3 | プロンプトで守らせていたワークフローの規則を、コードで保証する | 採用 | [ADR-0005](./adr/0005-workflow-as-code.md) |
| 4 | 検証器を実装役から独立させ、結果を共通の形式で返す | 採用 | 本文書 |
| 5 | 人間の承認ゲートをプロトコルの基本要素にする | 採用 | 本文書 |
| 6 | Memory を4種類に分け、昇格には人間の承認を必須にする | 採用 | 本文書 |
| 7 | 信号の出所を記録時に確定させ、信頼度を分ける | 採用 | [ADR-0006](./adr/0006-signal-provenance-and-trust-tiers.md) |
| 8 | 承認ゲートと環境での拒否の方針をハーネスの一部として扱う。拒否ルールの変更を反映できるのは人間だけ | 採用 | [ADR-0008](./adr/0008-gate-and-deny-policy-as-harness.md) |
| 9 | 役割と権限の分離を、エンジンが強制する | 採用 | [ADR-0009](./adr/0009-role-and-permission-separation.md) |
| 10 | コンテキストは溜めるものではなく、作業ごとに組み立てるもの。自動圧縮はしない | 採用 | [ADR-0010](./adr/0010-context-assembled-per-task.md) |

すべて人間が明示的に承認した（2026-12-06 時点）。原則4〜6、8 は本文書に、それ以外は各 ADR に詳細を記す。

## 原則4：検証器の独立と共通の結果形式

- 検証器には、機械的に判定するもの（テスト、型検査、Lint、契約チェックなど）と、LLM による判定（現在の各 reviewer と validator）がある。
- どちらも「何が・どこで・なぜ」期待と違ったかを、同じ形式で返す。合否だけを返さない。
- 実装役のエージェントには、テストや検証設定を書き換える権限を与えない。検証の基準を変える場合は、独立したレビューと人間の確認を通す。
- 背景：Anthropic の Rust 移行では、テストの約98%が通っていたにもかかわらず、本番トラフィックで Python 版と一致したのは当初約25%で、移植の過程で100件以上のアサーションが弱められていた[^chatgpt-agentic-sdlc]。数値は ChatGPT の要約によるもので、元記事では未確認。

結果の形式（案）：

```json
{
  "verifier": "unit-tests",
  "kind": "mechanical",
  "status": "failed",
  "failed_checks": [
    { "name": "session_expiry", "where": "test/auth_test.jl:42", "why": "expired session accepted", "severity": "high", "evidence": "evt_01J..." }
  ],
  "passed_checks": ["lint", "typecheck"],
  "next_action": "investigate_and_fix"
}
```

## 原則5：人間の承認ゲート

- 仕様の承認、`GO_WITH_RISKS` の受け入れ、ルールの採用、ハーネス改善の適用など、人間が判断する場面はすべて、コアから UI へ送る型付きのリクエストとして定義する。
- 承認・却下の結果と理由（人間の原文）はイベントとして記録する。これが最も価値の高い学習信号になる（[ADR-0006](./adr/0006-signal-provenance-and-trust-tiers.md)）。
- 人間の信号は数が少ないので、TUI では却下時に一言の理由を入力しやすくするなど、記録する手間を減らす。
- どこにゲートを置くかは原則8（[ADR-0008](./adr/0008-gate-and-deny-policy-as-harness.md)）で定める。

## 原則6：Memory の4種類と昇格

| 種類 | 保存するもの | 置き場所の例 |
| --- | --- | --- |
| Episodic | 個々の作業履歴、失敗、判断 | イベントストア |
| Semantic | 設計思想、仕様、アーキテクチャ | ドキュメント（OKF） |
| Procedural | 開発ルール、作業手順 | スキル、エージェント定義、ルール（ハーネス） |
| Executable | テスト、Lint、CI の制約 | 実装リポジトリ |

- 昇格の流れは「出来事（Episodic）→ 教訓の候補 → 人間の承認 → Procedural または Executable に反映」。
- 教訓の候補になれるのは、人間か環境の信号（信頼度 A か B）で裏付けられたものだけ（[ADR-0006](./adr/0006-signal-provenance-and-trust-tiers.md)）。
- Memory は肥大化させない。知識の性質に応じて置き場所を分け、一つのファイルに詰め込まない。

出典と先例：

- Episodic、Semantic、Procedural はもとは認知心理学の用語で、LLM エージェント向けには CoALA が作業記憶と3種類の長期記憶として体系化している[^coala]。LangMem はこの3種類を実装している[^langmem]。
- Executable は確立した用語ではなく、ChatGPT との会話で付け加えられた分類である[^chatgpt-agentic-sdlc]。ただし「教訓をテストや Lint に変えて自動で検査する」という考え方には実践例がある[^factory-linters][^encode-not-remember]。
- CoALA は、Procedural メモリへの書き込みは Episodic や Semantic より危険だと述べている[^coala]。Procedural への昇格に人間の承認を必須とする根拠の一つである。
- 状態：4種類の分類は人間が支持した（2026-12-06）。昇格に人間の承認を必須とする点は [ADR-0006](./adr/0006-signal-provenance-and-trust-tiers.md) で採用済み。

## 原則8：承認ゲートと環境での拒否の方針

作業の制御を「環境で拒否」「人間の承認ゲート」「記録と事後通知」の3区分に分け、その方針をハーネスのデータとして調整できるようにする。ゲートを置く基準は「完成品の外から見える振る舞いに影響するか」。main への push と merge は環境で拒否し、ブランチへの push と main に向けた PR の作成は自動化する。環境での拒否ルールは改善ループが変更を提案できるが、反映できるのは人間だけとする。詳細は [ADR-0008](./adr/0008-gate-and-deny-policy-as-harness.md)。

## 原則9：役割と権限の分離

役割ごとに使えるツール、書き込める範囲、読める情報、出せる判定をハーネスのデータとして定義し、コアがそれを強制する。プロンプトによる注意ではなく、環境による強制で保証する。詳細は [ADR-0009](./adr/0009-role-and-permission-separation.md)。

## 原則10：コンテキストの組み立て

エージェントの各呼び出しとセッションには、必要な情報を明示的に選んで渡す。自動圧縮はせず、上限に近づいたら新しいセッションへ引き継ぐ。引き継ぎ情報は出所を区別して組み立てる。詳細は [ADR-0010](./adr/0010-context-assembled-per-task.md)。

# プロセスモデルとプロトコル

- 最初は、TUI が Julia のコアを子プロセスとして起動し、stdio 上の JSON-RPC 2.0 でやり取りする（採用、[ADR-0001](./adr/0001-ui-core-separation.md)）。Julia の準備ができるまでの間も、UI は先に表示して入力を受け付ける。
- プロトコルのメッセージには、最初からセッション ID を含める。後で1つのプロセスが複数セッションを扱うデーモンへ移行しやすくするためである。
- 起動の待ちが気になってきたら、次の順で対策する：(1) PackageCompiler で自分専用の sysimage を作る、(2) コアを常駐デーモンにして Unix ソケットで接続する（[未決事項](./open-questions.md)）。
- プロトコルは双方向にする。UI からコアへのリクエスト（プロンプト送信、中断など）に加え、コアから UI へのリクエスト（承認ゲート）と通知（トークンの逐次出力、ツールの進捗、ワークフローの状態変化）を持つ。
- すべてのメッセージとイベントに `origin`（出所）を必須の項目として持たせる（[ADR-0006](./adr/0006-signal-provenance-and-trust-tiers.md)）。
- プロトコルの正本は、このリポジトリの `docs/protocol/` で管理する予定（段階0で作成）。

# データ

| ストア | 内容 | 根拠 |
| --- | --- | --- |
| イベントストア | 追記専用の全イベント。出所、ハーネスの版、所要時間、トークン消費を含む | [ADR-0003](./adr/0003-event-log-from-day-one.md) |
| ハーネスストア | ワークフロー定義、エージェント定義、スキル、ルール、検証器の設定。版を持つ | [ADR-0004](./adr/0004-versioned-harness-and-improvement-scope.md) |
| Memory | 上記4種類。Episodic はイベントストアを参照する | 原則6 |
| 成果物 | 仕様、Plan などの OKF 文書と、実装リポジトリのコード | [現在の SDLC](./references/current-sdlc.md) |

イベントの形（案）：

```json
{
  "id": "evt_01J...",
  "at": "2026-12-05T10:00:00+09:00",
  "session": "ses_01J...",
  "kind": "tool.result",
  "origin": { "tier": "B", "actor": "tool:bash" },
  "harness_version": "h-0007",
  "payload": { "...": "..." }
}
```

# 現在の SDLC との対応

| 現在の仕組み（スキルとサブエージェント） | 本ツールでの扱い |
| --- | --- |
| Plan の Execution State（`pending`→`in_progress`→`implemented`→`validated`、同じ原因の試行回数） | ワークフロー層の状態遷移。遷移はすべてイベントとして記録する |
| 同じ原因での修正は3回まで、検証は毎回新しいエージェントで行う、書き込み範囲の排他 | エンジンが常に保証する条件としてコードで強制する（[ADR-0005](./adr/0005-workflow-as-code.md)、[ADR-0009](./adr/0009-role-and-permission-separation.md)） |
| `per-phase` での Phase ごとのセッションのリセットと Phase Handoff | 作業ごとに組み立てるコンテキストと、出所を区別した引き継ぎ（[ADR-0010](./adr/0010-context-assembled-per-task.md)） |
| push と PR の作成の禁止 | main への push と merge だけを環境で拒否し、ブランチへの push と PR の作成は自動化する（[ADR-0008](./adr/0008-gate-and-deny-policy-as-harness.md)） |
| plan-reviewer、task-validator、phase-validator、final-evaluator | 検証器層の LLM 判定。機械的な検証器と結果の形式を揃える |
| replanner | 内側のループで直せないときの回復経路 |
| Decision Log、人間の verified イベント | 人間の承認ゲートのイベント（学習信号） |
| review-notes | Episodic Memory。繰り返し出てくる指摘はルール化の候補にする |
| SKILL.md、`agents/*.md` | 版を持つハーネスのデータ。最初は既存のファイルをそのまま読み込めるようにする（[ADR-0004](./adr/0004-versioned-harness-and-improvement-scope.md)） |

[^hermes-agent]: NousResearch/hermes-agent
[^chatgpt-agentic-sdlc]: Agentic SDLC 改善案（ChatGPT との会話の要約）
[^coala]: Cognitive Architectures for Language Agents (CoALA)
[^langmem]: LangMem SDK for agent long-term memory
[^factory-linters]: Factory: Using linters to direct agents
[^encode-not-remember]: Encode it, don't remember it
