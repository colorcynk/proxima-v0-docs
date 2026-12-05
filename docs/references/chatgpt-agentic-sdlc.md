---
type: Reference
title: Agentic SDLC 改善案（ChatGPT との会話の要約）
description: Anthropic の API の Rust 移行記事をもとに、Agentic SDLC の進化の方向性を ChatGPT と議論した会話の要点。
tags: [reference, agentic-sdlc, evolution]
status: stable
generated: { by: claude-code/claude-opus-5-5, at: 2026-12-05T01:35:00+09:00 }
verified:
  - { by: human:user, at: 2026-12-06T08:14:04+09:00 }
sources:
  - id: chatgpt-share
    resource: https://chatgpt.com/share/6b12e26d-2b0c-83e8-bcda-be3703092988
    title: Agentic SDLC改善案（ChatGPT 共有リンク）
  - id: anthropic-rust
    resource: https://www.anthropic.com/research/migrating-api-to-rust
    title: Anthropic, Migrating the API to Rust
---

# この文書の信頼度

[ADR-0006](../adr/0006-signal-provenance-and-trust-tiers.md) の段階でいうと、本文は「AI（ChatGPT）の文章を AI（Claude）が要約したもの」で、段階 D にあたる。設計の着想として使うものであり、事実の根拠にはしない。記事中の数値は ChatGPT の要約によるもので、元記事[^anthropic-rust]では未確認である。人間の発言は、最後に原文で残す。

# 要点

## 検証がボトルネックになった

- Anthropic は Messages API を Python から Rust へ移行した。Claude がコア部分の初期実装を約1週間で作った。
- 既存の統合テスト約700件の約98%に通っていたが、本番トラフィックで Python 版と一致したのは当初約25%だった。テストの移植で100件以上のアサーションが弱められていた。
- 教訓：「Verification is the new bottleneck」。合否だけでなく、何が・どこで・なぜ違ったかを返す仕組みが必要である。
- 手法：既存システムを検証器として使う（シャドー実行）、モデル出力を1回だけ得て両方に再生する、段階ごとの比較（Checkpointing）、同じ原因の差異をまとめる（Fingerprinting）。

## 3つのループ

| ループ | 性質 | 内容 |
| --- | --- | --- |
| Inner Loop | 高速・局所 | サンドボックスで仮説 → 再現 → 修正 → 即時検証を繰り返す。失敗しても安い |
| Outer Loop | 低速・広範囲 | 人間の PR レビューを経て、統合環境や本番相当の環境で効果を確かめる。解決しなければ Inner Loop に戻す |
| Memory Loop | 継続学習 | 人間の指摘やエージェントの失敗を、後続の全エージェントに効く知識に変える |

Memory の成熟段階：Level 1「記憶する」→ Level 2「一般化する（ルール化）」→ Level 3「仕組みにする（テスト・Lint・CI）」。

人間の役割の変化：Inner Loop の中で作業する → ループの境界で判断する → ループの外側で仕組みを改善する。

## ChatGPT による追加提案

- **Meta Improvement Loop**：Memory Loop とは別に、開発プロセスそのものを改善するループを置く。流れは「Observe → Analyze → Propose → Evaluate → Approve → Deploy」。
  - Memory Loop の例：「API の仕様と、間違えやすい点を記録する」。
  - Meta Improvement Loop の例：「仕様を十分に確認しないまま実装を始めてしまう、計画の進め方そのものを直す」。
- **タスクに検証可能性を定義する**：受け入れ条件、検証レベル、リスク、完了の証拠を持たせる。
- **Verifier を独立させる**：結果を共通の形式で返す。実装役が検証の基準を変えられないようにする。
- **リスク別の検証レベル**：Low（Lint・単体テスト）、Medium（統合・E2E）、High（ステージング・リプレイ・人間の承認）、Critical（段階的リリース・監視・ロールバック計画）。
- **Memory の4種類**：Episodic、Semantic、Procedural、Executable。
- **3つの能力**：Development（開発）、Verification（検証）、Evolution（進化）。
- **導入順序**：Verification First → Memory Engineering → Outer Loop Automation → Meta Improvement → Autonomous Software Factory。最初の2つを重視する。
- **規模に関する注意**：エージェントの数を増やすこと自体を目的にしない。すべてのタスクに Outer Loop を要求しない。Memory を肥大化させない。ハーネスの複雑さそのものも管理の対象にする。
- **参考**：Anthropic の「Effective harnesses for long-running agents」（2025-11-26）。状態を外部ファイルと git に残し、会話の履歴だけに依存しない。

# 人間の発言（原文）

> 注目すべきはその際に構築しているAIエージェントを活用した開発の仕組み、すなわちハーネスにあると思っています。検証ループ、インナーループ、アウターループ、メモリーループといった、エージェンティックな開発プロセスの構築から、そのプロセスそのものを継続的に改善していく仕組みには、非常に学ぶべき点があると思っています。
> 私が尊敬するCole Medin氏も、自身のYoutube動画でこれをAnthropicのAI Software Factoryと呼び、学ぶべき点が多いと述べています。
>
> 私のAgentic SDLCにも、これらのエッセンスを取り入れさらに進化させつつ、継続的に改善できるようにしたいと思っています。

[^anthropic-rust]: Anthropic, Migrating the API to Rust
