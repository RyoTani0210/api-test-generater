# test-design.md フォーマット

プロジェクトルートに出力する人間可読なテスト設計書。

```markdown
# Test Design: {projectName}

## 基本情報

| 項目 | 値 |
|---|---|
| プロジェクト | {projectName} |
| ベースURL | {baseUrl} |
| 認証方式 | bearer / none |
| カバレッジ | minimal / standard |
| 作成日 | YYYY-MM-DD |

## エンドポイント一覧

| # | メソッド | パス | 説明 |
|---|---|---|---|
| 1 | GET | /api/room | 部屋一覧取得 |
| 2 | GET | /api/room/{id} | 部屋詳細取得 |

## テストケース設計

### room リソース

#### GET /api/room
| テスト名 | 種別 | 期待ステータス |
|---|---|---|
| 正常系: 一覧取得成功 | happy | 200 |

#### GET /api/room/{id}
| テスト名 | 種別 | 期待ステータス |
|---|---|---|
| 正常系: 詳細取得成功 | happy | 200 |

## テスト環境

| 項目 | 値 |
|---|---|
| フレームワーク | vitest |
| 実行コマンド | `npx vitest tests/cases/` |
```
