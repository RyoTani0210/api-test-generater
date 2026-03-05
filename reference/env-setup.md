# 前提環境セットアップ

## チェックリスト

### 1. package.json

```bash
test -f package.json || npm init -y
```

### 2. vitest / TypeScript

```bash
node -e "require('vitest')" 2>/dev/null || npm install -D vitest typescript
```

### 3. package.json に `"type": "module"` を追加

`package.json` を読み込んで `"type"` フィールドを確認し、なければ追加する。

```json
{
  "type": "module"
}
```

### 4. vitest.config.ts

存在しない場合は生成する。外部 API 呼び出しのデフォルトタイムアウト（5000ms）は短すぎるため 15000ms に設定する。

```ts
import { defineConfig } from 'vitest/config';
export default defineConfig({
  test: { testTimeout: 15000 },
});
```
