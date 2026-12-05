# proxima-v0-docs

Proxima（仮称）の設計ドキュメントを管理するリポジトリ。Proxima は、AI エージェントがソフトウェア開発を行い、その経験から学び、開発方法そのものを改善し続けるシステムの中核となる、自分用の CLI エージェントツールである。実装は別のリポジトリで行う。

- 入口：[docs/index.md](docs/index.md)
- 文書は OKF v0.2 の形式（YAML frontmatter で出所・信頼度・状態を記録する Markdown）で書く。
- 文書はすべて `status: draft`。人間が内容を確認したものから `status: stable` にし、`verified` に `human:<id>` を追記する。
