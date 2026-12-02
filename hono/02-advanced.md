# Hono の教科書 ② 発展編（綺麗な書き方と省略記法）

> **この教科書のゴール**: [① 基礎編（`01-basics.md`）](./01-basics.md) で動かせるようになった Hono API を、**Zod バリデーション・ミドルウェア・型安全な Context・パラメータ化 DB アクセス**で綺麗に整理し、現場でよく見る Hono の省略記法も読めるようになること。
>
> - **確認方法**: すべて `await app.request(...)` ＋ `console.log`（`// 出力: ...` 付き）で動きを確かめられます。

---

## 目次

- [第1章 基礎編の書き方 → 綺麗な書き方（ステップアップ逆引き）](#第1章-基礎編の書き方--綺麗な書き方ステップアップ逆引き)
  - [1-0. ステップアップ全体早見表](#1-0-ステップアップ全体早見表)
  - [1-1. リクエスト検証を1行で型安全にする（@hono/zod-validator）](#1-1-リクエスト検証を1行で型安全にするhonozod-validator)
  - [1-2. 共通処理（ログ・認証）を全ルートへ差し込む（ミドルウェア app.use）](#1-2-共通処理ログ認証を全ルートへ差し込むミドルウェア-appuse)
  - [1-3. 環境変数・認証済みユーザーを型安全に渡す（Bindings と Variables）](#1-3-環境変数認証済みユーザーを型安全に渡すbindings-と-variables)
  - [1-4. 業務エラーをすっきり投げて捕まえる（HTTPException と app.onError）](#1-4-業務エラーをすっきり投げて捕まえるhttpexception-と-apponerror)
  - [1-5. データベースへ安全にアクセスする（パラメータ化クエリ）](#1-5-データベースへ安全にアクセスするパラメータ化クエリ)
  - [1-6. API の型をフロントエンドと共有する（Hono RPC hc）](#1-6-api-の型をフロントエンドと共有するhono-rpc-hc)
- [第2章 Hono でよく出会う省略記法 → 基礎編（省略しない形）の逆引き表](#第2章-hono-でよく出会う省略記法--基礎編省略しない形の逆引き表)

---

## 第1章 基礎編の書き方 → 綺麗な書き方（ステップアップ逆引き）

### 1-0. ステップアップ全体早見表

| 基礎編の書き方 | 困り始めるサイン | 発展編で選ぶ部品 | 節 |
|---|---|---|---|
| ハンドラごとに `c.req.json() as ...` ＋手書き `if` | 検証漏れや型キャストの嘘が起きる | `@hono/zod-validator`（`zValidator`） | [1-1](#1-1-リクエスト検証を1行で型安全にするhonozod-validator) |
| 各ルートにログや認証チェックをコピペ | 変更漏れが起きる | ミドルウェア（`app.use`） | [1-2](#1-2-共通処理ログ認証を全ルートへ差し込むミドルウェア-appuse) |
| グローバル変数で設定やユーザー情報を持つ | リクエスト間で状態が混ざる・型が付かない | `new Hono<{ Bindings; Variables }>()` | [1-3](#1-3-環境変数認証済みユーザーを型安全に渡すbindings-と-variables) |
| 深い関数から `null` やエラー文字列をバケツリレー | ルート側の分岐だらけになる | `HTTPException` ＋ `app.onError` | [1-4](#1-4-業務エラーをすっきり投げて捕まえるhttpexception-と-apponerror) |
| メモリ配列 `books.push(...)` | 再起動で消える・検索や同時更新に弱い | パラメータ化 SQL（D1 / SQLite） | [1-5](#1-5-データベースへ安全にアクセスするパラメータ化クエリ) |
| フロント側で URL や応答型を手書き | API を直したときにフロントの型がズレる | Hono RPC（`hc<AppType>`） | [1-6](#1-6-api-の型をフロントエンドと共有するhono-rpc-hc) |

---

### 1-1. リクエスト検証を1行で型安全にする（`@hono/zod-validator`）

| 検証対象 | 書き方 | 取り出し方 |
|---|---|---|
| JSON ボディ | `zValidator("json", bodySchema)` | `c.req.valid("json")` |
| クエリ文字列 | `zValidator("query", querySchema)` | `c.req.valid("query")` |

```ts
import { Hono } from "hono";
import { zValidator } from "@hono/zod-validator";
import { z } from "zod";

const createBookSchema = z.object({
  title: z.string().trim().min(1),
  priceYen: z.number().int().min(0),
});

const searchQuerySchema = z.object({
  keyword: z.string().trim().min(1).optional(),
});

const app = new Hono()
  .post("/books", zValidator("json", createBookSchema), (c) => {
    const body = c.req.valid("json"); // 型は { title: string; priceYen: number } で確定済み
    return c.json({ created: body }, 201);
  })
  .get("/books", zValidator("query", searchQuerySchema), (c) => {
    const { keyword } = c.req.valid("query");
    return c.json({ keyword: keyword ?? "" }, 200);
  });

// 【使い方】NG リクエスト（自動で 400）と OK リクエストを確認
async function main(): Promise<void> {
  const ng = await app.request("/books", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title: "", priceYen: -10 }),
  });
  console.log("POST NG:", ng.status);
  // 出力: POST NG: 400

  const ok = await app.request("/books", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title: " こころ ", priceYen: 500 }),
  });
  console.log("POST OK:", ok.status, await ok.text());
  // 出力: POST OK: 201 {"created":{"title":"こころ","priceYen":500}}

  const q = await app.request("/books?keyword=夏目");
  console.log("GET query:", q.status, await q.text());
  // 出力: GET query: 200 {"keyword":"夏目"}
}

main();
```

---

### 1-2. 共通処理（ログ・認証）を全ルートへ差し込む（ミドルウェア `app.use`）

ミドルウェアは `await next()` の**前**に前処理（認証チェック等）、**後**に後処理（所要時間ログ等）を書きます。

| やりたいこと | 書き方 |
|---|---|
| すべてのルートへ共通処理をかける | `app.use("*", async (c, next) => { ...; await next(); })` |
| `/api/*` 配下だけに認証をかける | `app.use("/api/*", async (c, next) => { ... })` |

```ts
import { Hono } from "hono";

const app = new Hono();

// 全ルートに所要時間ログを差し込む
app.use("*", async (c, next) => {
  const start = Date.now();
  await next();
  console.log(`[LOG] ${c.req.method} ${c.req.path} -> ${c.res.status} (${Date.now() - start}ms)`);
});

// /api/* だけ簡易 Bearer 認証をかける
app.use("/api/*", async (c, next) => {
  const auth = c.req.header("Authorization");
  if (auth !== "Bearer valid-token") {
    return c.json({ error: "認証が必要です。" }, 401);
  }
  await next();
});

app.get("/health", (c) => c.json({ status: "ok" }));
app.get("/api/secret", (c) => c.json({ data: "秘密データ" }));

// 【使い方】公開ルート・未認証・認証済みの3通りを確認
async function main(): Promise<void> {
  console.log("health:", (await app.request("/health")).status);
  console.log("未認証:", (await app.request("/api/secret")).status);
  const ok = await app.request("/api/secret", {
    headers: { Authorization: "Bearer valid-token" },
  });
  console.log("認証済:", ok.status, await ok.text());
}

main();
// 出力例:
// [LOG] GET /health -> 200 (0ms)
// health: 200
// [LOG] GET /api/secret -> 401 (0ms)
// 未認証: 401
// [LOG] GET /api/secret -> 200 (0ms)
// 認証済: 200 {"data":"秘密データ"}
```

---

### 1-3. 環境変数・認証済みユーザーを型安全に渡す（`Bindings` と `Variables`）

排他ではなく、役割ごとに2つを使い分けます。

| 入れたいもの | 型パラメータ名 | 読み方・書き方 |
|---|---|---|
| 実行環境から渡される設定・DB（Cloudflare D1・環境変数） | `Bindings` | `c.env.APP_NAME`（読み取り専用） |
| ミドルウェアがリクエストごとに設定する値（認証済み `userId` 等） | `Variables` | `c.set("userId", ...)` / `c.get("userId")` |

```ts
import { Hono } from "hono";

interface AppEnv {
  Bindings: { readonly APP_NAME: string };
  Variables: { userId: string };
}

const app = new Hono<AppEnv>();

app.use("/me", async (c, next) => {
  c.set("userId", "user-42");
  await next();
});

app.get("/me", (c) => {
  return c.json({
    app: c.env.APP_NAME,
    userId: c.get("userId"),
  });
});

// 【使い方】app.request の第3引数でテスト用の Bindings を渡せる
async function main(): Promise<void> {
  const res = await app.request("/me", {}, { APP_NAME: "BookShelf" });
  console.log("応答:", res.status, await res.text());
  // 出力: 応答: 200 {"app":"BookShelf","userId":"user-42"}
}

main();
```

---

### 1-4. 業務エラーをすっきり投げて捕まえる（`HTTPException` と `app.onError`）

| やりたいこと | 使う部品 |
|---|---|
| 呼び出し先から HTTP ステータス付きで処理を中断する | `throw new HTTPException(404, { message: "..." })` |
| `HTTPException` と予期しない例外を1か所で整形する | `app.onError((err, c) => ...)` |

```ts
import { Hono } from "hono";
import { HTTPException } from "hono/http-exception";

const app = new Hono();

app.get("/books/:id", (c) => {
  if (c.req.param("id") !== "1") {
    throw new HTTPException(404, { message: "指定された本は見つかりません。" });
  }
  return c.json({ id: 1, title: "こころ" });
});

app.onError((err, c) => {
  if (err instanceof HTTPException) {
    return c.json({ error: err.message }, err.status);
  }
  return c.json({ error: "サーバー内部でエラーが発生しました。" }, 500);
});

async function main(): Promise<void> {
  const ok = await app.request("/books/1");
  console.log("OK:", ok.status, await ok.text());
  // 出力: OK: 200 {"id":1,"title":"こころ"}

  const ng = await app.request("/books/999");
  console.log("NG:", ng.status, await ng.text());
  // 出力: NG: 404 {"error":"指定された本は見つかりません。"}
}

main();
```

---

### 1-5. データベースへ安全にアクセスする（パラメータ化クエリ）

SQL 文字列へ値を連結せず、必ずプレースホルダ `?` と `.bind(...)` を使います（Cloudflare D1 / SQLite の例）。

| 守るべき基本 | 書き方 |
|---|---|
| SQL インジェクション防止 | `db.prepare("SELECT ... WHERE id = ?").bind(id).first()` |
| 複数更新をまとめて成功・失敗させる | `await db.batch([stmt1, stmt2])`（トランザクション相当） |

```ts
// D1 互換の最小インターフェース（テスト時は偽物へ差し替え可能）
interface BookRow {
  readonly id: number;
  readonly title: string;
  readonly price_yen: number;
}

interface SqlClient {
  queryByMinPrice(minPriceYen: number): Promise<readonly BookRow[]>;
}

// 本番の D1 実装例:
// const rows = await c.env.DB
//   .prepare("SELECT id, title, price_yen FROM books WHERE price_yen >= ? ORDER BY id ASC")
//   .bind(minPriceYen)
//   .all<BookRow>();

// 【使い方】インメモリ偽物で動作確認
const fakeDb: SqlClient = {
  async queryByMinPrice(minPriceYen) {
    const all: BookRow[] = [
      { id: 1, title: "坊っちゃん", price_yen: 400 },
      { id: 2, title: "こころ", price_yen: 500 },
    ];
    return all.filter((r) => r.price_yen >= minPriceYen);
  },
};

async function main(): Promise<void> {
  const found = await fakeDb.queryByMinPrice(500);
  console.log("500円以上のDB検索結果:", found);
  // 出力: 500円以上のDB検索結果: [ { id: 2, title: 'こころ', price_yen: 500 } ]
}

main();
```

---

### 1-6. API の型をフロントエンドと共有する（Hono RPC `hc`）

ルート定義をメソッドチェーンでつないで `export type AppType = typeof app;` と書き出すと、クライアント側で `hc<AppType>(baseUrl)` を使って **URL と応答型を自動補完** できます。

```ts
import { Hono } from "hono";
import { hc } from "hono/client";

// メソッドチェーンで定義するとルート情報が型に保持される
const app = new Hono()
  .get("/books", (c) => c.json({ items: [{ id: 1, title: "こころ" }] }));

type AppType = typeof app;

// 【使い方】fetch 部分に app.request を渡せば通信なしで RPC クライアントを試せる
async function main(): Promise<void> {
  const client = hc<AppType>("http://localhost", { fetch: app.request });
  const res = await client.books.$get();
  const data = await res.json(); // data.items[0].title が型推論される
  console.log("RPC取得:", data.items[0].title);
  // 出力: RPC取得: こころ
}

main();
```

---

## 第2章 Hono でよく出会う省略記法 → 基礎編（省略しない形）の逆引き表

| 省略した書き方 | 省略しない形（基礎編の形） | 動作上の注意点 |
|---|---|---|
| `app.get("/hi", (c) => c.json({ ok: true }))` | `app.get("/hi", function (c: Context): Response { return c.json({ ok: true }, 200); })` | `c.json(obj)` の第2引数省略時は `200` |
| `const app = new Hono().get(...).post(...);` | `const app = new Hono(); app.get(...); app.post(...);` | **違い**: チェーンでつなぐと `typeof app` に全ルート型が蓄積され `hc`（RPC）が効く |
| `const { id } = c.req.param();` | `const id: string = c.req.param("id");` | 引数なしの `c.req.param()` は全パラメータのオブジェクトを返す |
| `const body = c.req.valid("json");` | `zValidator` ミドルウェア通過後に検証済み値を取得 | ミドルウェアを通っていないルートでは使えない |
| `app.basePath("/api")` | 全ルートの先頭に `"/api"` を手動で書く | プレフィックス付きの新しい Hono インスタンスを返す |

---

## 次のステップ

`elysion-ii/dev-standards`（v5.0.1 時点）の `web-api.md`・`security.md` 等を Hono へ適用した3段階比較は、**[③ `dev-standards` 編（`03-dev-standards.md`）](./03-dev-standards.md)** に進んでください。
