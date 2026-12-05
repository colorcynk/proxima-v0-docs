---
type: Architecture Decision Record
title: "ADR-0002: コアは Julia、TUI は TypeScript + Ink（Bun）"
description: コアを Julia、最初の UI を TypeScript + React + Ink で書き、ビルドせずに Bun で直接動かす。
tags: [adr, language, ui]
status: stable
generated: { by: claude-code/claude-opus-5-5, at: 2026-12-05T01:35:00+09:00 }
verified:
  - { by: human:user, at: 2026-12-06T08:14:04+09:00 }
sources:
  - id: design-session
    resource: このリポジトリで行った設計検討の Claude Code セッション（2026-12-05）
    title: 設計方針の検討セッション
  - id: hermes-agent
    resource: https://github.com/NousResearch/hermes-agent
    title: NousResearch/hermes-agent
  - id: julia-1-13
    resource: https://julialang.org/blog/2026/09/julia-1.13-highlights/
    title: Julia 1.13 Highlights
  - id: julia-1-12
    resource: https://julialang.org/blog/2025/10/julia-1.12-highlights/
    title: Julia 1.12 Highlights
  - id: tachikoma
    resource: https://discourse.julialang.org/t/ann-tachikoma-jl-a-terminal-ui-framework-for-julia/135878
    title: "[ANN] Tachikoma.jl — A terminal UI framework for Julia"
  - id: opencode-1-0
    resource: https://newreleases.io/project/github/sst/opencode/release/v1.0.0
    title: opencode v1.0.0 release
  - id: opentui
    resource: https://betterstack.com/community/guides/scaling-nodejs/opentui-react/
    title: "OpenTUI: React-Based Terminal UIs with a Zig Rendering Core"
  - id: mcp-jl
    resource: https://juliasmlm.github.io/ModelContextProtocol.jl/stable
    title: ModelContextProtocol.jl
---

# 状態

採用（2026-12-05、人間が承認）

# 背景

- Julia の思想を活かしたいが、Julia だけではデザイン性と使いやすさの高い CLI を作るのは難しいと考えている。
- 配布はしない自分用のツールで、評価の軸は自分の満足度である。
- 最も好きな CLI は Claude Code、次点は Hermes Agent。どちらも React + Ink で作られている（Hermes は Ink をフォークして使っている[^hermes-agent]）。
- 普段から Bun を使っている。

# 決定

- **コア：Julia。** 実行層、ワークフロー層、進化層のすべてを Julia で書く。
- **TUI：TypeScript + React + Ink。** 単一バイナリにはまとめず、Bun で直接動かす（`bun run`）。
- **Julia は juliaup で入れたものを前提にする。** ランタイムの同梱や `juliac --trim`（1.12 で実験的に導入[^julia-1-12]）は使わない。

# 理由

**Julia をコアにする理由**

- 多重ディスパッチで「プロバイダ × メッセージ型 × ツール」や「(状態, イベント)」の組み合わせを自然に書ける。
- マクロで、ツール定義やワークフロー定義を書くための小さな言語を作れる。
- Task と Channel で、ストリーミングやツールの並列実行を書ける。
- 進化層の中身（開発実績の統計、パターンの抽出、改善の前後比較）は、Julia が最も得意とするデータ分析そのものである。
- 開発中は Revise.jl でコードを書き換えながら動かせる。

**TS + Ink を UI にする理由**

- 好きな2つの CLI と同じ技術なので、好みの操作感を再現しやすい。
- Claude Code のように、画面を占有せずに端末のスクロールバックへ会話を流していく表示が Ink の標準である。
- React の書き方で、UI を最も速く試し直せる。
- 配布しないので、単一バイナリ化や軽さの面で他言語を選ぶ理由がない。

**Julia だけで作らない理由**

- 起動時間：Julia 1.13 で起動とプリコンパイルは改善された[^julia-1-13]が、パッケージを読み込むと CLI としては待ちを感じる。
- 端末 UI：Tachikoma.jl（Elm 風の設計で、30種以上のウィジェット）が登場して状況は良くなっている[^tachikoma]。ただ、Markdown 描画、ハイライト、全角文字と IME、Windows の端末対応では、まだ JS・Rust・Go ほど使われた実績がない。
- SDK：Anthropic・OpenAI・MCP の公式 SDK は Julia 向けにない（MCP は ModelContextProtocol.jl などのコミュニティ実装[^mcp-jl]）。LLM の呼び出しは HTTP と SSE で自前実装する。ここは Julia で作る価値がある部分なので、受け入れてよいコストと判断した。

# 検討した代替案

| 候補 | 判断 |
| --- | --- |
| Rust（ratatui、Codex CLI と同じ） | 主な利点は単一バイナリでの配布と OS サンドボックス。配布しないので見送る。サンドボックス付きのコマンド実行部分だけを後から Rust で切り出す余地は残す |
| Go（Bubble Tea、Crush と同じ） | 見た目の初期値はきれいだが、OpenCode は性能と機能の限界を理由に Bubble Tea から OpenTUI へ移った[^opencode-1-0] |
| TS + OpenTUI（OpenCode と同じ） | 描画性能は高い[^opentui]が、画面全体を使うアプリ向きの作りで、Claude Code のような表示とは方向が違う。Ink で性能が足りなくなったときの移行先として残す |
| Julia 単独（Tachikoma.jl） | 上記「Julia だけで作らない理由」のとおり。プロトコルを固めた後で、純 Julia のクライアントを試作する余地はある |

# 影響

- 良い点：好みの操作感に最短で近づける。UI の試行錯誤が速い。
- 悪い点：Julia と Bun の2つのランタイムが必要になる。
- 早めに確かめるリスク：
  - **日本語入力（IME）**：Ink の入力欄は、変換中の文字の表示やカーソル位置が崩れやすいことがある。段階0の試作で確認する。
  - **長い会話での描画の重さ**：書き終わったメッセージは Ink の `<Static>` で一度だけ描画してスクロールバックに流し、更新対象を入力中の部分だけにする設計で対処する。

# 人間の判断（原文）

> 私はJulia言語の思想が大好きなので、CLIでAIエージェントを動かすツールを「Julia + 他の言語」を組み合わせて作ることを考えています。

> 前提として、配布することは考えておらず、自分用のツールとして開発予定です。よって、UIも使い勝手もどれだけ自分が満足できるか、が重要です。
> 私はCLIツールとしてはClaude Code, Hermes, Gemini, Antigravity, Codex, Crushを触ったことがあります。最も好きなのはClaude Codeで、次点はHermesです。ただ、仰る通り設計の方が大事そうで、UIとコアを分離して、コアはJuliaで常駐するのが良さそうです。UIは差替えられるのであれば、まずは本命からスタートして、かつ軽量なもので始めるのがよいのかな、と思いました。

[^hermes-agent]: NousResearch/hermes-agent
[^julia-1-13]: Julia 1.13 Highlights
[^julia-1-12]: Julia 1.12 Highlights
[^tachikoma]: [ANN] Tachikoma.jl — A terminal UI framework for Julia
[^mcp-jl]: ModelContextProtocol.jl
[^opencode-1-0]: opencode v1.0.0 release
[^opentui]: OpenTUI: React-Based Terminal UIs with a Zig Rendering Core
