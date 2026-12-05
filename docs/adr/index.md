# 決定記録（ADR）

「採用」は人間が明示的に承認したもの、「提案」は承認待ちのもの。2026-12-06 時点ですべて採用。

* [ADR-0001: UI とコアを分離し、Julia のコアを常駐させる](0001-ui-core-separation.md) - 採用。エージェントのロジックを Julia の常駐プロセスに置き、UI は差し替え可能なクライアントにする。
* [ADR-0002: コアは Julia、TUI は TypeScript + Ink（Bun）](0002-language-selection.md) - 採用。TUI はビルドせずに Bun で直接動かす。
* [ADR-0003: すべての実行を初日から追記専用のイベントとして記録する](0003-event-log-from-day-one.md) - 採用。出所付きの追記専用イベントを段階0から記録する。
* [ADR-0004: ハーネスを版管理されたデータとし、改善ループが変えてよい範囲をそこに限定する](0004-versioned-harness-and-improvement-scope.md) - 採用。Julia のコードは通常の SDLC を通して変える。
* [ADR-0005: ワークフローの規則をプロンプトではなくコードで保証する](0005-workflow-as-code.md) - 採用。状態遷移と不変条件を Julia で実装し、LLM には判断だけを任せる。
* [ADR-0006: 信号の出所を記録時に確定させ、信頼度を4段階に分ける](0006-signal-provenance-and-trust-tiers.md) - 採用。AI だけの信号では学習が閉じないようにする。
* [ADR-0007: 既存の Claude Code の記録と Plan ファイルを、出所のラベル付きで取り込む](0007-legacy-data-ingestion.md) - 採用。新ツールで記録したデータより一段低い信頼度で扱う。
* [ADR-0008: 承認ゲートと環境での拒否の方針をハーネスの一部として扱う](0008-gate-and-deny-policy-as-harness.md) - 採用。拒否ルールの変更を反映できるのは人間だけ。
* [ADR-0009: 役割と権限の分離を、エンジンが強制する](0009-role-and-permission-separation.md) - 採用。役割ごとの権限をハーネスのデータで定義し、コアが強制する。
* [ADR-0010: コンテキストは溜めるものではなく、作業ごとに組み立てるもの](0010-context-assembled-per-task.md) - 採用。自動圧縮はせず、新しいセッションへ引き継ぐ。
