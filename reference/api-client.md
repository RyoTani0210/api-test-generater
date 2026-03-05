# tests/api/http-client.ts

ベースURL・認証ヘッダーの管理とHTTPリクエストの実行のみを担う。
レスポンスの構造解釈は行わない。

```typescript
export interface AuthConfig {
  type: 'bearer' | 'none';
  token?: string;
}

export class ApiError extends Error {
  constructor(public status: number, path: string) {
    super(`${status} ${path}`);
  }
}

export class HttpClient {
  private headers: Record<string, string>;

  constructor(private baseUrl: string, auth: AuthConfig) {
    this.headers = { 'Content-Type': 'application/json' };
    if (auth.type === 'bearer' && auth.token) {
      this.headers['Authorization'] = `Bearer ${auth.token}`;
    }
  }

  async get<T>(path: string): Promise<T> {
    const res = await fetch(this.baseUrl + path, { headers: this.headers });
    if (!res.ok) throw new ApiError(res.status, path);
    return res.json() as Promise<T>;
  }

  async post<T>(path: string, body: unknown): Promise<T> {
    const res = await fetch(this.baseUrl + path, {
      method: 'POST',
      headers: this.headers,
      body: JSON.stringify(body),
    });
    if (!res.ok) throw new ApiError(res.status, path);
    return res.json() as Promise<T>;
  }
}
```
