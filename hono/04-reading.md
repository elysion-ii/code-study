[← Hono 教科書の目次へ戻る](./README.md)

# Hono の教科書 ④ 読み方編（記号・構文枠・暗黙ルール・省略記法の逆引き）

> **この教科書のゴール**: 他人が書いた Hono（Web API）のコードを見たときに、**ルート定義・ミドルウェア・Context の型枠・暗黙の既定値・省略記法を基礎編の形へ分解して自力で読めるようになること**。
>
> - **TypeScript 本体の文法**（`=>`・分割代入・`??`・`?.` 等）は [TypeScript ④ 読み方編（`../typescript/04-reading.md`）](../typescript/04-reading.md) を参照してください。本書は **Hono 特有の読み方** に絞って解説します。
> - **確認方法**: すべての例は `await app.request(...)` ＋ `console.log`（`// 出力: ...` 付き）でリクエストとレスポンスの変化を確認できます。

---

## 目次

- [第1章 記号・Hono 固有記法からの逆引き表](#第1章-記号hono-固有記法からの逆引き表)
- [第2章 宣言の「枠（スロット）」分解図](#第2章-宣言の枠スロット分解図)
- [第3章 書かないとどうなるか（暗黙ルール・デフォルト一覧）](#第3章-書かないとどうなるか暗黙ルールデフォルト一覧)
- [第4章 省略記法 → 省略しない形（基礎編の形）逆引き表](#第4章-省略記法--省略しない形基礎編の形逆引き表)
- [第5章 複合1行の段階的分解トレース例](#第5章-複合1行の段階的分解トレース例)
- [第6章 ファイル・ミドルウェアをまたぐ追い方（リクエスト → ミドルウェア → ルート → 応答）](#第6章-ファイルミドルウェアをまたぐ追い方リクエスト--ミドルウェア--ルート--応答)

---

## 第1章 記号・Hono 固有記法からの逆引き表

Hono のコードでよく見かける特有の記法を引く **見た目 → 名前 → 意味（項目別の逆引き表）** です。

| 見た目 | 名前 | 何を表すか | 短い例 |
|---|---|---|---|
| `(c) => ...` | ルートハンドラ | 1リクエスト分の情報と応答作成機能を持つ `Context` (`c`) を受けて `Response` を返す関数 | `app.get("/hi", (c) => c.text("ok"))` |
| `(c, next) => ...` | ミドルウェア関数 | ルート処理の前後で共通処理を実行する（`await next()` で次の処理へ渡す） | `async (c, next) => { await next(); }` |
| `:id`（パス文字列内） | パスパラメータ | URL のその位置に入った値に名前を付けて取り出す目印 | `app.get("/books/:id", ...)` |
| `*`（パス文字列内） | ワイルドカードルート | 配下のすべてのパスに一致させる（主に `app.use("/api/*", ...)`） | `app.use("/api/*", authMiddleware)` |
| `new Hono<{ Bindings; Variables }>()` | 環境・変数型付き Hono | `c.env`（環境変数・DB 等）と `c.get` / `c.set`（ミドルウェア間の値渡し）に型を付ける | `const app = new Hono<{ Variables: { userId: string } }>()` |
| `typeof app` | ルート型の抽出 | メソッドチェーンで蓄えた全ルートの型を Hono RPC (`hc`) 用に取り出す | `export type AppType = typeof routes;` |
| `c.req.valid("json")` | 検証済み入力の取得 | `zValidator` ミドルウェアを通過した後の型安全なリクエスト値を取る | `const body = c.req.valid("json");` |

---

## 第2章 宣言の「枠（スロット）」分解図

Hono のルート定義・ミドルウェア・アプリ生成は **決まった枠の並び** で書かれます。

### 2-1. `new Hono<Env>()` とルート登録の枠

```text
// アプリ生成
const app = new Hono<{ Bindings: 環境変数やDBの型; Variables: c.set/c.getする値の型 }>();

// ルート登録（ミドルウェアは0個以上並べられる）
app.[① HTTPメソッド]("[② パス]", [③ ミドルウェア1, ...], [④ 最終ハンドラ(c) => Response])
app.post            ("/books",   zValidator("json", schema), async (c) => c.json(..., 201))
```

| 枠 | 役割 | 組み合わせルール | 例 |
|---|---|---|---|
| **① HTTP メソッド** | 受け付ける操作 | **排他（`get` / `post` / `put` / `delete` 等から1つ）** | `app.get` / `app.post` / `app.delete` |
| **② パス** | 一致させる URL | 文字列1つ必須 | `"/books"` / `"/books/:id"` |
| **③ ミドルウェア** | 事前の共通処理・検証 | 0個以上、並んだ順に実行 | `authMiddleware`, `zValidator(...)` |
| **④ 最終ハンドラ** | レスポンスを返す本体 | **必須で1つ**（`c.json` 等で `Response` を返す） | `async (c) => c.json(data, 200)` |

### 2-2. ミドルウェアの枠（`await next()` を境に前後に分かれる）

```text
app.use("[① 対象パス]", async (c, next) => {
  // [② 前処理] ルートハンドラが動く前（認証チェック・開始時刻記録など）
  await next();
  // [③ 後処理] ルートハンドラが終わった後（レスポンスヘッダ追加・ログ出力など）
});
```

---

## 第3章 書かないとどうなるか（暗黙ルール・デフォルト一覧）

Hono で記述を省略したときの既定動作（項目別の独立一覧）です。

| 省略した場所 | 書かないとどうなるか | 注意点・理由 |
|---|---|---|
| `c.json(obj)` / `c.text(str)` の第2引数 | **HTTP ステータス `200`（OK）** が返る | 作成成功の `201` や入力エラーの `400` を返すときは第2引数に明示する |
| どのルートにも一致しない URL | **自動で `404`（Not Found）** が返る | 独自の 404 JSON を返したい場合は `app.notFound(...)` を登録する |
| ルート内で未捕捉のエラーが投げられた | **`app.onError` が動き、未登録なら `500` が返る** | `HTTPException` も `app.onError` を通る（登録済みならそちらが優先） |
| `app.use(handler)` の第1引数（パス） | **全パス（`"*"`）に適用** される | 特定の配下だけに絞るなら `app.use("/api/*", handler)` のように書く |
| `app.route("/books", subApp)` | `subApp` 内の全ルート先頭に `/books` が付く | `subApp` 側の `get("/")` は `/books`、`get("/:id")` は `/books/:id` になる |
| ファイル末尾の `export default app` | **ランタイムの既定エントリとして起動対象になる** | Cloudflare Workers / Bun / Hono CLI 等が `default` エクスポートを読み込む |

---

## 第4章 省略記法 → 省略しない形（基礎編の形）逆引き表

Hono でよく出会う省略記法を、**基礎編の省略しない形** に戻して読むための逆引き表です。

| 省略した書き方 | 省略しない形（基礎編の形） | 動作上の注意点 |
|---|---|---|
| `app.get("/hi", (c) => c.json({ ok: true }))` | `app.get("/hi", function (c: Context): Response { return c.json({ ok: true }, 200); })` | `c.json(obj)` の第2引数省略時は `200` |
| `const app = new Hono().get(...).post(...);` | `const app = new Hono(); app.get(...); app.post(...);` | **違い**: チェーンでつなぐと `typeof app` に全ルート型が蓄積され `hc`（RPC）が効く |
| `app.get("/a", mw1, mw2, handler)` | `app.use("/a", mw1); app.use("/a", mw2); app.get("/a", handler);` | ルート単位でミドルウェアを直列に差し込める |
| `const { id } = c.req.param();` | `const id: string = c.req.param("id");` | 引数なしの `c.req.param()` は全パラメータのオブジェクトを返す |
| `const q = c.req.query();` | `const page = c.req.query("page");` | 引数なしは全クエリ文字列の `Record<string, string>` を返す |
| `const body = c.req.valid("json");` | `zValidator` ミドルウェア通過後に検証済み値を取得 | ミドルウェアを通っていないルートでは使えない |
| `c.set("userId", id)` / `c.get("userId")` | ミドルウェアとハンドラ間で `c` を通して値を共有 | `new Hono<{ Variables: { ... } }>()` の型定義とセットで使う |
| `return c.body(null, 204);` | 本体なしのレスポンス（`204 No Content`）を明示して返す | 削除成功など、JSON を返さないときに使う |
| `app.basePath("/api")` | 全ルートの先頭に `"/api"` を手動で書く | プレフィックス付きの新しい Hono インスタンスを返す |

### 4-1. よく迷う記法の「宣言＋`app.request`＋出力」確認

```ts
import { Hono } from "hono";
import type { Context, Next } from "hono";

const app = new Hono<{ Variables: { requestId: string } }>();

// ミドルウェアで c.set し、ルート側で c.get する
async function attachRequestId(c: Context, next: Next): Promise<void> {
  c.set("requestId", "req-001");
  await next();
}

// ハンドラ前のミドルウェア渡し＋ c.json の第2引数省略（200）
app.get("/books/:id", attachRequestId, (c) => {
  const { id } = c.req.param();
  const requestId = c.get("requestId");
  return c.json({ id: id, requestId: requestId });
});

async function main(): Promise<void> {
  const res = await app.request("/books/42");
  console.log("status:", res.status, "body:", await res.json());
}

void main();
// 出力:
// status: 200 body: { id: "42", requestId: "req-001" }
```

---

## 第5章 複合1行の段階的分解トレース例

### 例1：ルート登録 ＋ `zValidator` ＋ 非同期アロー ＋ `c.req.valid` ＋ ステータス `201`

```ts
// 元の1行
app.post("/books", zValidator("json", bookSchema), async (c) => c.json(c.req.valid("json"), 201));
```

| ステップ | 何を分解するか | 展開後の読み方 |
|---|---|---|
| **Step 1** | メソッドとパスを読む | `POST /books` へのリクエストを受ける |
| **Step 2** | 途中の引数（ミドルウェア）を読む | 本体の前に `zValidator("json", bookSchema)` が走り、不正な JSON なら自動で `400` を返して止める |
| **Step 3** | 最終ハンドラを分解する | 検証を通った値 `c.req.valid("json")` を取り出し、ステータス `201` の JSON として返す |

```ts
import { Hono } from "hono";
import { z } from "zod";
import { zValidator } from "@hono/zod-validator";

const bookSchema = z.object({ title: z.string().min(1) });
const app = new Hono();

app.post("/books", zValidator("json", bookSchema), async (c) => c.json(c.req.valid("json"), 201));

async function main(): Promise<void> {
  const ok = await app.request("/books", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title: "こころ" }),
  });
  console.log("正常:", ok.status, await ok.json());

  const ng = await app.request("/books", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title: "" }),
  });
  console.log("検証エラー:", ng.status);
}

void main();
// 出力:
// 正常: 201 { title: "こころ" }
// 検証エラー: 400
```

---

## 第6章 ファイル・ミドルウェアをまたぐ追い方（リクエスト → ミドルウェア → ルート → 応答）

Hono アプリ全体を読むときは、**「① 入口の共通ミドルウェア（`app.use`）→ ② ルート振り分け（`app.route`）→ ③ ルート本体とエラー出口（`app.onError`）」** の順に追います（順に実行する読み方手順）。

| 順番 | 見る場所 | 何を確かめるか |
|---|---|---|
| **1** | 親アプリ（`index.ts` 等）の `app.use` | どのパスにどの前処理（認証・ログ等）が先にかかるか |
| **2** | 親アプリの `app.route("/prefix", sub)` | URL の先頭プレフィックスがどこへつながるか |
| **3** | サブアプリ（`books.ts` 等）のルート | 実際にどの JSON・ステータスコードを返すか |
| **4** | `app.onError` | 例外や `HTTPException` が投げられたときにどの形式で返すか |

```ts
import { Hono } from "hono";
import { HTTPException } from "hono/http-exception";

// 2. 【サブアプリ（別ファイル想定）】プレフィックスなしの相対パスで書く
const booksRoutes = new Hono();
booksRoutes.get("/:id", (c) => {
  const id = c.req.param("id");
  if (id === "0") {
    throw new HTTPException(404, { message: "書籍が見つかりません" });
  }
  return c.json({ id: id, title: "こころ" }, 200);
});

// 1. 【親アプリ】ミドルウェア・エラー処理・app.route をつなぐ
const app = new Hono();

app.use("*", async (c, next) => {
  await next(); // 先にサブアプリ等を実行させ、戻ってきたレスポンスにヘッダを足す
  c.header("X-App-Trace", "passed");
});

app.onError((err, c) => {
  if (err instanceof HTTPException) {
    return c.json({ error: err.message }, err.status);
  }
  return c.json({ error: "サーバーエラー" }, 500);
});

app.route("/books", booksRoutes);

async function main(): Promise<void> {
  const res1 = await app.request("/books/1");
  console.log("成功:", res1.status, res1.headers.get("X-App-Trace"), await res1.json());

  const res2 = await app.request("/books/0");
  console.log("エラー:", res2.status, await res2.json());
}

void main();
// 出力:
// 成功: 200 passed { id: "1", title: "こころ" }
// エラー: 404 { error: "書籍が見つかりません" }
```

---

## 次のステップ（4冊の使い分け）

- **明示的な最小構成で書いてみたいとき** → [① 基礎編（`01-basics.md`）](./01-basics.md)
- **API を型安全・綺麗に整えたいとき** → [② 発展編（`02-advanced.md`）](./02-advanced.md)
- **`elysion-ii/dev-standards` 準拠の設計を見たいとき** → [③ `dev-standards` 編（`03-dev-standards.md`）](./03-dev-standards.md)
