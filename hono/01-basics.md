# Hono の教科書 ① 基礎編（省略なしの最小構成）

> **この教科書のゴール**: 最初から綺麗に書けなくても、**1人で動く Web API（GET・POST・PUT・DELETE・JSON 返却・最低限のエラー処理）を白紙から作れるようになる**こと。
>
> - **書き方をそろえています**: アロー関数 `=>`・配列高階メソッド（`map` / `filter` / `find`）・分割代入・スプレッド `...`・`?.`・`??`・三項演算子 `? :` を使わず、明示的な `function`・`for`・`if` だけで書きます。
> - **確認方法**: すべての例は Hono 標準の `await app.request(...)` でその場からリクエストを送り、`console.log` で **HTTP ステータスと JSON レスポンス（`// 出力: ...` 付き）** を確認できる形にしています。

---

## 目次（やりたいことから引く）

- [第0章 最初の1歩（Hono の仕組みと最小起動）](#第0章-最初の1歩hono-の仕組みと最小起動)
- [第1章 URL と HTTP メソッドで処理を分ける](#第1章-url-と-http-メソッドで処理を分ける)
- [第2章 JSON を受け取って返す（登録 → 一覧 → 1件取得）](#第2章-json-を受け取って返す登録--一覧--1件取得)
- [第3章 最低限の入力チェックとエラー返却（400 / 404 / 500）](#第3章-最低限の入力チェックとエラー返却400--404--500)
- [第4章 ルートを機能別ファイルへ分ける（`app.route`）](#第4章-ルートを機能別ファイルへ分けるapproute)
- [第5章 白紙から API を作るときの4ステップ・チェックリスト](#第5章-白紙から-api-を作るときの4ステップチェックリスト)

---

## 第0章 最初の1歩（Hono の仕組みと最小起動）

### 0-1. セットアップと起動コマンド

| やりたいこと | 実行するコマンド |
|---|---|
| プロジェクト初期化と Hono 導入 | `npm init -y` → `npm install hono @hono/node-server` |
| TypeScript 実行ツール導入 | `npm install -D typescript tsx @types/node` |
| 1ファイルをそのまま実行する | `npx tsx src/index.ts` |

### 0-2. 一番小さい Hono アプリ（テスト呼び出しとサーバー起動）

```ts
import { Hono } from "hono";
import type { Context } from "hono";
// 実際にポート待ち受けするときだけ下を有効にする:
// import { serve } from "@hono/node-server";

// 【宣言】アプリ本体を作り、GET /hello の応答を登録する
const app: Hono = new Hono();

app.get("/hello", function (c: Context): Response {
  return c.json({ message: "こんにちは Hono" }, 200);
});

// 【使い方】app.request() ならサーバー起動なしでそのまま動作確認できる
async function main(): Promise<void> {
  const res: Response = await app.request("/hello");
  const body: string = await res.text();
  console.log("ステータス:", res.status, "/ 本文:", body);
  // 出力: ステータス: 200 / 本文: {"message":"こんにちは Hono"}
}

main();
// 実際にブラウザや curl から繋ぐときは main() の代わりに次を呼ぶ:
// serve({ fetch: app.fetch, port: 3000 });
```

- **`c`（Context）の正体**: 「リクエストを読む道具（`c.req`）」と「レスポンスを作る道具（`c.json`・`c.text`）」をまとめた1回分のやり取りの箱です。

---

## 第1章 URL と HTTP メソッドで処理を分ける

### 1-1. HTTP メソッドの選び方（排他な4択）

| やりたいこと | 使うメソッド | URL の例 |
|---|---|---|
| データを取得する（状態を変えない） | `app.get(...)` | `GET /books`、`GET /books/:id` |
| 新しいデータを1件作成する | `app.post(...)` | `POST /books` |
| 既存データを更新する | `app.put(...)` | `PUT /books/:id` |
| 既存データを削除する | `app.delete(...)` | `DELETE /books/:id` |

### 1-2. URL から値を取り出す（パスパラメータ vs クエリ文字列）

用途ごとに使い分けます。

| 取り出したい値 | URL の形 | Hono の書き方 |
|---|---|---|
| 特定の1件を指す ID（必須） | `/books/42`（定義は `/books/:id`） | `c.req.param("id")`（戻り値 `string`） |
| 検索キーワードなどの絞り込み条件（省略可） | `/books?keyword=夏目` | `c.req.query("keyword")`（戻り値 `string \| undefined`） |

```ts
import { Hono } from "hono";
import type { Context } from "hono";

const app: Hono = new Hono();

// パスパラメータ（:id）を受け取る
app.get("/books/:id", function (c: Context): Response {
  const id: string = c.req.param("id");
  return c.json({ requestedId: id }, 200);
});

// クエリ文字列（?keyword=...）を受け取る
app.get("/books", function (c: Context): Response {
  const keyword: string | undefined = c.req.query("keyword");
  if (keyword !== undefined) {
    return c.json({ mode: "search", keyword: keyword }, 200);
  }
  return c.json({ mode: "all", keyword: "" }, 200);
});

// 作成・更新・削除の最小ハンドラ
app.post("/books", function (c: Context): Response {
  return c.json({ action: "created" }, 201);
});

app.put("/books/:id", function (c: Context): Response {
  return c.json({ action: "updated", id: c.req.param("id") }, 200);
});

app.delete("/books/:id", function (c: Context): Response {
  return c.json({ action: "deleted", id: c.req.param("id") }, 200);
});

// 【使い方】4メソッド＋パス／クエリすべて叩いて結果を見る
async function main(): Promise<void> {
  const r1: Response = await app.request("/books/42");
  console.log("GET /books/42:", r1.status, await r1.text());
  // 出力: GET /books/42: 200 {"requestedId":"42"}

  const r2: Response = await app.request("/books?keyword=夏目");
  console.log("GET /books?keyword=夏目:", r2.status, await r2.text());
  // 出力: GET /books?keyword=夏目: 200 {"mode":"search","keyword":"夏目"}

  const r3: Response = await app.request("/books", { method: "POST" });
  console.log("POST /books:", r3.status, await r3.text());
  // 出力: POST /books: 201 {"action":"created"}

  const r4: Response = await app.request("/books/42", { method: "PUT" });
  console.log("PUT /books/42:", r4.status, await r4.text());
  // 出力: PUT /books/42: 200 {"action":"updated","id":"42"}

  const r5: Response = await app.request("/books/42", { method: "DELETE" });
  console.log("DELETE /books/42:", r5.status, await r5.text());
  // 出力: DELETE /books/42: 200 {"action":"deleted","id":"42"}
}

main();
```

---

## 第2章 JSON を受け取って返す（登録 → 一覧 → 1件取得）

| やりたいこと | 使う部品 |
|---|---|
| クライアントが送ってきた JSON 本文を読む | `await c.req.json()`（ハンドラに `async` を付ける） |
| JSON とステータスコードを返す | `return c.json(オブジェクト, ステータスコード)` |

```ts
import { Hono } from "hono";
import type { Context } from "hono";

interface Book {
  id: number;
  title: string;
  price: number;
}

interface CreateBookBody {
  title: string;
  price: number;
}

// 【宣言】メモリ上に本を持つ最小の CRUD API
const app: Hono = new Hono();
const books: Book[] = [];
let nextId: number = 1;

app.post("/books", async function (c: Context): Promise<Response> {
  const body: CreateBookBody = (await c.req.json()) as CreateBookBody;
  const created: Book = {
    id: nextId,
    title: body.title,
    price: body.price,
  };
  nextId = nextId + 1;
  books.push(created);
  return c.json(created, 201);
});

app.get("/books", function (c: Context): Response {
  return c.json({ items: books, count: books.length }, 200);
});

app.get("/books/:id", function (c: Context): Response {
  const targetId: number = Number(c.req.param("id"));
  for (const book of books) {
    if (book.id === targetId) {
      return c.json(book, 200);
    }
  }
  return c.json({ error: "本が見つかりません。" }, 404);
});

// 【使い方】登録前の一覧 → 1件登録 → 登録後の一覧 → ID検索を確認
async function main(): Promise<void> {
  const before: Response = await app.request("/books");
  console.log("登録前:", before.status, await before.text());
  // 出力: 登録前: 200 {"items":[],"count":0}

  const postRes: Response = await app.request("/books", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title: "こころ", price: 500 }),
  });
  console.log("登録結果:", postRes.status, await postRes.text());
  // 出力: 登録結果: 201 {"id":1,"title":"こころ","price":500}

  const after: Response = await app.request("/books");
  console.log("登録後:", after.status, await after.text());
  // 出力: 登録後: 200 {"items":[{"id":1,"title":"こころ","price":500}],"count":1}

  const one: Response = await app.request("/books/1");
  console.log("1件取得:", one.status, await one.text());
  // 出力: 1件取得: 200 {"id":1,"title":"こころ","price":500}
}

main();
```

---

## 第3章 最低限の入力チェックとエラー返却（400 / 404 / 500）

排他的な3択です（状況に合う HTTP ステータスコードを必ず返します）。

| 失敗の原因 | 返すステータス | Hono の書き方 |
|---|---|---|
| 呼び出し元の入力が不正（空文字・マイナス価格など） | `400` Bad Request | ハンドラ内で `return c.json({ error: "..." }, 400)` |
| 指定された URL や ID のデータが存在しない | `404` Not Found | ハンドラ内で `404` を返す／未定義 URL は `app.notFound(...)` |
| サーバー内部で予期しない例外が発生した | `500` Internal Server Error | `app.onError(function (err, c) { ... })` でまとめて受け止める |

```ts
import { Hono } from "hono";
import type { Context } from "hono";

const app: Hono = new Hono();

app.post("/books", async function (c: Context): Promise<Response> {
  const body: { title?: string; price?: number } = (await c.req.json()) as {
    title?: string;
    price?: number;
  };

  if (body.title === undefined || body.title.trim().length === 0) {
    return c.json({ error: "書名を入力してください。" }, 400);
  }
  if (body.price === undefined || body.price < 0) {
    return c.json({ error: "価格は0円以上にしてください。" }, 400);
  }

  return c.json({ title: body.title.trim(), price: body.price }, 201);
});

app.get("/boom", function (_c: Context): Response {
  throw new Error("内部障害テスト");
});

// 存在しない URL をまとめて 404 JSON にする
app.notFound(function (c: Context): Response {
  return c.json({ error: "指定された URL は存在しません。" }, 404);
});

// 予期しない例外をまとめて 500 JSON にする
app.onError(function (err: Error, c: Context): Response {
  console.error("サーバーエラー:", err.message);
  return c.json({ error: "サーバー内部でエラーが発生しました。" }, 500);
});

// 【使い方】400・404・500 の3パターンすべてを叩いて確認
async function main(): Promise<void> {
  const r400: Response = await app.request("/books", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title: "", price: -1 }),
  });
  console.log("400:", r400.status, await r400.text());
  // 出力: 400: 400 {"error":"書名を入力してください。"}

  const r404: Response = await app.request("/unknown-path");
  console.log("404:", r404.status, await r404.text());
  // 出力: 404: 404 {"error":"指定された URL は存在しません。"}

  const r500: Response = await app.request("/boom");
  console.log("500:", r500.status, await r500.text());
  // 出力: 500: 500 {"error":"サーバー内部でエラーが発生しました。"}
}

main();
```

---

## 第4章 ルートを機能別ファイルへ分ける（`app.route`）

エンドポイントが増えてきたら、機能ごとに小さな `new Hono()` を作り、親の `app.route("/プレフィックス", 子アプリ)` でつなぎます。

| やりたいこと | 使う部品 |
|---|---|
| `/books/...` の処理だけ別ファイルへ切り出す | 子側で `const booksRoute = new Hono()` を `export` し、親側で `app.route("/books", booksRoute)` |

```ts
import { Hono } from "hono";
import type { Context } from "hono";

// 【宣言】書籍機能だけの小アプリ（実際は src/books/routes.ts に分ける）
const booksRoute: Hono = new Hono();
booksRoute.get("/", function (c: Context): Response {
  return c.json({ items: ["坊っちゃん", "こころ"] }, 200);
});
booksRoute.get("/:id", function (c: Context): Response {
  return c.json({ id: c.req.param("id") }, 200);
});

// 【使い方】親アプリへ /books 配下としてぶら下げる
const app: Hono = new Hono();
app.route("/books", booksRoute);

async function main(): Promise<void> {
  const listRes: Response = await app.request("/books");
  console.log("GET /books:", listRes.status, await listRes.text());
  // 出力: GET /books: 200 {"items":["坊っちゃん","こころ"]}

  const itemRes: Response = await app.request("/books/10");
  console.log("GET /books/10:", itemRes.status, await itemRes.text());
  // 出力: GET /books/10: 200 {"id":"10"}
}

main();
```

---

## 第5章 白紙から API を作るときの4ステップ・チェックリスト

| ステップ | 自分に問いかけること | 最初に書く部品 |
|---|---|---|
| **① URL とメソッドを決める** | 取得・作成・更新・削除のどれか？ ID や検索語は必要か？ | `app.get` / `post` / `put` / `delete`（第1章） |
| **② 入出力 JSON の形を決める** | 何を受け取り、何を返すか？ | `interface`・`c.req.json()`・`c.json(..., status)`（第2章） |
| **③ 異常時の返し方を決める** | 入力ミス（400）・未存在（404）・想定外（500）をどう返すか？ | 入力チェック・`app.notFound`・`app.onError`（第3章） |
| **④ 機能ごとに分割する** | 1ファイルが長くなってきたか？ | `app.route("/機能名", 子Hono)`（第4章） |

---

## 次のステップ

Zod バリデーション・ミドルウェア・DB 接続を扱う **[② 発展編（`02-advanced.md`）](./02-advanced.md)** へ、他人の Hono コードの記号や省略記法を読みたいときは **[④ 読み方編（`04-reading.md`）](./04-reading.md)** へ進んでください。
