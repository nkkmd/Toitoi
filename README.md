# Toitoi 🌱

[![Open Source Love](https://badges.frapsoft.com/os/v1/open-source.svg?v=103)](https://github.com/ellerbrock/open-source-badges/)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](./LICENSE_POLICY.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE_POLICY.md)
[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC_BY--SA_4.0-lightgrey.svg)](./LICENSE_POLICY.md)

**Digital Agroecology Commons powered by protocol-independent Canonical Events**

**Latest public release: v0.9.0**
**v1.0.0 implementation: PR #39 merged into main; not yet released**
**Language status:** English and Japanese sections are maintained as equivalent.
**Last synchronized:** 2026-12-07

*[日本語は下に続きます]*

Toitoi is a decentralized protocol platform and digital commons for sharing and evolving agroecological knowledge through **inquiries** rather than universal answers.

It follows the philosophy of [Letting Go of Technology in Agriculture](./docs/essays/Letting-Go-of-Technology-in-Agriculture.md). Local observations remain grounded in their own context, while transport-independent Canonical Events allow inquiries to be reviewed, compared, derived, searched, replayed, and delivered across distributed systems.

**Development freeze (2026-12-07):** At the maintainer's decision, active development and release preparation are suspended to concentrate resources on [lngnb](https://github.com/nkkmd/lngnb). Toitoi's inquiry-centered design, source code, and validation records are preserved for possible resumption. The latest public release remains v0.9.0; v1.0.0 is not released. No new features, pilot execution, release tagging, or publication are authorized without an explicit maintainer decision. This freeze does not establish protocol compatibility with lngnb or approve any outstanding release gate. See the [release record](./docs/roadmap/V1.0.0_RELEASE_RECORD.md) for preservation and resumption conditions.

## v1.0.0 candidate

The v1.0.0 candidate connects one deterministic reference scenario from offline observation through asynchronous AI candidates, human annotation review, Inquiry Draft, independent publication approval, Canonical Event publication, transport delivery state, search, vocabulary mapping, semantic derivation, replay, backup, restore, and migration verification.

PR #39 is merged into main and post-merge CI validation is complete. The latest public release remains v0.9.0 until the remaining real-environment validation, release-owner decisions, tagging, and GitHub Release publication are complete.

## Architecture

```text
Mobile-first SPA / PWA
  -> local observation and synchronization state
  -> Standard API and actor authority
  -> asynchronous AI annotation workflow
  -> human review and independent publication approval
  -> append-only Canonical storage
  -> Nostr / Lingonberry / ATProto transport projections
  -> replay and rebuildable search projections
  -> Conformance and recovery validation
```

Canonical storage is authoritative. Search indexes, facets, metrics, health views, and related-inquiry candidates are rebuildable derived state. Transport delivery, AI output, similarity, and vocabulary mapping never merge Canonical identity automatically.

## Quick start

```bash
git clone https://github.com/nkkmd/Toitoi.git
cd Toitoi
corepack pnpm install --frozen-lockfile
corepack pnpm test
```

External developers should continue with the bilingual [Developer Quick Starts](./docs/quickstart/README.md):

- [Transport Quick Start: Nostr, Lingonberry, and ATProto](./docs/quickstart/TRANSPORT_QUICKSTART.md)
- [Indexer and Standard API Quick Start](./docs/quickstart/INDEXER_API_QUICKSTART.md)
- [Edge AI Quick Start](./docs/quickstart/EDGE_AI_QUICKSTART.md)

Start the reference API:

```bash
TOITOI_STORAGE_DIR=/path/to/storage \
TOITOI_AI_STORAGE_DIR=/path/to/ai-storage \
TOITOI_SEARCH_INDEX_FILE=/path/to/search.sqlite \
TOITOI_PROTOCOL=nostr \
corepack pnpm --filter @toitoi/api start
```

Run the native v1 Conformance input:

```bash
corepack pnpm --filter @toitoi/conformance exec \
  toitoi-conformance \
  --input fixtures/reference/v1.0.0/conformance-input.json \
  --pretty
```

## Main documentation

- [Developer Quick Starts](./docs/quickstart/README.md)
- [Documentation Language Policy](./docs/governance/DOCUMENTATION_LANGUAGE_POLICY.md)
- [v1.0.0 Quick Start Class A Decision](./docs/governance/V1.0.0_QUICKSTART_CLASS_A_DECISION.md)
- [Architecture Overview](./docs/architecture/ARCHITECTURE_OVERVIEW.md)
- [Canonical Event](./docs/protocols/CANONICAL_EVENT.md)
- [v1 Contract Index](./docs/reference/V1_CONTRACT_INDEX.md)
- [v1.0.0 Reference Scenario](./docs/reference/V1.0.0_REFERENCE_SCENARIO.md)
- [v1.0.0 Setup and Demo](./docs/reference/V1.0.0_SETUP_AND_DEMO.md)
- [v1.0.0 Minimum Operations Runbook](./docs/operations/V1.0.0_OPERATIONS_RUNBOOK.md)
- [Security and Sensitive Information](./SECURITY.md)
- [Contributing](./CONTRIBUTING.md)
- [Release Notes](./docs/roadmap/RELEASE_NOTES.md)
- [v1.0.0 Documentation Language Migration](./docs/roadmap/V1.0.0_DOCUMENTATION_LANGUAGE_MIGRATION.md)
- [v1.0.0 Release Runbook](./docs/roadmap/V1.0.0_RELEASE_RUNBOOK.md)
- [v1.0.0 Release Record](./docs/roadmap/V1.0.0_RELEASE_RECORD.md)

## Scope and limitations

The v1.0.0 candidate is a minimum reference implementation, not a production-certified hosted product.

- reference authentication uses explicit headers and is not OAuth/OIDC certified;
- the durable queue is single-node JSONL;
- live model and external transport availability remain outside default deterministic CI;
- deterministic fixtures do not prove live local-model reproducibility;
- the real-participant pilot is not yet conducted;
- FTS5 is a lexical and structured baseline rather than production vector search or RAG;
- generated, derived, related, or mapped inquiries are not guaranteed to be agriculturally correct.

## Contributing and licensing

See [CONTRIBUTING.md](./CONTRIBUTING.md), [SECURITY.md](./SECURITY.md), and [LICENSE_POLICY.md](./LICENSE_POLICY.md).

- Relay and indexer infrastructure: GNU AGPLv3
- Frontend and edge client: MIT License
- Protocol schemas and documentation: CC BY-SA 4.0

---


# Toitoi 🌱

**通信プロトコルに依存しないCanonical Eventを基盤とする、デジタル・アグロエコロジー・コモンズ**

**最新の公開リリース: v0.9.0**
**v1.0.0実装: PR #39をmainへ統合済み（正式公開前）**
**言語状態:** 英語版と日本語版は同等の内容として管理します。
**最終同期日:** 2026-12-07

Toitoiは、地域固有の観察から生まれる**問い**を共有し、検討・比較・派生・検索できる分散型の基盤です。アグロエコロジーの知識を、普遍的な「答え」ではなく、それぞれの地域の文脈を保った問いとして育てるコモンズを目指しています。

『[テクノロジーを手放す農業論](./docs/essays/Tech-wo-Tebanasu-Nogyoron.md)』の思想に基づき、通信方式に依存しないCanonical Eventを通じて、問いの再処理や分散システム間での配送にも対応します。

**開発凍結（2026-12-07）:** 管理者の方針により、開発リソースを[lngnb](https://github.com/nkkmd/lngnb)に集中するため、新規開発と公開準備を凍結します。問いを中心とするToitoiの設計、ソースコード、検証記録は、将来の再開に備えて保全します。最新公開版はv0.9.0のままで、v1.0.0は未公開です。管理者の明示的な判断なしに、新機能の開発、実参加者による試行、リリースタグの作成、公開を行いません。凍結はlngnbとのプロトコル互換性や、未完了の公開条件の承認を意味しません。 保全・再開条件は[リリース記録](./docs/roadmap/V1.0.0_RELEASE_RECORD.md)を参照してください。

## v1.0.0候補

v1.0.0の最小参照実装はmainに統合済みで、統合後のCI検証も完了しています。参照シナリオでは、オフラインでの観察記録から、非同期AIによる候補生成、人間によるAI注釈の確認、Inquiry Draft（公開前の問いの下書き）の作成、独立した公開承認、Canonical Eventの公開までをつないで検証しています。

さらに、配信状態の記録、検索、語彙の対応付け、問いの派生、保存データの再処理、バックアップ・復元・移行の検証を含みます。残る実環境の検証とリリース責任者の判断、タグ作成、GitHub Release公開が完了するまでは、最新の公開版はv0.9.0です。

## アーキテクチャ

```text
スマートフォン向け SPA / PWA
  -> 観察記録の端末内保存と同期状態
  -> Standard APIと操作主体の権限確認
  -> 非同期AIによる注釈の生成
  -> 人間による確認と独立した公開承認
  -> Canonical Eventの追記型保存
  -> Nostr / Lingonberry / ATProto 向けの変換
  -> 保存データの再処理と検索索引の再構築
  -> 適合性と復旧の検証
```

Canonical storage（Canonical Eventの保存領域）を正本とします。検索索引、絞り込み項目、運用指標、稼働状態の表示、関連する問いの候補は、元データから再構築できます。配信結果、AI出力、類似性、語彙の対応付けだけで、Canonical Eventの同一性を自動統合することはありません。

## クイックスタート

```bash
git clone https://github.com/nkkmd/Toitoi.git
cd Toitoi
corepack pnpm install --frozen-lockfile
corepack pnpm test
```

外部開発者は、英日併記の[開発者向けクイックスタート](./docs/quickstart/README.md)へ進んでください。

- [配信経路のクイックスタート: Nostr、Lingonberry、ATProto](./docs/quickstart/TRANSPORT_QUICKSTART.md)
- [索引作成・Standard APIのクイックスタート](./docs/quickstart/INDEXER_API_QUICKSTART.md)
- [Edge AIのクイックスタート](./docs/quickstart/EDGE_AI_QUICKSTART.md)

参照実装のAPIを起動します。

```bash
TOITOI_STORAGE_DIR=/path/to/storage \
TOITOI_AI_STORAGE_DIR=/path/to/ai-storage \
TOITOI_SEARCH_INDEX_FILE=/path/to/search.sqlite \
TOITOI_PROTOCOL=nostr \
corepack pnpm --filter @toitoi/api start
```

v1本来の形式を使い、Conformance Suite（適合性検証ツール）を実行します。

```bash
corepack pnpm --filter @toitoi/conformance exec \
  toitoi-conformance \
  --input fixtures/reference/v1.0.0/conformance-input.json \
  --pretty
```

## 主要文書

- [開発者向けクイックスタート](./docs/quickstart/README.md)
- [文書言語ポリシー](./docs/governance/DOCUMENTATION_LANGUAGE_POLICY.md)
- [v1.0.0 Quick Start Class A登録決定](./docs/governance/V1.0.0_QUICKSTART_CLASS_A_DECISION.md)
- [アーキテクチャ概要](./docs/architecture/ARCHITECTURE_OVERVIEW.md)
- [Canonical Event](./docs/protocols/CANONICAL_EVENT.md)
- [v1の仕様一覧](./docs/reference/V1_CONTRACT_INDEX.md)
- [v1.0.0 参照シナリオ](./docs/reference/V1.0.0_REFERENCE_SCENARIO.md)
- [v1.0.0 セットアップとデモ](./docs/reference/V1.0.0_SETUP_AND_DEMO.md)
- [v1.0.0 最小運用手順書](./docs/operations/V1.0.0_OPERATIONS_RUNBOOK.md)
- [セキュリティと機微情報](./SECURITY.md)
- [貢献ガイド](./CONTRIBUTING.md)
- [リリースノート](./docs/roadmap/RELEASE_NOTES.md)
- [v1.0.0文書言語移行台帳](./docs/roadmap/V1.0.0_DOCUMENTATION_LANGUAGE_MIGRATION.md)
- [v1.0.0 リリース手順書](./docs/roadmap/V1.0.0_RELEASE_RUNBOOK.md)
- [v1.0.0 リリース記録](./docs/roadmap/V1.0.0_RELEASE_RECORD.md)

## 対象範囲と制約

v1.0.0候補は最小限の参照実装です。本番運用の認定を受けたホスト型製品ではありません。

- 参照実装の認証には明示的なヘッダーを使います。OAuth/OIDC認定ではありません。
- 永続キューは、単一ノード上のJSONL形式で管理します。
- 実際のAIモデルや外部配信先の可用性は、標準CIの検証対象外です。
- 固定テストデータでの成功は、実際のローカルモデルによる再現性を証明しません。
- 実参加者による試行は、まだ実施されていません。
- FTS5は語句検索と条件検索の基本実装です。本番向けのベクトル検索やRAGではありません。
- 生成・派生・関連付け・対応付けされた問いの、農業上の正しさは保証しません。

## 貢献とライセンス

[CONTRIBUTING.md](./CONTRIBUTING.md)、[SECURITY.md](./SECURITY.md)、[LICENSE_POLICY.md](./LICENSE_POLICY.md)を参照してください。

- リレー・索引作成の基盤: GNU AGPLv3
- フロントエンド・エッジクライアント: MIT License
- プロトコルスキーマ・文書: CC BY-SA 4.0
