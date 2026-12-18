[← 言語一覧へ戻る](../README.md)

# C# アプリ作成の教科書（1テーマ1ファイル）

> **「今やりたいこと」「今読めない1行」から 1 クリックで引ける C# 教科書です。**
> - **暗記は不要です**: わからないことばや記号が出たときだけ開いてください。
> - **そのまま動きます**: `basics/` と `advanced/` のコード例は、`Program.cs` に貼って `dotnet run` するとそのまま動き、`// 出力: ...` で結果を確かめられます。

---

## 全体の使い分け

| フォルダ / ファイル | 役割 | 開くタイミング |
|---|---|---|
| [`00-glossary.md`](./00-glossary.md) | **ことばの辞書** | 「型」「引数」「インスタンス」「DI」などの用語がわからないとき |
| [`basics/`](./basics/01-setup.md) | **① 基礎編（12ファイル）** | **まず1人で動くアプリを作りたいとき**。省略なしの素直な書き方だけを1テーマずつ学ぶ |
| [`advanced/`](./advanced/01-immutability.md) | **② 発展編（7ファイル）** | **動くコードを壊れにくく・綺麗に整えたいとき**。書き換え防止・DI・MVVM・SQLite など |
| [`reading.md`](./reading.md) | **③ 読み方編（翻訳カード）** | **他人のコードの1行が読めないとき**。記号・暗黙ルール・短い書き方を3〜5行で日本語に翻訳する |
| [`dev-standards.md`](./dev-standards.md) | **④ `dev-standards` 編（v6.0.0）** | **`elysion-ii/dev-standards`（v6.0.0）のルールに沿った書き方を見たいとき** |

---

## ① 基礎編（`basics/`）：まず動くものを作る

| # | ファイル | 学ぶこと |
|---|---|---|
| 01 | [`basics/01-setup.md`](./basics/01-setup.md) | プロジェクトを作って動かす（`dotnet run`・`Program.cs` の基本の枠） |
| 02 | [`basics/02-values-types.md`](./basics/02-values-types.md) | 値・変数・型（文字・整数・お金・真偽・日付） |
| 03 | [`basics/03-null.md`](./basics/03-null.md) | 「値が入っていない（`null`）」の安全な扱い方 |
| 04 | [`basics/04-branch-loop.md`](./basics/04-branch-loop.md) | 条件で分ける（`if` / `switch`）とくり返す（`foreach` / `for` / `while`） |
| 05 | [`basics/05-collections.md`](./basics/05-collections.md) | 複数の値をまとめる（`List<T>`・`Dictionary`・`HashSet`・配列） |
| 06 | [`basics/06-methods.md`](./basics/06-methods.md) | メソッドの読み方・作り方（左からの枠・`static`・戻り値・引数） |
| 07 | [`basics/07-classes.md`](./basics/07-classes.md) | `class`（設計図）・`new`（実物）・公開範囲（`public` / `private` 等） |
| 08 | [`basics/08-interfaces.md`](./basics/08-interfaces.md) | `interface`（外向けの約束）の定義・実装・差し替え |
| 09 | [`basics/09-async-task.md`](./basics/09-async-task.md) | 同期処理と非同期処理（`Task` / `async` / `await`）の使い分け |
| 10 | [`basics/10-errors-files.md`](./basics/10-errors-files.md) | 入力変換・`try / catch`・`using`・ファイルと JSON の読み書き |
| 11 | [`basics/11-linq-record.md`](./basics/11-linq-record.md) | 固定選択肢（`enum`）・値で比べる型（`record`）・よく使う LINQ（`Where` / `Select` / `Sum`） |
| 12 | [`basics/12-wpf-basics.md`](./basics/12-wpf-basics.md) | 画面付きアプリ（WPF）の最小構成 |

---

## ② 発展編（`advanced/`）：壊れにくく綺麗に整える

| # | ファイル | 学ぶこと |
|---|---|---|
| 01 | [`advanced/01-immutability.md`](./advanced/01-immutability.md) | 書き換えを防ぐ（`readonly`・`init`・`required`・`with`・`IReadOnlyList<T>`） |
| 02 | [`advanced/02-error-design.md`](./advanced/02-error-design.md) | 失敗の伝え方を使い分ける（戻り値 `Result` 型 vs 例外・検査前後の型分け） |
| 03 | [`advanced/03-di-testing.md`](./advanced/03-di-testing.md) | テストで部品を差し替える（DI・非同期 `interface`・`Task.FromResult`・`TimeProvider`） |
| 04 | [`advanced/04-mvvm.md`](./advanced/04-mvvm.md) | WPF の画面とロジックを分ける（MVVM の最小形） |
| 05 | [`advanced/05-cancellation.md`](./advanced/05-cancellation.md) | 待ち処理の途中キャンセル（`CancellationToken`） |
| 06 | [`advanced/06-sqlite.md`](./advanced/06-sqlite.md) | SQLite のパラメータ化クエリとトランザクション |
| 07 | [`advanced/07-structure.md`](./advanced/07-structure.md) | 機能単位フォルダ分割・名前空間・`internal`・`sealed`・`InternalsVisibleTo` |
