[← Hono 教科書の目次へ戻る](../README.md)

# 発展 01：リクエスト検証を1行で型安全にする（`@hono/zod-validator`）

> **このページのゴール**: 各ルートの先頭で毎回手動 `if` チェックを書く代わりに、`zValidator` で検証と型付けを1箇所にまとめられるようになること。

---

## 1. 基礎編からの切り替え目安（排他な2択）

| やり方 | 特徴 | 選び方 |
|---|---|---|
| **ルートの中で手動 `if`＋`as`** | 項目が増えると抜け漏れが出やすい | 最小のプロトタイプまで |
| **`zValidator("json", schema)`** | 不正なら自動で `400` を返し、通過後は `c.req.valid("json")` が型安全 | 実務の標準形 |

```ts
import { Hono } from "hono";
import { z } from "zod";
import { zValidator } from "@hono/zod-validator";

const bookSchema = z.object({
  title: z.string().trim().min(1),
  priceYen: z.number().int().nonnegative(),
});

const app = new Hono();

app.post("/books", zValidator("json", bookSchema), async (c) => {
  const body = c.req.valid("json"); // 検証済みの型が自動で付く
  return c.json({ title: body.title, priceYen: body.priceYen }, 201);
});

async function main(): Promise<void> {
  const ok = await app.request("/books", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title: "こころ", priceYen: 500 }),
  });
  console.log("正常:", ok.status, await ok.json());

  const ng = await app.request("/books", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title: "", priceYen: -1 }),
  });
  console.log("検証エラー:", ng.status);
}

void main();
// 出力:
// 正常: 201 { title: "こころ", priceYen: 500 }
// 検証エラー: 400
```

---

次へ → [発展 02：共通処理を全ルートへ差し込む（`app.use`）](./02-middleware.md)
