[← 言語一覧へ戻る](../README.md)

# Hono の教科書（1テーマ1ファイル）

> **「今やりたいこと」「今読めない1行」から 1 クリックで引ける Hono（Web API）教科書です。**
> - TypeScript 自体の基本が不安なときは [TypeScript 基礎編（`../typescript/basics/01-setup.md`）](../typescript/basics/01-setup.md) を先に参照してください。
> - **そのまま試せます**: すべてのコード例に `await app.request(...)` ＋ `console.log`（`// 出力: ...` 付き）を付けています。

---

## 全体の使い分け

| フォルダ / ファイル | 役割 | 開くタイミング |
|---|---|---|
| [`00-glossary.md`](./00-glossary.md) | **ことばの辞書** | 「HTTP メソッド」「ステータスコード」「ミドルウェア」「`Context`」等の意味がわからないとき |
| [`basics/`](./basics/01-setup.md) | **① 基礎編（5ファイル）** | **まず1人で動く Web API を作りたいとき**。省略なしの素直な書き方だけを学ぶ |
| [`advanced/`](./advanced/01-validation.md) | **② 発展編（5ファイル）** | **API を型安全・綺麗に整えたいとき**。Zod 検証・ミドルウェア・DB・Hono RPC |
| [`reading.md`](./reading.md) | **③ 読み方編（翻訳カード）** | **他人の Hono コードの1行が読めないとき**。特有の記号・暗黙ルールを3〜5行で日本語訳する |
| [`dev-standards.md`](./dev-standards.md) | **④ `dev-standards` 編（v6.0.0）** | **`elysion-ii/dev-standards`（v6.0.0）に沿った API 設計を見たいとき** |

---

## ① 基礎編（`basics/`）：まず動く API を作る

| # | ファイル | 学ぶこと |
|---|---|---|
| 01 | [`basics/01-setup.md`](./basics/01-setup.md) | Hono の仕組み・最小アプリ・`app.request` テスト呼び出し |
| 02 | [`basics/02-routing.md`](./basics/02-routing.md) | HTTP メソッド4択と URL からの値取得（`:id` vs `?page=1`） |
| 03 | [`basics/03-json-crud.md`](./basics/03-json-crud.md) | JSON を受け取って返す（登録・一覧・1件取得） |
| 04 | [`basics/04-errors.md`](./basics/04-errors.md) | 最低限の入力チェックとエラー返却（`400` / `404` / `500`） |
| 05 | [`basics/05-route-split.md`](./basics/05-route-split.md) | ルートを機能別ファイルへ分ける（`app.route`） |

---

## ② 発展編（`advanced/`）：型安全・綺麗に整える

| # | ファイル | 学ぶこと |
|---|---|---|
| 01 | [`advanced/01-validation.md`](./advanced/01-validation.md) | リクエスト検証を1行で型安全にする（`@hono/zod-validator`） |
| 02 | [`advanced/02-middleware.md`](./advanced/02-middleware.md) | 共通処理を全ルートへ差し込む（`app.use` と `await next()`） |
| 03 | [`advanced/03-context-types.md`](./advanced/03-context-types.md) | 環境変数・ログイン情報を型安全に渡す（`Bindings` と `Variables`） |
| 04 | [`advanced/04-error-handling.md`](./advanced/04-error-handling.md) | 業務エラーを投げて1箇所で受け止める（`HTTPException` と `app.onError`） |
| 05 | [`advanced/05-db-rpc.md`](./advanced/05-db-rpc.md) | パラメータ化 SQL とフロントとの型共有（Hono RPC `hc`） |
