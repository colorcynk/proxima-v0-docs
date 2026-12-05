---
type: Architecture Decision Record
title: "ADR-0007: 既存の Claude Code の記録と Plan ファイルを、出所のラベル付きで取り込む"
description: 本ツールが育つまでの間も、既存の開発記録を学習材料として取り込む。ただし ADR-0006 の信頼度の段階を付け、新ツールで記録したデータより一段低く扱う。
tags: [adr, evolution, data, provenance]
status: stable
generated: { by: claude-code/claude-opus-5-5, at: 2026-12-05T01:35:00+09:00 }
verified:
  - { by: human:user, at: 2026-12-06T08:14:04+09:00 }
sources:
  - id: design-session
    resource: このリポジトリで行った設計検討の Claude Code セッション（2026-12-05）
    title: 設計方針の検討セッション
  - id: current-sdlc
    resource: ../references/current-sdlc.md
    title: 現在の SDLC（planning-session / implementation-session）
---

# 状態

採用（2026-12-05、人間が承認）

# 背景

- 現在の SDLC は Claude Code 上で動いている。Claude Code はセッション記録を `~/.claude/projects/` 配下に JSONL で残している。Plan ファイルにも、実行状態・検証結果・Decision Log が蓄積されている[^current-sdlc]。
- これらを使えば、本ツールの実行層が完成する前から、進化層の分析を実データで始められる。
- 一方で、これらの記録は出所が混在している（[ADR-0006](../adr/0006-signal-provenance-and-trust-tiers.md)）。

# 決定

**Claude Code のセッション記録**

- `origin.kind` が `human` の記録だけを段階 A とする。
- 出所のラベルがない記録は「出所不明」とし、A には入れない。
- ツールの実行結果は、内容に応じて B の候補とする。
- `subagents/` 配下の記録は、判定なら C、それ以外は D とする。

**Plan ファイル**

- 状態遷移、試行回数、検証結果は、git やテストログで裏付けが取れる範囲で B とする。
- 人間の verified イベントと Decision Log の人間の決定は「AI が要約した人間の信号」とする。セッション記録に原文が見つかった場合だけ、A に格上げする。
- 本文は D とする。

**共通**

- 既存データは出所を後から推定するので、新ツールで記録したデータより一段低い信頼度で扱う。
- 取り込みはプロジェクト単位のオプトインにする。`~/.claude/projects/` には業務のプロジェクトの記録も含まれるので、対象を明示的に選んだものに限る。
- 取り込んだデータは手元に保存する。外部に送るのは、分析に使う LLM API だけにする。業務のプロジェクトの記録を LLM に送ってよいかは、そのプロジェクトの取り扱いの決まりに従う。

# 理由

- 実データで早く手応えを得られ、進化層の設計を検証できる。
- 段階分けをしておけば、出所の混在による学習の偏りを防げる。

# 検討した代替案

- **取り込まない（新ツールで記録したデータだけを使う）**：安全だが、データがたまるまで進化層を検証できない。
- **区別せずに取り込む**：[ADR-0006](../adr/0006-signal-provenance-and-trust-tiers.md) の懸念がそのまま現実になる。

# 影響

- 良い点：進化層を、実行層と並行して実データで開発できる（[ロードマップ](../roadmap.md)の並行トラック）。
- 悪い点：Claude Code の記録形式は非公開の内部仕様で、変わる可能性がある。取り込み処理は壊れやすい前提で作り、形式の版を検出する。
- やること：取り込み対象のプロジェクトを選ぶ。秘密情報を伏せ字にする方法を決める（[未決事項](../open-questions.md)）。

# 人間の判断（原文）

承認の対象となった提案（AI の発言）：「取り込む」推奨は維持し、出所のラベルと段階を付けたうえで取り込む。

> 1は少し確認したい。セッション記録はエージェントと私の会話なので、重要な学習源になるのは間違いないと思います。Planファイルも似たような性質があると思ってよいですか？

> これは非常に重要な決定だと感じました。okです。ドキュメント化してください

[^current-sdlc]: 現在の SDLC（planning-session / implementation-session）
