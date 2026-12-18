[← Hono 教科書の目次へ戻る](../README.md)

# 発展 03：環境変数・認証済みユーザーを型安全に渡す（`Bindings` と `Variables`）

> **このページのゴール**: `new Hono<{ Bindings; Variables }>()` を使って、`c.env`（環境変数・DB）と `c.set` / `c.get`（リクエスト内の共有値）に型を付けられるようになること。

---

## 1. `Bindings` と `Variables` の使い分け（排他な2択）

| 渡したいもの | 書く場所 | 取り出し方 |
|---|---|---|
| **環境変数や外部 DB 接続** | `Bindings` | `c.env.DB` / `c.env.API_KEY` |
| **ミドルウェアが認証してルートへ渡す値** | `Variables` | ミドルウェアで `c.set("userId", ...)` → ルートで `c.get("userId")` |

```ts
import { Hono } from "hono";

type Env = {
  Variables: {
    userId: string;
  };
};

const app = new Hono<Env>();

app.use("*", async (c, next) => {
  c.set("userId", "user-123");
  await next();
});

app.get("/me", (c) => {
  const userId = c.get("userId");
  return c.json({ userId: userId }, 200);
});

async function main(): Promise<void> {
  const res = await app.request("/me");
  console.log("status:", res.status, await res.json());
}

void main();
// 出力: status: 200 { userId: "user-123" }
```

---

次へ → [発展 04：業務エラーを投げて1箇所で捕まえる（`HTTPException` と `app.onError`）](./04-error-handling.md)
