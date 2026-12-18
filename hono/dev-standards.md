[← Hono 教科書の目次へ戻る](./README.md)

# Hono の教科書 ④ `dev-standards` 編（`v6.0.0` 準拠）

> **この教科書のゴール**: [基礎編（`basics/`）](./basics/01-setup.md) と [発展編（`advanced/`）](./advanced/01-validation.md) の Hono API に、`elysion-ii/dev-standards`（**v6.0.0**）の共有ルール（`web-api.md`・`standard.md`・`security.md`・`db.md`・`values.md`）を当てると **どこがどう変わるか** を理解すること。
>
> - **適用範囲の注意**: `elysion-ii/dev-standards` v6.0.0 には Hono 専用のスタックルールファイルは存在しないため、共有ルールを Hono へ適用した実践例としてまとめています。

---

## 第1部 同じ題材の3段階比較（基礎 → 発展 → `v6.0.0` 準拠）

題材：**「一覧のページ上限・リクエストサイズ上限・ヘッダー認証・所有者チェック・Problem Details エラー」**

| 観点 | 基礎編 | 発展編 | `v6.0.0` 準拠 |
|---|---|---|---|
| **エラー形式** | ルートごとに `{ error: ... }` | `HTTPException` | **RFC 9457 Problem Details（`application/problem+json`）** に統一（`Uniform Error Format & Status`） |
| **一覧取得** | 全件返す | `limit` だけ受け取る | **サーバー側 `MAX_PAGE_SIZE` 上限**＋決定的並び順（`Bounded & Paginated Collections`） |
| **ボディ上限・認証** | 上限なし・URL トークン許容 | `Authorization` ヘッダー | **`bodyLimit`（413）**・URL 資格情報の拒否・**毎回所有者一致を検証**（`Authorization on Every Access`） |

```ts
import { Hono } from "hono";
import { bodyLimit } from "hono/body-limit";
import { HTTPException } from "hono/http-exception";

const MAX_BODY_BYTES = 64 * 1024;
const MAX_PAGE_SIZE = 50;

const app = new Hono<{ Variables: { userId: string } }>();

// 1. ボディサイズ上限（巨大リクエストを 413 で遮断）
app.use("*", bodyLimit({ maxSize: MAX_BODY_BYTES }));

// 2. 認証（URL クエリのトークンを拒否し、Authorization ヘッダーのみ受け付ける）
app.use("/notes/*", async (c, next) => {
  if (c.req.query("token") !== undefined || c.req.query("apiKey") !== undefined) {
    throw new HTTPException(400, { message: "URL クエリに認証情報を含めないでください" });
  }
  const auth = c.req.header("Authorization");
  if (auth !== "Bearer demo-user-1") {
    throw new HTTPException(401, { message: "認証が必要です" });
  }
  c.set("userId", "user-1");
  await next();
});

// 3. RFC 9457 Problem Details でエラー形式を統一
app.onError((err, c) => {
  const status = err instanceof HTTPException ? err.status : 500;
  const detail = err instanceof HTTPException ? err.message : "サーバー内部エラー";
  return c.json(
    { type: "about:blank", title: "Request Error", status: status, detail: detail },
    status,
    { "Content-Type": "application/problem+json" },
  );
});

// 4. 所有者一致チェック＋上限付きページネーション
const sampleNotes = [{ id: "n1", ownerId: "user-1", title: "メモ1" }];

app.get("/notes", (c) => {
  const caller = c.get("userId");
  const rawLimit = Number(c.req.query("limit") ?? "20");
  const limit = Number.isInteger(rawLimit) && rawLimit > 0 ? Math.min(rawLimit, MAX_PAGE_SIZE) : 20;
  const owned = sampleNotes.filter((n) => n.ownerId === caller).slice(0, limit);
  return c.json({ items: owned, limit: limit }, 200);
});

async function main(): Promise<void> {
  const ok = await app.request("/notes?limit=100", {
    headers: { Authorization: "Bearer demo-user-1" },
  });
  console.log("成功:", ok.status, await ok.json());

  const ng = await app.request("/notes?token=secret");
  console.log("URL資格情報拒否:", ng.status, ng.headers.get("Content-Type"), await ng.json());
}

void main();
// 出力:
// 成功: 200 { items: [ { id: "n1", ownerId: "user-1", title: "メモ1" } ], limit: 50 }
// URL資格情報拒否: 400 application/problem+json { type: "about:blank", title: "Request Error", status: 400, detail: "URL クエリに認証情報を含めないでください" }
```

---

## 第2部 `dev-standards` v6.0.0 共有ルール逆引き表

| ルール（出典：v6.0.0） | 守るもの | やりがちな書き方（NG） | `dev-standards` 準拠（OK） |
|---|---|---|---|
| **Uniform Error Format** (`web-api.md`) | クライアントの機械的なエラー処理 | ルートごとに違う JSON 形式／`200` でエラー返し | RFC 9457 Problem Details ＋適切な `4xx`/`5xx` |
| **Bounded Collections** (`web-api.md`) | 大量件数での枯渇防止 | 無制限の全件返却 | サーバー側 `MAX_PAGE_SIZE` 強制＋決定的ソート |
| **Request Size & Credentials** (`web-api.md`・`security.md`) | 過大ボディ・URL ログからの鍵漏えい防止 | 上限なし／`?apiKey=...` 許容 | `bodyLimit` ＋ `Authorization` ヘッダーのみ |
| **Authorization on Every Access** (`security.md`) | 他人データ参照（IDOR）防止 | ログイン済み確認だけで ID 取得 | 毎回 `record.ownerId === callerUserId` を検証 |
| **Values Never Become Code** (`standard.md`・`db.md`) | SQL インジェクション防止 | SQL 文字列へ入力値を連結 | `.prepare("... ?").bind(value)` のパラメータ化 |

---

## 次のステップ

- **基礎から書き直したいとき** → [基礎編（`basics/`）](./basics/01-setup.md)
- **設計を引き締めたいとき** → [発展編（`advanced/`）](./advanced/01-validation.md)
- **目の前の1行を読みたいとき** → [③ 読み方編（`reading.md`）](./reading.md)
