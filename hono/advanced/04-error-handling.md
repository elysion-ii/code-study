[← Hono 教科書の目次へ戻る](../README.md)

# 発展 04：業務エラーをすっきり投げて捕まえる（`HTTPException` と `app.onError`）

> **このページのゴール**: ルートごとに `return c.json({ error: ... }, 404)` を書く代わりに、`throw new HTTPException(...)` で投げて `app.onError` で1箇所に集約できるようになること。

---

## 1. エラーの投げ分け（項目別の整理）

| 場面 | やること |
|---|---|
| **ルートやサービス内でエラーを返す** | `throw new HTTPException(404, { message: "..." })` を投げる |
| **返却形式を全ルートで統一する** | `app.onError` で `err instanceof HTTPException` を判定して JSON を返す |

```ts
import { Hono } from "hono";
import { HTTPException } from "hono/http-exception";

const app = new Hono();

app.onError((err, c) => {
  if (err instanceof HTTPException) {
    return c.json({ error: err.message }, err.status);
  }
  return c.json({ error: "サーバーエラー" }, 500);
});

app.get("/books/:id", (c) => {
  const id = c.req.param("id");
  if (id === "0") {
    throw new HTTPException(404, { message: "書籍が見つかりません" });
  }
  return c.json({ id: id }, 200);
});

async function main(): Promise<void> {
  const res = await app.request("/books/0");
  console.log("status:", res.status, await res.json());
}

void main();
// 出力: status: 404 { error: "書籍が見つかりません" }
```

---

次へ → [発展 05：データベース（パラメータ化）と Hono RPC（`hc`）](./05-db-rpc.md)
