[← Hono 教科書の目次へ戻る](../README.md)

# 基礎 01：Hono の仕組みと最小アプリ

> **このページのゴール**: Hono プロジェクトを作り、サーバーを起動せずに `app.request(...)` でそのまま動作確認できる最小の API を動かすこと。

---

## 1. セットアップと起動（順に実行）

| 順番 | やること | コマンド |
|---|---|---|
| **1** | プロジェクト作成 | `npm create hono@latest my-api`（`nodejs` テンプレート） |
| **2** | 開発サーバー起動 | `npm run dev` |
| **3** | スクリプト単体実行 | `npx tsx index.ts` |

```ts
import { Hono } from "hono";
import type { Context } from "hono";

const app = new Hono();

app.get("/health", function (c: Context): Response {
  return c.json({ ok: true }, 200);
});

async function main(): Promise<void> {
  const res: Response = await app.request("/health");
  console.log("ステータス:", res.status);
  console.log("応答JSON:", await res.json());
}

void main();
// 出力:
// ステータス: 200
// 応答JSON: { ok: true }
```

---

次へ → [基礎 02：URL と HTTP メソッドで処理を分ける](./02-routing.md)
