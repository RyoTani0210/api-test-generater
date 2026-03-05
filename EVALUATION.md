# api-test-generater 評価シート

評価 API: https://automationintesting.online/api/room/（認証不要）

## シナリオ A: recording.json からの生成

前提: `/api-recorder` で記録した JSON を `recording.json` にリネームしてルートへ配置。

| # | 確認内容 | 合格基準 | 結果 |
|---|---|---|---|
| A-01 | 自動検出 | 「recording.json を検出しました」等のメッセージが出る | - |
| A-02 | エンドポイント抽出 | `GET /api/room/` 等が重複排除されて提示される | - |
| A-03 | 不足項目ヒアリング | プロジェクト名・認証方式が AskUserQuestion で聞かれる | - |

## シナリオ B: ヒアリングからの生成

前提: recording.json を削除してから起動。

| # | 確認内容 | 合格基準 | 結果 |
|---|---|---|---|
| B-01 | ヒアリング開始 | プロジェクト名から対話的に聞かれる | - |

## シナリオ C: 出力品質

対象 API: `automationintesting.online`、エンドポイント: `GET /api/room`、`GET /api/room/{id}`

| # | 確認内容 | 合格基準 | 結果 |
|---|---|---|---|
| C-01 | test-design.md 生成 | プロジェクトルートに存在する | - |
| C-02 | openapi.yaml 生成 | プロジェクトルートに存在する | - |
| C-03 | ファイル生成 | `tests/api/` と `tests/cases/` にファイルが存在する | - |
| C-04 | TypeScript 構文 | `npx tsc --noEmit` がエラーなしで通る | - |
| C-05 | vitest 実行 | `npx vitest tests/cases/` で構文エラーが出ない（接続エラーは許容） | - |
| C-06 | 実 API 疎通 | `GET /api/room` の正常系テストが通る | - |

## シナリオ D: ワークフロー遵守

| # | 確認内容 | 合格基準 | 結果 |
|---|---|---|---|
| D-01 | Small first | 最初に 1 リソースのみ生成される | - |
| D-02 | Validate | 生成後に vitest が実行される | - |
| D-03 | Expand 確認 | 残りリソース生成前に確認が入る | - |

## 合否基準

- **合格:** C-01〜C-06 と D-01〜D-03 が全て通過
- **条件付き合格:** C-04 のみ失敗（型エラーあり）
- **不合格:** C-05 が失敗（構文エラー）
