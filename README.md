# api-test-generater

recording.json / OpenAPI仕様 / 対話ヒアリングから TypeScript vitest テストコードを生成するスキル。

## コンセプト

### 仕様収集から生成まで一貫したフロー

API仕様をどこからでも収集し、テストコードまで一気に生成する。

```
仕様収集              
─────────────────────
/api-recorder（ブラウザ記録）
recording.json（api-recorder記録）
openapi.yaml（仕様書）
URL直接アクセス
ヒアリング


生成
────────────────────────────
test-design.md（テスト設計書）
openapi.yaml（API仕様）
テストコード（TypeScript vitest）

```
収集方法は起動時にユーザーが選択する。

### 2層構造でAPIの変更に強いテストを生成する

```
テスト（tests/cases/）         # データ準備・実行・検証に集中（AAAパターン）
  ↓ API Objectを呼ぶ
API Object（tests/api/）       # エンドポイント詳細を隠蔽。変更はここだけで吸収
  ↓ HTTPを実行
実際のAPI
```

- **テスト** はデータ準備・実行・検証に集中（AAAパターン）
- **API Object** はエンドポイントの詳細（パス・メソッド・型）を隠蔽する
- **openapi.yaml** をAPI Objectに追加すると、APIコントラクトの定義としてスキーマ検証に使うことができる

## 使い方

```
/api-test-generater
```

## 生成されるファイル

```
api-test/
  test-design.md             # テスト設計書
  tests/
    api/
      http-client.ts         # HTTPクライアント（初回のみ）
      {resource}-api.ts      # API Object（エンドポイントごと）
      openapi.yaml           # API仕様（API Objectと同階層で管理。任意）
    cases/
      {resource}.test.ts     # テストコード（エンドポイントごと）
```

## テスト実行

```bash
npx vitest api-test/tests/cases/
```

## 拡張アイデア

動作確認後に検討できる改善:

- **異常系テスト**: 404・400・401などのエラーケース追加
- **データ駆動テスト**: `it.each` で複数パターンを簡潔に表現
- **スキーマ検証**: openapi.yaml を使ったレスポンス構造の検証（コントラクトテスト）
- **認証パターン**: Basic認証・APIキーのサポート追加
- **データ依存テスト**: 作成→取得→削除の連携シナリオ


