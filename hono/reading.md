[← Hono 教科書の目次へ戻る](./README.md)

# Hono の教科書 ③ 読み方編（翻訳カード辞書）

> **このページの役割**: 他人の Hono コードに出てくる **特有の記号・暗黙ルール・短い書き方を 3〜5 行のカードで日本語に訳す辞書** です。
> - TypeScript 本体の文法は [TypeScript ③ 読み方編（`../typescript/reading.md`）](../typescript/reading.md) を参照してください。
> - 用語がわからないときは [ことばの辞書（`00-glossary.md`）](./00-glossary.md) を参照してください。

---

## 目次

- [第1章 Hono 固有の記号・見た目から引く](#第1章-hono-固有の記号見た目から引く)
- [第2章 ルートとミドルウェアの枠を左から読む](#第2章-ルートとミドルウェアの枠を左から読む)
- [第3章 書いてないのに勝手に決まるルール](#第3章-書いてないのに勝手に決まるルール)
- [第4章 省略記法の翻訳カード](#第4章-省略記法の翻訳カード)
- [第5章 省略が重なった1行のほどき方](#第5章-省略が重なった1行のほどき方)

---

## 第1章 Hono 固有の記号・見た目から引く

| 見た目 | 名前 | ひとことで言うと | 翻訳カード / 基礎 |
|---|---|---|---|
| `(c) => ...` | ルートハンドラ | 1回分の窓口 `c`（`Context`）を受け取り応答を返す関数 | [基礎 01](./basics/01-setup.md) |
| `(c, next) => ...` | ミドルウェア | `await next()` の前後で共通処理を行う関数 | [発展 02](./advanced/02-middleware.md) |
| `:id`（URL 内） | パスパラメータ | URL のその場所に入った文字へ名前を付けて取り出す印 | [基礎 02](./basics/02-routing.md) |
| `*`（URL 内） | ワイルドカード | その配下のすべての URL に一致させる | [発展 02](./advanced/02-middleware.md) |
| `new Hono<{ Bindings; Variables }>()` | 型付き Hono | `c.env` と `c.get` / `c.set` に型を付ける枠 | [発展 03](./advanced/03-context-types.md) |
| `typeof app` | ルート型抽出 | チェーンで繋いだ全ルートの型を `hc`（RPC）用に抜く | [4-2 チェーン記法](#4-2-new-honogetpost-チェーン記法) |
| `c.req.valid("json")` | 検証済み入力 | `zValidator` を通過したあとの型安全な入力値 | [4-5 `c.req.valid("json")`](#4-5-creqvalidjson) |

---

## 第2章 ルートとミドルウェアの枠を左から読む

```text
app.[① HTTPメソッド]("[② パス]", [③ 事前ミドルウェア...], [④ 最終ハンドラ(c) => 応答])
app.post            ("/books",   zValidator("json", schema),  async (c) => c.json(..., 201))
→ 「POST /books が来たら、まず schema で検証し、通ったら JSON を 201 で返す」
```

```text
app.use("[① 対象パス]", async (c, next) => {
  // [② 前処理] ルート本体が動く前に実行
  await next();
  // [③ 後処理] ルート本体が終わったあとに実行
});
```

---

## 第3章 書いてないのに勝手に決まるルール

| 書いていないこと | どう扱われるか | ひとこと理由 |
|---|---|---|
| `c.json(obj)` / `c.text(str)` の第2引数 | **ステータス `200`（成功）** が返る | `201` や `400` を返したいときだけ第2引数に書く |
| どのルートにも一致しない URL | **自動で `404`** が返る | 独自の 404 JSON を返すなら `app.notFound(...)` を書く |
| ルート内で未捕捉のエラーが発生 | **`app.onError` が動き、未登録なら `500`** | `HTTPException` も `app.onError` を通る |
| `app.use(handler)` の第1引数（パス） | **すべてのパス（`"*"`）に適用** される | 特定配下だけなら `app.use("/api/*", ...)` と書く |
| `app.route("/books", subApp)` | `subApp` 内の全ルート先頭に `/books` が付く | `subApp` 側の `/` は `/books` になる |
| ファイル末尾の `export default app` | **ランタイムが起動する入口** とみなされる | Bun / Cloudflare Workers 等が自動読み込みする |

---

## 第4章 省略記法の翻訳カード

| 見かけた短い書き方 | ひとこと訳 | カード |
|---|---|---|
| `app.get("/hi", (c) => c.json({ ok: true }))` | ステータス `200` を省略して JSON を返す | [4-1 `c.json` ステータス省略](#4-1-cjsonobj-ステータス省略) |
| `const app = new Hono().get(...).post(...);` | 1文につなげて全ルートの型を溜める | [4-2 チェーン記法](#4-2-new-honogetpost-チェーン記法) |
| `app.get("/a", mw1, mw2, handler)` | ルートの手前にミドルウェアを並べる | [4-3 ルート単位のミドルウェア渡し](#4-3-ルート単位のミドルウェア渡し) |
| `const { id } = c.req.param();` / `c.req.query()` | 引数なしで全部まとめて取る | [4-4 `param()` / `query()` 引数なし](#4-4-creqparam--creqquery-引数なし) |
| `const body = c.req.valid("json");` | `zValidator` 済みの値を取り出す | [4-5 `c.req.valid("json")`](#4-5-creqvalidjson) |
| `c.set("userId", id)` / `c.get("userId")` | 1リクエスト内で値を受け渡す | [4-6 `c.set` / `c.get`](#4-6-cset--cget) |
| `return c.body(null, 204);` | 本体なしの成功応答を返す | [4-7 `c.body(null, 204)`](#4-7-cbodynull-204) |
| `app.basePath("/api")` | 全ルートの先頭に共通パスを付ける | [4-8 `app.basePath`](#4-8-appbasepathapi) |

---

### 4-1. `c.json(obj)` ステータス省略
- **前提**: `c` は Hono の `Context`。
- **日本語で読むと**: 「`obj` を JSON にしてステータス `200` で返せ」。
- **省略しないと**: `return c.json({ ok: true }, 200);`

### 4-2. `new Hono().get(...).post(...)` チェーン記法
- **前提**: 複数ルートを `;` で切らずに `.` でつないでいる。
- **日本語で読むと**: 「ルートを追加し続け、最後に `typeof app` で全ルートの型を取り出せるようにせよ」。
- **省略しないと**: `const app = new Hono(); app.get(...); app.post(...);`（※バラバラに書くと `hc` 用の型が溜まらない）。

### 4-3. ルート単位のミドルウェア渡し
- **前提**: `app.get("/a", mw1, mw2, handler)` のように関数が複数並んでいる。
- **日本語で読むと**: 「`/a` へ来たら、まず `mw1` → 次に `mw2` → 最後に `handler` の順で実行せよ」。
- **省略しないと**: `app.use("/a", mw1); app.use("/a", mw2); app.get("/a", handler);`

### 4-4. `c.req.param()` / `c.req.query()` 引数なし
- **前提**: URL に `:id` や `?page=1` が含まれている。
- **日本語で読むと**: 「指定した1個ではなく、全パラメータ／全クエリをオブジェクトとしてまとめて取り出せ」。
- **省略しないと**: `const id: string = c.req.param("id");` / `const page: string | undefined = c.req.query("page");`

### 4-5. `c.req.valid("json")`
- **前提**: 同じルートの手前に `zValidator("json", schema)` が置かれている。
- **日本語で読むと**: 「`zValidator` の検査を通過した、型安全なリクエスト本体を取り出せ」。
- **注意**: `zValidator` を通っていないルートでは使えない。

### 4-6. `c.set` / `c.get`
- **前提**: `new Hono<{ Variables: { userId: string } }>()` のように `Variables` が定義されている。
- **日本語で読むと**: `c.set("userId", id)`＝「このリクエストの間だけ `userId` を預けよ」、`c.get("userId")`＝「預けた `userId` を取り出せ」。

### 4-7. `c.body(null, 204)`
- **前提**: `DELETE` 成功など、返す JSON がない処理。
- **日本語で読むと**: 「中身は空（`null`）で、ステータス `204`（成功・返却内容なし）を返せ」。

### 4-8. `app.basePath("/api")`
- **前提**: `/api/books` や `/api/users` のように共通の先頭パスを付けたいとき。
- **日本語で読むと**: 「このあとに登録するルートの先頭にすべて `/api` を自動付加した新しいインスタンスを作れ」。

---

## 第5章 省略が重なった1行のほどき方

```ts
app.post("/books", zValidator("json", schema), async (c) => c.json(c.req.valid("json"), 201));
```

1. **メソッドとパス**: `POST /books` へのリクエストを受け付ける。
2. **手前の引数**: `zValidator("json", schema)` が先に動き、不正な入力なら自動で `400` を返して止める。
3. **最終ハンドラ**: 検査済みの `c.req.valid("json")` を取り出し、ステータス `201` の JSON で返す。

---

## 次のステップ

- **動かしながら自分で書きたいとき** → [基礎編（`basics/`）](./basics/01-setup.md) ／ [発展編（`advanced/`）](./advanced/01-validation.md)
- **`elysion-ii/dev-standards`（v6.0.0）の規約を見たいとき** → [④ `dev-standards` 編（`dev-standards.md`）](./dev-standards.md)
