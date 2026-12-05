# 更新履歴

## 2026-12-06
* **Verify**: [ビジョン](vision.md)、[アーキテクチャ概要](architecture.md)、[ADR-0001〜0008](adr/)、[参考資料2本](references/) を人間が確認し、`status: stable` に変更。
* **Update**: [ADR-0005](adr/0005-workflow-as-code.md) を採用に変更。例外を許容せず規則の方を見直す方針を追記。
* **Add**: [ADR-0008](adr/0008-gate-and-deny-policy-as-harness.md)（承認ゲートと環境での拒否の方針）を追加し、設計原則8とした。
* **Update**: [アーキテクチャ](architecture.md) の原則6に出典を追記して採用に変更。[ADR-0001](adr/0001-ui-core-separation.md) に子プロセス方式を選ぶ理由とセッション ID の件を追記。[ADR-0003](adr/0003-event-log-from-day-one.md) に rewind と完全消去の扱いを追記。
* **Add**: [ADR-0009](adr/0009-role-and-permission-separation.md)（役割と権限の分離）と [ADR-0010](adr/0010-context-assembled-per-task.md)（コンテキストの組み立て）を追加し、設計原則9・10とした。
* **Verify**: ADR-0009 と ADR-0010 を人間が確認し、`status: stable` に変更。
* **Update**: ADR-0003 と設計原則1・4・5を採用に変更。[ADR-0004](adr/0004-versioned-harness-and-improvement-scope.md) に「データで持つ」の意味を明記し、ハーネスの定義からマクロを外した。

## 2026-12-05
* **Add**: 初版を作成。[ビジョン](vision.md)、[アーキテクチャ概要](architecture.md)、[ADR-0001〜0007](adr/)、[ロードマップ](roadmap.md)、[未決事項](open-questions.md)、[参考資料](references/)。
