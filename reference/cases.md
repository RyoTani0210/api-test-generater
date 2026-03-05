# tests/cases/{resource}.test.ts

AAAパターン（Arrange / Act / Assert）でテストを記述する。
API Objectを使い、HTTPの詳細は知らない。

```typescript
import { describe, it, expect } from 'vitest';
import { HttpClient } from '../api/http-client';
import { RoomApi, RoomInput } from '../api/room-api';

// 認証不要（GET）
const publicApi = new RoomApi(
  new HttpClient('https://automationintesting.online', { type: 'none' })
);

// 認証あり（POST・DELETE）: TOKEN 環境変数から取得
const token = process.env.TOKEN;
const authApi = new RoomApi(
  new HttpClient('https://automationintesting.online', {
    type: token ? 'bearer' : 'none',
    token,
  })
);

describe('Room API', () => {
  describe('GET /api/room', () => {
    it('正常系: 部屋一覧取得', async () => {
      // Act
      const rooms = await publicApi.getRooms();

      // Assert
      expect(Array.isArray(rooms)).toBe(true);
      expect(rooms.length).toBeGreaterThan(0);
    });
  });

  describe('GET /api/room/:id', () => {
    it('正常系: 部屋詳細取得', async () => {
      // Arrange
      const id = 1;

      // Act
      const room = await publicApi.getRoom(id);

      // Assert
      expect(room.roomid).toBe(id);
      expect(room.roomName).toBeTruthy();
    });

    it('異常系: 数値以外のID（文字列）', async () => {
      // Arrange: 型を意図的に迂回して文字列を渡す
      // `as unknown as T` は「意図的な型の迂回」を明示する慣用句
      const invalidId = 'A' as unknown as number;

      // Act & Assert
      await expect(publicApi.getRoom(invalidId)).rejects.toMatchObject({ status: 404 });
    });
  });

  describe('POST /api/room', () => {
    it('正常系: 部屋作成', async () => {
      // TOKEN 未設定時はスキップ（認証が必要なエンドポイント）
      if (!token) {
        console.warn('TOKEN 環境変数が未設定のためスキップ');
        return;
      }

      // Arrange
      const input: RoomInput = {
        roomName: 'Test Room',
        type: 'Single',
        accessible: false,
        roomPrice: 100,
      };

      // Act
      const room = await authApi.createRoom(input);

      // Assert
      expect(room.roomid).toBeDefined();
      expect(room.roomName).toBe(input.roomName);
    });

    it('異常系: 必須フィールドの型違い', async () => {
      if (!token) {
        console.warn('TOKEN 環境変数が未設定のためスキップ');
        return;
      }

      // Arrange: roomPrice に文字列を渡す（型を意図的に迂回）
      const invalidInput = { roomName: 'Test', type: 'Single', accessible: false, roomPrice: 'invalid' } as unknown as RoomInput;

      // Act & Assert
      await expect(authApi.createRoom(invalidInput)).rejects.toMatchObject({ status: 400 });
    });
  });
});
```

## ポイント

- **正常系**: 型付きの変数をそのまま渡す
- **異常系（型違い）**: `as unknown as T` で意図的にキャストする
  - 1段階の `as T` より冗長だが「意図的な型の迂回」であることが明示される
  - コードレビューで検出しやすく、誤用との区別がつく
- **認証が必要なエンドポイント**: `TOKEN` 環境変数で制御し、未設定時は `console.warn` して早期リターン
