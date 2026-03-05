# tests/api/{resource}-api.ts

APIのエンドポイントを隠蔽するクラス。APIの変更はここだけで吸収する。

```typescript
import { HttpClient } from './http-client';

// openapi.yaml の Response スキーマに対応する型（厳密に定義する）
export interface Room {
  roomid: number;
  roomName: string;
  type: string;
  accessible: boolean;
  roomPrice: number;
}

// openapi.yaml の Request スキーマに対応する型（厳密に定義する）
// 異常系テストで型を迂回したい場合は、テスト側で `as unknown as RoomInput` を使う
export interface RoomInput {
  roomName: string;
  type: string;
  accessible: boolean;
  description?: string;
  roomPrice: number;
}

export class RoomApi {
  constructor(private client: HttpClient) {}

  async getRooms(): Promise<Room[]> {
    return this.client.get<Room[]>('/api/room');
  }

  async getRoom(id: number): Promise<Room> {
    return this.client.get<Room>(`/api/room/${id}`);
  }

  async createRoom(data: RoomInput): Promise<Room> {
    return this.client.post<Room>('/api/room', data);
  }
}
```

## ポイント

- **型定義は厳密に**: openapi.yaml の schema に合わせて正確な型を定義する
- **入力型（XxxInput）も厳密に**: `any` は使わない。テスト側でキャストする（後述）
- メソッドはエンドポイント1つに対して1つ
- パス・メソッドなどHTTPの詳細はこのクラスに閉じる
- テスト側は型（`Room`）だけを知っていればよい

## 異常系テストでの型迂回

入力型に意図的に不正な値を渡すテストは、**テスト側で `as unknown as T` でキャストする**。

```typescript
// ✅ 推奨: テスト側でキャスト（production コードの型定義を汚染しない）
const invalidId = 'A' as unknown as number;
await api.getRoom(invalidId);

const invalidInput = { roomPrice: 'not-a-number' } as unknown as RoomInput;
await api.createRoom(invalidInput);
```

```typescript
// ❌ 非推奨: API Object の型を any にする
export interface RoomInput {
  roomPrice: any;  // 正常系でも型チェックが効かなくなる
}
```

`as unknown as T` の2段階キャストは「意図的に型を迂回している」というシグナルになり、コードレビューで検出しやすい。
