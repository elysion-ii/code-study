[← Hono 教科書の目次へ戻る](../README.md)

# 基礎 03：JSON を受け取って返す（登録・一覧・1件取得）

> **このページのゴール**: `c.req.json()` でリクエストの JSON を受け取り、登録（`201`）・一覧（`200`）・1件取得（`200`）の CRUD 基本形を動かせるようになること。

---

## 1. JSON やり取りの基本部品（項目別の整理）

| やりたいこと | 書くコード | 返すステータス |
|---|---|---|
| **送られてきた JSON を読む** | `await c.req.json()` | — |
| **登録成功を返す** | `c.json(created, 201)` | `201 Created` |
| **一覧や1件取得を返す** | `c.json(items, 200)` | `200 OK` |

```ts
import { Hono } from "hono";
import type { Context } from "hono";

interface Book {
  id: number;
  title: string;
}

const books: Book[] = [];
let nextId: number = 1;
const app = new Hono();

app.post("/books", async function (c: Context): Promise<Response> {
  const body = (await c.req.json()) as { title: string };
  const created: Book = { id: nextId, title: body.title };
  nextId = nextId + 1;
  books.push(created);
  return c.json(created, 201);
});

app.get("/books", function (c: Context): Response {
  return c.json(books, 200);
});

async function main(): Promise<void> {
  const postRes: Response = await app.request("/books", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title: "こころ" }),
  });
  console.log("POST:", postRes.status, await postRes.json());

  const listRes: Response = await app.request("/books");
  console.log("GET一覧:", listRes.status, await listRes.json());
}

void main();
// 出力:
// POST: 201 { id: 1, title: "こころ" }
// GET一覧: 200 [ { id: 1, title: "こころ" } ]
```

---

次へ → [基礎 04：最低限の入力チェックとエラー返却（`400` / `404` / `500`）](./04-errors.md)
