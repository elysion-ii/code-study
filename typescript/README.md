[← 言語一覧へ戻る](../README.md)

# TypeScript の教科書（1テーマ1ファイル）

> **「今やりたいこと」「今読めない1行」から 1 クリックで引ける TypeScript 教科書です。**
> - **暗記は不要です**: わからないことばや記号が出たときだけ開いてください。
> - **そのまま動きます**: `basics/` と `advanced/` のコード例は、宣言 → 作成 → 操作 → `console.log`（`// 出力: ...` 付き）で動きを確かめられます。

---

## 全体の使い分け

| フォルダ / ファイル | 役割 | 開くタイミング |
|---|---|---|
| [`00-glossary.md`](./00-glossary.md) | **ことばの辞書** | 「型」「`undefined`」「ユニオン型」「`Promise`」などの用語がわからないとき |
| [`basics/`](./basics/01-setup.md) | **① 基礎編（8ファイル）** | **まず1人で動く TypeScript を書きたいとき**。省略なしの素直な書き方だけを1テーマずつ学ぶ |
| [`advanced/`](./advanced/01-immutability.md) | **② 発展編（6ファイル）** | **動くコードを壊れにくく・綺麗に整えたいとき**。不変設計・配列メソッド・Zod・`AbortSignal` 等 |
| [`reading.md`](./reading.md) | **③ 読み方編（翻訳カード）** | **他人のコードの1行が読めないとき**。記号・暗黙ルール・短い書き方を3〜5行で日本語に翻訳する |
| [`dev-standards.md`](./dev-standards.md) | **④ `dev-standards` 編（v6.0.0）** | **`elysion-ii/dev-standards`（v6.0.0）の共有ルールに沿った書き方を見たいとき** |

---

## ① 基礎編（`basics/`）：まず動くものを作る

| # | ファイル | 学ぶこと |
|---|---|---|
| 01 | [`basics/01-setup.md`](./basics/01-setup.md) | TypeScript・Node.js・`tsconfig.json` の仕組みと実行手順 |
| 02 | [`basics/02-values-types.md`](./basics/02-values-types.md) | `const` / `let`・値・型（文字・数値・真偽） |
| 03 | [`basics/03-null.md`](./basics/03-null.md) | 「値がない（`null` / `undefined`）」の安全な扱い方 |
| 04 | [`basics/04-branch-loop.md`](./basics/04-branch-loop.md) | 条件分岐（`if` / `switch`）とくり返し（`for...of` / `for` / `while`） |
| 05 | [`basics/05-collections.md`](./basics/05-collections.md) | 複数の値をまとめる（配列 `T[]`・`Map`・`Set`） |
| 06 | [`basics/06-objects-types.md`](./basics/06-objects-types.md) | `interface`・オブジェクト・選択肢の型（`type`）・`class` |
| 07 | [`basics/07-functions.md`](./basics/07-functions.md) | 関数の枠（`export`・`async`・`<T>`・戻り値）とファイル分割 |
| 08 | [`basics/08-async-fetch.md`](./basics/08-async-fetch.md) | 同期 vs 非同期（`Promise` / `async` / `await`）・JSON・`fetch`・`try / catch` |

---

## ② 発展編（`advanced/`）：壊れにくく綺麗に整える

| # | ファイル | 学ぶこと |
|---|---|---|
| 01 | [`advanced/01-immutability.md`](./advanced/01-immutability.md) | 書き換えを防ぐ（`readonly`・`ReadonlyArray`・`as const`・浅いコピーの注意） |
| 02 | [`advanced/02-array-methods.md`](./advanced/02-array-methods.md) | 絞り込み・変換・集計を短く書く（`filter`・`map`・`find`・`reduce`） |
| 03 | [`advanced/03-error-design.md`](./advanced/03-error-design.md) | 失敗の伝え方を使い分ける（`Result` 型 vs 例外） |
| 04 | [`advanced/04-validation-zod.md`](./advanced/04-validation-zod.md) | 外部入力を実行時にも型安全に検証する（Zod） |
| 05 | [`advanced/05-di-cancellation.md`](./advanced/05-di-cancellation.md) | テストでの部品差し替えと非同期の途中キャンセル（`AbortController`） |
| 06 | [`advanced/06-generics-utility.md`](./advanced/06-generics-utility.md) | 型の再利用と変形（`<T>`・`Pick`・`Omit`・`Partial`・`Record`・`keyof`） |
