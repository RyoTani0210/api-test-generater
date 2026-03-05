# openapi.yaml

プロジェクトルートに出力するAPI仕様ファイル。スキーマの単一の定義場所となる。

```yaml
openapi: 3.0.0
info:
  title: Hotel Booking API
  version: 1.0.0
servers:
  - url: https://automationintesting.online

paths:
  /api/room:
    get:
      summary: 部屋一覧取得
      responses:
        '200':
          description: 成功
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Room'

  /api/room/{id}:
    get:
      summary: 部屋詳細取得
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: 成功
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Room'
        '404':
          description: 部屋が存在しない

components:
  schemas:
    Room:
      type: object
      required:
        - roomid
        - roomName
        - beds
      properties:
        roomid:
          type: integer
        roomName:
          type: string
        beds:
          type: integer
        accessible:
          type: boolean
        description:
          type: string    # optional（requiredに含めない）
```
