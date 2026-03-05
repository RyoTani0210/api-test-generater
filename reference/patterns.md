# 実装パターン

## API Object にメソッドを追加する（PATCH / DELETE）

```typescript
async updateRoom(id: number, data: Partial<Room>): Promise<Room> {
  return this.client.patch<Room>(`/api/room/${id}`, data);
}

async deleteRoom(id: number): Promise<void> {
  return this.client.delete(`/api/room/${id}`);
}
```

対応する HttpClient メソッドも追加する:

```typescript
async patch<T>(path: string, body: unknown): Promise<T> {
  const res = await fetch(this.baseUrl + path, {
    method: 'PATCH',
    headers: this.headers,
    body: JSON.stringify(body),
  });
  if (!res.ok) throw new ApiError(res.status, path);
  return res.json() as Promise<T>;
}

async delete(path: string): Promise<void> {
  const res = await fetch(this.baseUrl + path, {
    method: 'DELETE',
    headers: this.headers,
  });
  if (!res.ok) throw new ApiError(res.status, path);
}
```

## テスト間でデータを受け渡す（作成→取得）

```typescript
describe('Room 作成→取得', () => {
  let createdId: number;

  it('部屋を作成する', async () => {
    const room = await api.createRoom({ roomName: 'Test', beds: 2, accessible: false });
    expect(room.roomid).toBeDefined();
    createdId = room.roomid;
  });

  it('作成した部屋を取得できる', async () => {
    const room = await api.getRoom(createdId);
    expect(room.roomName).toBe('Test');
  });
});
```

## 例外を検証する（異常系）

```typescript
it('存在しないIDは404になる', async () => {
  await expect(api.getRoom(99999)).rejects.toMatchObject({ status: 404 });
});
```
