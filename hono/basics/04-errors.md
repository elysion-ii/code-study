[← Hono 教科書の目次へ戻る](../README.md)

# 基礎 04：最低限の入力チェックとエラー返却（`400` / `404` / `500`）

> **このページのゴール**: 不正な入力には `400`、存在しない ID には `404`、想定外の例外には `app.onError` で `500` を返せるようになること。

---

## 1. エラー時のステータスコード（排他な3択）

| 状態 | 返すステータス | 使いどころ |
|---|---|---|
| **入力値が不正** | `400` | 書名が空、必須項目がないなど |
| **指定されたデータがない** | `404` | URL の `:id` に該当する書籍がない |
| **想定外のサーバー異常** | `500` | DB 接続エラーなど、`app.onError` で受け止めたとき |

```ts
import { Hono } from "hono";
import type { Context } from "hono";

const app = new Hono();

app.onError(function (err: Error, c: Context): Response {
  console.log("サーバーエラー:", err.message);
  return c.json({ error: "サーバー内部エラー" }, 500);
});

app.get("/books/:id", function (c: Context): Response {
  const id: string = c.req.param("id");
  if (id === "bad") {
    return c.json({ error: "ID の形式が不正です" }, 400);
  }
  if (id === "999") {
    return c.json({ error: "見つかりません" }, 404);
  }
  if (id === "boom") {
    throw new Error("DB 接続失敗");
  }
  return c.json({ id: id, title: "こころ" }, 200);
});

async function main(): Promise<void> {
  console.log("400:", (await app.request("/books/bad")).status);
  console.log("404:", (await app.request("/books/999")).status);
  console.log("500:", (await app.request("/books/boom")).status);
}

void main();
// 出力:
// 400: 400
// 404: 404
// サーバーエラー: DB 接続失敗
// 500: 500
```

---

次へ → [基礎 05：ルートを機能別ファイルへ分ける（`app.route`）](./05-route-split.md)
