[← Hono 教科書の目次へ戻る](../README.md)

# 発展 05：パラメータ化クエリとフロントとの型共有（Hono RPC `hc`）

> **このページのゴール**: SQL への値の安全な埋め込み方と、メソッドチェーンでルートをつないでフロントエンドと型を共有する（`hc`）仕組みがわかるようになること。

---

## 1. 安全な DB アクセスと型共有（項目別の整理）

| やりたいこと | 使う書き方 | 理由 |
|---|---|---|
| **SQL へ検索条件を安全に渡す** | `db.prepare("SELECT ... WHERE id = ?").bind(id)` | 文字列連結による SQL インジェクションを防ぐ |
| **サーバーの型をフロントエンドへ共有する** | `const routes = new Hono().get(...); export type AppType = typeof routes;` | チェーンでつなぐと全ルートの型が蓄積され、`hc<AppType>(...)` で補完が効く |

```ts
import { Hono } from "hono";
import { hc } from "hono/client";

// メソッドチェーンで定義すると typeof routes に全ルートの型が貯まる
const routes = new Hono().get("/books", (c) => {
  return c.json([{ id: "1", title: "こころ" }], 200);
});

export type AppType = typeof routes;

// フロント側からは hc<AppType> で型付きクライアントを作れる（ここでは app.request 相当を模擬）
async function main(): Promise<void> {
  const client = hc<AppType>("http://localhost", {
    fetch: (input, init) => routes.request(input, init),
  });
  const res = await client.books.$get();
  console.log("RPC取得:", res.status, await res.json());
}

void main();
// 出力: RPC取得: 200 [ { id: "1", title: "こころ" } ]
```

---

次へ → [③ 読み方編（翻訳カード辞書）](../reading.md) / [④ `dev-standards` 編](../dev-standards.md)
