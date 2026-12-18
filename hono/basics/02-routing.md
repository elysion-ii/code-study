[← Hono 教科書の目次へ戻る](../README.md)

# 基礎 02：URL と HTTP メソッドで処理を分ける

> **このページのゴール**: やりたい操作に合わせて HTTP メソッド（`GET`/`POST`/`PUT`/`DELETE`）を選び、URL からパスパラメータとクエリ文字列を取り出せるようになること。

---

## 1. HTTP メソッドの選び方（排他な4択）

| やりたいこと | メソッド | 例 |
|---|---|---|
| **データを取得する** | `app.get(...)` | `GET /books/1` |
| **新しいデータを登録する** | `app.post(...)` | `POST /books` |
| **既存データを更新する** | `app.put(...)` | `PUT /books/1` |
| **データを削除する** | `app.delete(...)` | `DELETE /books/1` |

## 2. URL から値を取り出す（排他な2択）

| 取り出したい場所 | 書き方 | 例 |
|---|---|---|
| **パスの一部（`/books/:id` の `:id`）** | `c.req.param("id")` | 特定の1件を指定するとき |
| **`?` の後ろ（`/books?keyword=こころ`）** | `c.req.query("keyword")` | 絞り込み条件やページ番号（省略可能） |

```ts
import { Hono } from "hono";
import type { Context } from "hono";

const app = new Hono();

app.get("/books/:id", function (c: Context): Response {
  const id: string = c.req.param("id");
  const formatQuery: string | undefined = c.req.query("format");
  let format: string = "json";
  if (formatQuery !== undefined) {
    format = formatQuery;
  }
  return c.json({ id: id, format: format }, 200);
});

async function main(): Promise<void> {
  const r1: Response = await app.request("/books/42");
  console.log("r1:", r1.status, await r1.json());

  const r2: Response = await app.request("/books/42?format=short");
  console.log("r2:", r2.status, await r2.json());
}

void main();
// 出力:
// r1: 200 { id: "42", format: "json" }
// r2: 200 { id: "42", format: "short" }
```

---

次へ → [基礎 03：JSON を受け取って返す（登録・一覧・1件取得）](./03-json-crud.md)
