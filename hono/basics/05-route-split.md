[← Hono 教科書の目次へ戻る](../README.md)

# 基礎 05：ルートを機能別ファイルへ分ける（`app.route`）

> **このページのゴール**: ルートが増えてきたときに、機能ごとの小さな Hono アプリへ分けて `app.route` で束ねられるようになること。

---

## 1. 分割の仕組み（項目別の整理）

| 部品 | 役割 |
|---|---|
| **サブアプリ（例：`booksRoutes`）** | `"/books"` などの先頭パスを書かず、`get("/")` や `get("/:id")` だけを書く |
| **親アプリ（`app.route("/books", booksRoutes)`）** | サブアプリを特定のパス配下にぶら下げる |

```ts
import { Hono } from "hono";
import type { Context } from "hono";

// 本来は books.ts に分けるサブアプリ
const booksRoutes = new Hono();
booksRoutes.get("/", function (c: Context): Response {
  return c.json([{ id: "1", title: "こころ" }], 200);
});
booksRoutes.get("/:id", function (c: Context): Response {
  return c.json({ id: c.req.param("id"), title: "こころ" }, 200);
});

// 親アプリ（index.ts）で束ねる
const app = new Hono();
app.route("/books", booksRoutes);

async function main(): Promise<void> {
  const r1: Response = await app.request("/books");
  const r2: Response = await app.request("/books/1");
  console.log("一覧:", r1.status, await r1.json());
  console.log("詳細:", r2.status, await r2.json());
}

void main();
// 出力:
// 一覧: 200 [ { id: "1", title: "こころ" } ]
// 詳細: 200 { id: "1", title: "こころ" }
```

---

次へ → [発展 01：リクエスト検証を1行で型安全にする（Zod）](../advanced/01-validation.md)
