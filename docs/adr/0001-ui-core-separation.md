---
type: Architecture Decision Record
title: "ADR-0001: UI とコアを分離し、Julia のコアを常駐させる"
description: エージェントのロジックを Julia の常駐プロセスに置き、UI は言語非依存のプロトコルでつながる差し替え可能なクライアントにする。
tags: [adr, architecture, process-model]
status: stable
generated: { by: claude-code/claude-opus-5-5, at: 2026-12-06T00:00:00+09:00 }
verified:
  - { by: human:user, at: 2026-12-06T08:14:04+09:00 }
sources:
  - id: design-session
    resource: このリポジトリで行った設計検討の Claude Code セッション（2026-12-05）
    title: 設計方針の検討セッション
  - id: hermes-agent
    resource: https://github.com/NousResearch/hermes-agent
    title: NousResearch/hermes-agent
  - id: opencode-1-0
    resource: https://newreleases.io/project/github/sst/opencode/release/v1.0.0
    title: opencode v1.0.0 release
---

# 状態

採用（2026-12-05、人間が承認）

# 背景

- Julia は、パッケージの読み込みと JIT コンパイルのせいで、起動してから最初に応答するまでに時間がかかる。CLI として毎回起動すると、この待ちが体験を損なう。
- 改善案を評価するには、過去のタスクを画面なしで再実行する必要がある（[ADR-0004](../adr/0004-versioned-harness-and-improvement-scope.md)）。そのため、エージェントのロジックが UI に依存してはならない。
- 先例：Hermes Agent は Python のコアを JSON-RPC サーバとして stdio と WebSocket で公開し、React 製の TUI がそれを子プロセスとして起動している[^hermes-agent]。OpenCode も、サーバと TUI クライアントに分かれた構成をとっている[^opencode-1-0]。

# 決定

- エージェントのロジック（実行層、ワークフロー層、進化層）は、すべて Julia のコアに置く。
- UI は描画と入力だけを担当する薄いクライアントにする。
- 両者は JSON-RPC 2.0 で、双方向にやり取りする。最初は stdio を使い、後から Unix ソケットや WebSocket を追加する。
- 最初は、TUI がコアを子プロセスとして起動する。起動の待ちが問題になったら、sysimage の作成、次にデーモン化の順で対策する。
- プロトコルのメッセージには、最初からセッション ID を含める。通信方式（stdio、Unix ソケットなど）はプロトコルから切り離しておく。

# 理由

- コアを常駐させれば、起動のコストは最初の1回だけになり、UI はすぐに画面を出せる。
- UI を差し替えられる。TUI から始めて、ヘッドレス実行、IDE 拡張、Web UI へ広げられる。
- 言語選定を誤ったときの損失が UI 層だけで済む。

**最初から sysimage やデーモンにしない理由**

待ちを実際に測る前に複雑さを抱え込まないため。また、どちらも開発中には逆効果になる面があるため。

- sysimage：依存パッケージを変えるたびに作り直しが必要で、数分かかる。焼き込んだコードは Revise.jl で書き換えられないので、入れられるのは安定した依存だけになる。作り直しを忘れて古いイメージのまま動く問題も起きやすい。
- デーモン：起動・停止・後始末の管理が必要になる。コードを変えた後も古いデーモンが動き続けると、各実行がどの版で動いたかの記録（[ADR-0004](../adr/0004-versioned-harness-and-improvement-scope.md)）が狂う。複数セッションでプロセスを共有するので、作業ディレクトリや環境変数の分離、障害の波及、ソケットの権限も考える必要がある。開発中はどうせコアを頻繁に再起動するので、得られる利点が小さい。
- 子プロセス：TUI を閉じればコアも終わり、1セッション＝1プロセスで分離される。障害がそのセッションの中で閉じ、stdio はデバッグしやすい。
- 待ちの隠し方：UI を先に出しておけば、人間が最初のプロンプトを打つ数秒の間に Julia の読み込みが裏で進む。それでも待ちが残るかどうかは、起動時間をイベントとして記録して数字で判断する（[ADR-0003](../adr/0003-event-log-from-day-one.md)）。
- 移行のしやすさ：セッション ID をメッセージに含め、通信方式を切り離しておけば、後からデーモンへ移行するコストは小さい。

# 検討した代替案

- **Julia 単独の CLI（UI もコアも Julia）**：起動時間の問題が残り、端末 UI のエコシステムも若い（[ADR-0002](../adr/0002-language-selection.md)）。
- **UI 側の言語にロジックも書き、Julia はツールとして呼ぶだけ**：Julia を選ぶ動機（多重ディスパッチ、マクロ、データ分析）が活きない。

# 影響

- 良い点：UI の差し替え、ヘッドレス実行、起動待ちの隠蔽ができる。
- 悪い点：2つのランタイムとプロトコルの保守が必要になる。プロセス間の障害（片方だけ落ちる、パイプが詰まる）への対処も要る。
- やること：プロトコルの正本を `docs/protocol/` で定義する。プロセスモデルの詳細は[未決事項](../open-questions.md)で扱う。

# 人間の判断（原文）

> ただ、仰る通り設計の方が大事そうで、UIとコアを分離して、コアはJuliaで常駐するのが良さそうです。UIは差替えられるのであれば、まずは本命からスタートして、かつ軽量なもので始めるのがよいのかな、と思いました。

> 3も理解しました。提案通り、最初は子プロセス方式を採用しましょう

[^hermes-agent]: NousResearch/hermes-agent
[^opencode-1-0]: opencode v1.0.0 release
