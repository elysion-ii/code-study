[← Hono 教科書の目次へ戻る](../README.md)

# 発展 02：共通処理を全ルートへ差し込む（ミドルウェア `app.use`）

> **このページのゴール**: 認証やレスポンスヘッダ付与などの共通処理を、各ルートへコピペせず `app.use` と `await next()` で1箇所にまとめられるようになること。

---

## 1. ミドルウェアの実行順（順に実行）

| 順番 | 書く場所 | 何が起きるか |
|---|---|---|
| **1** | `await next()` の**前** | ルート本体が動く前の処理（認証チェック・開始時刻の記録など） |
| **2** | `await next()` | 次のミドルウェア、または一致したルート本体を実行する |
| **3** | `await next()` の**後** | ルート本体が終わったあとの処理（ヘッダ付与・処理時間ログなど） |

```ts
import { Hono } from "hono";

const app = new Hono();

app.use("/api/*", async (c, next) => {
  await next();
  c.header("X-Trace", "ok");
});

app.get("/api/ping", (c) => c.json({ pong: true }, 200));

async function main(): Promise<void> {
  const res = await app.request("/api/ping");
  console.log("status:", res.status, "header:", res.headers.get("X-Trace"));
}

void main();
// 出力: status: 200 header: ok
```

---

次へ → [発展 03：環境変数・ログイン情報を型安全に渡す（`Bindings` と `Variables`）](./03-context-types.md)
