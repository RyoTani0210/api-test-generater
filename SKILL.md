---
name: api-test-generater
description: "Gather API specifications and generate TypeScript vitest test code in a 2-layer structure (api/cases). Use when creating API tests from recording.json, OpenAPI specs, or interview, generating test scaffolding, building runnable vitest test suites, writing TypeScript API tests, or converting API specifications to test code."
user-invokable: true
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Bash
  - AskUserQuestion
---

# API テスト生成

recording.json / OpenAPI仕様 / 対話ヒアリングからAPIテストコードを生成する。

## ワークフロー

### ステップ0: 前提環境チェック

手順: [reference/env-setup.md](reference/env-setup.md)

### ステップ1: 入力確認

以下の優先順位で入力ソースを自動確認する:

1. `recording.json` が存在する → エンドポイントを自動抽出
2. `openapi.yaml` / `openapi.json` が存在する → スキーマから自動抽出
3. どちらもない → AskUserQuestion でヒアリング

### ステップ2: API仕様収集

**recording.json の場合:**
- `entries` からエンドポイントを抽出（同一パス・メソッドは重複排除）
- 不足項目（プロジェクト名・ベースURL・認証方式）のみ AskUserQuestion で補完

**OpenAPI の場合:**
- パスとスキーマを読み込む
- 不足項目のみ AskUserQuestion で確認

**ヒアリングの場合:**
- プロジェクト名 → ベースURL → 認証方式 → エンドポイント の順で質問

### ステップ3: テスト要求ヒアリング

AskUserQuestion でカバレッジレベルを確認:

- `minimal`: 正常系のみ
- `standard`: 正常系＋主要な異常系（デフォルト）

### ステップ4: test-design.md 作成

`api-test/test-design.md` を作成する。

フォーマット: [reference/test-design.md](reference/test-design.md)

### ステップ5: openapi.yaml 作成

`api-test/tests/api/openapi.yaml` を作成する。
既に存在する場合はそのまま使う。

フォーマット: [reference/openapi.md](reference/openapi.md)

### ステップ6: 最初のリソースで最小テスト生成

**最初の1リソースのみ**先に生成する:

```
api-test/
  test-design.md            # テスト設計書
  tests/
    api/
      http-client.ts        # 共通HTTPクライアント（初回のみ）
      {resource}-api.ts     # API Object
      openapi.yaml          # API仕様（API Objectと同階層で管理）
    cases/
      {resource}.test.ts    # テストコード
```

ファイル形式: [reference/api-client.md](reference/api-client.md) / [reference/api-object.md](reference/api-object.md) / [reference/cases.md](reference/cases.md)

### ステップ7: 検証

```bash
npx vitest api-test/tests/cases/{resource}.test.ts --reporter=verbose
```

**結果に応じた対応:**

| 状況 | 対応 |
|---|---|
| 構文エラー | 修正して再実行 |
| 全テストパス | 次のステップへ |
| 接続エラー（ECONNREFUSED等） | 許容して次へ（環境依存） |
| **401 Unauthorized** | ユーザーに認証情報を確認（下記） |
| **タイムアウト** | ユーザーにAPIの挙動を確認（下記） |
| その他の失敗 | エラー内容をユーザーに報告して協力を求める |

**401 が発生した場合:**
```
POST /api/room で 401 が返りました。このエンドポイントには認証が必要なようです。
以下のいずれかを教えてください:
1. 認証トークン（Bearer token など）
2. ログイン用のエンドポイントとアカウント情報
3. テストをスキップして続行する
```

**タイムアウトが発生した場合:**
```
GET /api/room/99999 が 15秒以内に応答しませんでした。
このAPIは存在しないIDに対して応答しない場合があります。
以下のいずれかを教えてください:
1. 別の存在しないIDを試す（例: -1, 0）
2. このテストケースをスキップする
3. タイムアウト値を延ばして再試行する
```

### ステップ8: 残りリソースを展開

「最初のテストが生成されました。残り N リソースのテストを生成しますか？」と確認してから展開する。

### ステップ9: 完了案内

生成したファイル一覧を表示して案内する:

```bash
npx vitest api-test/tests/cases/
```

## 完了基準

- [ ] `api-test/test-design.md` が存在する
- [ ] `api-test/tests/api/openapi.yaml` が存在する
- [ ] 全エンドポイントのテストファイルが `api-test/tests/cases/` に存在する
- [ ] `npx vitest api-test/tests/cases/` で実行可能（構文エラーなし）

## 制約

- vitest の `describe` / `it` / `expect` を使用
- TypeScript strict mode 準拠、`any` 禁止（入力型も厳密に定義する）
- 異常系テストで型を迂回する場合は `as unknown as T` を使う（`any` は使わない）
- 日本語で対話・コメント
- 認証トークン等のシークレットは環境変数から読む（`process.env.TOKEN`）
