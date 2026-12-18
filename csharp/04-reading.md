[← C# 教科書の目次へ戻る](./README.md)

# C# アプリ作成の教科書 ④ 読み方編（記号・構文枠・暗黙ルール・省略記法の逆引き）

> **この教科書のゴール**: 他人が書いた C# のコードを見たときに、**記号の意味・宣言の枠組み・省略された暗黙ルール・省略記法を基礎編の形へ分解して自力で読めるようになること**。
>
> - **開くタイミング**: ①基礎編や②発展編の途中でも、**目の前のコードが読めないとき**にいつでも開いて構いません（順番に読み切る必要はありません）。
> - **コードの見方**: すべての確認コードは **宣言 → 作成 → 操作 → `Console.WriteLine`（`// 出力: ...` 付き）** を1セットにしています。

---

## 目次

- [第1章 記号・演算子からの逆引き表](#第1章-記号演算子からの逆引き表)
- [第2章 宣言の「枠（スロット）」分解図](#第2章-宣言の枠スロット分解図)
- [第3章 書かないとどうなるか（暗黙ルール・デフォルト一覧）](#第3章-書かないとどうなるか暗黙ルールデフォルト一覧)
- [第4章 省略記法 → 省略しない形（基礎編の形）逆引き表](#第4章-省略記法--省略しない形基礎編の形逆引き表)
- [第5章 複合1行の段階的分解トレース例](#第5章-複合1行の段階的分解トレース例)
- [第6章 ファイル・型をまたぐ追い方（interface → 実装 → DI → 呼び出し元）](#第6章-ファイル型をまたぐ追い方interface--実装--di--呼び出し元)

---

## 第1章 記号・演算子からの逆引き表

検索しづらい記号を見たときに引ける **見た目 → 名前 → 意味（記号別・独立した逆引き表）** です。

| 見た目 | 名前 | 何を表すか | 短い例 |
|---|---|---|---|
| `=>` | ラムダ演算子／式形式 | 左の引数で右の式を返す／メソッド本体を1式で書く | `x => x * 2` / `int Double(int x) => x * 2;` |
| `?`（型名の後ろ） | Nullable 型 | その型が `null` を取り得ることを表す | `string? name = null;` |
| `?.` | null 条件演算子 | 左辺が `null` なら後ろを呼ばず `null` を返す | `name?.Trim()` |
| `??` | null 合体演算子 | 左辺が `null` のときだけ右辺の値を使う | `name ?? "名無し"` |
| `??=` | null 合体代入 | 左辺が `null` のときだけ右辺を代入する | `name ??= "ゲスト";` |
| `? :` | 三項演算子 | 条件が `true` なら左、`false` なら右を返す | `isOk ? "OK" : "NG"` |
| `<T>` | 型引数（ジェネリクス） | 扱うデータ型をあとから差し込める枠 | `List<Book>` / `Task<string>` |
| `_` | 破棄（ディスカード） | 受け取らない値や `switch` 式の「その他すべて」 | `var (_, err) = Check();` / `_ => "不明"` |
| `!`（式の後ろ） | null 免除演算子 | 「ここは `null` ではない」とコンパイラへ伝える | `user!.Name` |
| `$""` | 文字列補間 | `{ }` の中に変数や式を直接埋め込む文字列 | `$"合計: {total}円"` |
| `@""` | 逐語的文字列 | `\` をエスケープせずそのまま文字として扱う | `@"C:\data\book.txt"` |
| `"""` | 生文字列リテラル | 改行や `"` をそのまま書ける複数行文字列 | `"""{ "id": 1 }"""` |
| `^1` | 末尾からのインデックス | 末尾から数えた位置（`^1` は最後の要素） | `items[^1]` |
| `..` | 範囲演算子（レンジ） | 配列やリストの切り出し／スプレッド展開 | `items[1..3]` / `[.. listA, "追加"]` |
| `[]` | コレクション式 | `List<T>` や配列の初期値を簡潔に書く | `List<string> a = ["A", "B"];` |
| `::` | エイリアス修飾子 | 名前空間エイリアスや `global::` を明示する | `global::System.Console` |
| `is` / `is not` | パターンマッチ／型判定 | 型の一致判定（変数束縛も可）や `null` 判定 | `if (obj is Book b)` / `if (x is not null)` |
| `:` | コロン（文脈で4役） | ①継承・実装、②基底コンストラクタ呼び出し、③名前付き引数、④`case` ラベル | `class A : IB` / `: base(x)` / `ct: token` / `case 1:` |

---

## 第2章 宣言の「枠（スロット）」分解図

C# の宣言は、**決まった順番の「枠（スロット）」** にキーワードを並べて書きます。読むときは左から枠ごとに区切ると意味が取れます。

### 2-1. メソッド宣言の枠

```text
[① 修飾子（組み合わせ可）]   [② 戻り値の型（1つ必須）]   メソッド名(引数)
  internal static              string                     FormatLabel(User user)
  public   async               Task<DateTime>             NowAsync(CancellationToken ct = default)
```

以下の表は **メソッド宣言の各枠に入るキーワード一覧（枠内での排他／組み合わせ可否を明記）** です。

| 枠 | 役割 | 組み合わせルール | 代表的なキーワードと意味 |
|---|---|---|---|
| **①-A 公開範囲** | どこから呼べるか | **排他（4択から最大1つ）** | `public`（どこからでも）／`internal`（同じプロジェクト内のみ）／`private`（このクラス内のみ）／`protected`（このクラスと子クラスのみ） |
| **①-B 動作・継承** | 動き方・上書き可否 | 公開範囲と組み合わせ可 | `static`（`new` 不要で呼ぶ）／`async`（中で `await` を使う）／`virtual`（子で上書き許可）／`override`（親を上書き）／`abstract`（実装なし・子に強制）／`sealed`（上書き禁止） |
| **② 戻り値の型（同期）** | すぐ返す結果の型 | **必須で1つ選ぶ**（非同期と排他） | `void`（返さない）／`string`・`int`・`bool`・`Book`（単一値）／`List<T>`・`IReadOnlyList<T>`・`T[]`（複数件） |
| **② 戻り値の型（非同期）** | 完了後に返す結果の型 | **必須で1つ選ぶ**（同期と排他） | `Task`（値は返さないが完了を待てる）／`Task<T>`（完了後に `T` 型を1つ返す） |

- **読み方のコツ**: 同期メソッド（メモリ内の計算・文字列加工）には `async` も `Task` も付きません。`async` が付いていたら必ず戻り値は `Task` または `Task<T>`（WPF 等のイベントハンドラのみ例外で `async void`）です。

### 2-2. 型宣言（`class` / `record` / `interface`）とメンバー宣言の枠

```text
[① 公開範囲]   [② 継承制御]   [③ 型の種類]   型名   [: 親クラス, インターフェース]
  public         sealed         class          BookRepository : IBookRepository
  internal                      record         User(string Name, bool IsActive);
  internal                      interface      IServerClock
```

```text
[① 公開範囲]   [② 変更制御]   型名       名前     [アクセサ / 初期値]
  private        readonly       IBookRepo  _repo;
  public         required       string     Title    { get; init; }
```

| 対象 | 枠に入るキーワード | 組み合わせルール | 意味 |
|---|---|---|---|
| **型の種類** | `class` / `record` / `struct` / `interface` / `enum` | **排他（1つ必須）** | 通常のクラス／値比較付きの不変向き型／値型／契約（仕様書）／列挙 |
| **クラスの継承制御** | `sealed` / `abstract` / `static` | **排他（最大1つ）** | 継承禁止／インスタンス化不可（親専用）／全メンバー `static` 専用 |
| **フィールドの変更制御** | `readonly` / `const` | **排他（最大1つ）** | コンストラクタ以降書き換え禁止／コンパイル時定数 |
| **プロパティのアクセサ** | `get;` / `set;` / `init;` | `get;` 必須＋`set;` か `init;` は **排他** | 読み取り／いつでも書き換え／生成時（`new`）だけ設定可 |
| **プロパティの必須指定** | `required` | アクセサと組み合わせ可 | オブジェクト初期化子 `{ Title = ... }` での指定をコンパイル時に強制 |

---

## 第3章 書かないとどうなるか（暗黙ルール・デフォルト一覧）

コードに書かれていない部分でつまずかないための **省略時の既定動作（項目別の独立一覧）** です。

| 省略した場所 | 書かないとどうなるか | 注意点・理由 |
|---|---|---|
| クラス内のメソッド・フィールドの公開範囲 | **`private`** になる | 同じクラスの外からは読めない |
| プロジェクト直下の `class` / `interface` / `record` の公開範囲 | **`internal`** になる | 同じプロジェクト内からは見えるが、別プロジェクトからは見えない |
| `interface` 内のメソッド・プロパティの公開範囲 | **`public`** になる | クラス内と逆。`interface` の中身は外向けの仕様書だから |
| `interface` 内のメソッドの `async` | **書けない（書く必要がない）** | 処理本体 `{ }` がないため。実装側で `await` を使うときだけ `async` を付ける |
| クラスのコンストラクタを1つも書かない | **引数なしの空コンストラクタ** が自動生成される | 引数付きコンストラクタを1つでも書くと自動生成されなくなる |
| メソッドの引数に `= 値` がある | **呼び出し側で引数を省略できる**（既定値が使われる） | 例：`CancellationToken ct = default` は省略すると `CancellationToken.None` になる |
| `.csproj` で `<ImplicitUsings>enable</ImplicitUsings>` が有効 | **`System` や `System.Collections.Generic` 等の `using` が自動補完される** | ファイル先頭に `using System;` がなくても `Console` や `List<T>` が使える理由 |
| クラスの `sealed` を省略 | **継承可能** になる | 意図しない継承を止めるには明示的に `sealed` を書く |
| フィールドの `readonly` を省略 | **メソッド内からいつでも再代入できる** | 依存オブジェクト（`_repo` 等）には通常 `readonly` を付ける |

---

## 第4章 省略記法 → 省略しない形（基礎編の形）逆引き表

新しい C# のコードが読みにくい一番の原因は「省略記法」です。以下の表で **省略形を見たら基礎編のフル表記に頭の中で戻せる** ようにします（表記別の対応表）。

| 省略した書き方 | 省略しない形（基礎編の形） | 動作上の注意点（完全に同じでない点） |
|---|---|---|
| `var list = new List<Book>();` | `List<Book> list = new List<Book>();` | 同じ。右辺から型をコンパイラが決めて固定する |
| `List<Book> list = new();` | `List<Book> list = new List<Book>();` | 同じ（左辺の型から右辺の型名を省く） |
| `List<Book> list = [];` | `List<Book> list = new List<Book>();` | 同じ（空のコレクション式） |
| `List<string> a = ["A", "B"];` | `List<string> a = new List<string> { "A", "B" };` | 同じ（要素入りのコレクション式） |
| `First(names)` | `First<string>(names)` | 同じ。引数に型 `T` が出る場合だけ `<string>` を省略可 |
| `int Double(int x) => x * 2;` | `int Double(int x) { return x * 2; }` | 同じ（1行の式形式メソッド） |
| `x => x.Price >= 500` | `delegate(Book x) { return x.Price >= 500; }` | 同じ（名前のない小さな関数＝ラムダ式） |
| `(_, _) => Console.WriteLine("押下");` | `delegate(object? s, EventArgs e) { ... }` | ラムダの破棄引数（使わない引数を `_` で捨てる） |
| `string s = $"価格: {price}円";` | `string s = "価格: " + price + "円";` | 同じ（文字列補間） |
| `isOk ? "OK" : "NG"` | `if (isOk) { ... "OK"; } else { ... "NG"; }` | 三項演算子（値を返す式としてその場に書ける） |
| `name?.Trim()` | `name == null ? null : name.Trim()` | **違い**: `?.` は `name` を1回しか評価しない |
| `name ?? "未設定"` | `name != null ? name : "未設定"` | **違い**: `??` は `name` を1回しか評価しない |
| `name ??= "未設定";` | `if (name == null) { name = "未設定"; }` | 同じ（`null` のときだけ代入） |
| `if (x is null)` / `is not null` | `if (x == null)` / `x != null` | **違い**: `is null` は独自に上書きされた `==` 演算子の影響を受けない |
| `if (obj is Book b)` | `if (obj is Book) { Book b = (Book)obj; ... }` | 型チェックと型変換・変数宣言を1つにまとめた型パターン |
| `int.TryParse(s, out int n)` | `int n; if (int.TryParse(s, out n))` | `out` 変数のインライン宣言（`out var n` も同じ） |
| `new Book { Title = "A", Price = 500 }` | `Book b = new Book(); b.Title = "A"; b.Price = 500;` | オブジェクト初期化子（生成とプロパティ設定をまとめる） |
| `string label = n switch { 1 => "一", _ => "他" };` | `switch (n) { case 1: label = "一"; break; ... }` | `switch` 式は値をそのまま返せる（`_` は `default`） |
| `record Book(string Title, int Price);` | プロパティ＋コンストラクタ＋値比較＋`with`＋`ToString` を持つ型 | **違い**: 値による `==` 比較や `with` 式も自動生成される |
| `Book b2 = b1 with { Price = 600 };` | `Book b2 = new Book(b1.Title, 600);` | 非破壊コピー（指定したプロパティだけ差し替えて新しい `record` を作る） |
| `class Box(int size)` | `class Box { public Box(int size) { ... } }` | プライマリコンストラクタ（引数をクラス全体で使える） |
| `var (book, errors) = Validate(...);` | `var r = Validate(...); var book = r.Book; var errors = r.Errors;` | タプル分解。要らない値は `_` で捨てられる（`var (_, errors) = ...;`） |
| `void Run(CancellationToken ct = default)` | `void Run(CancellationToken ct)`（呼び出し時に毎回渡す） | デフォルト引数（省略すると型の既定値が入る） |
| `Run(ct: token)` | `Run(token)` | 名前付き引数（どの引数に渡すか名前で明示。順番変更も可） |
| `items[^1]` / `items[1..3]` | `items[items.Count - 1]` / 1番目から2個切り出し | 末尾からのインデックス（`^1`）と範囲（`..`、右端は含まない） |
| `@"C:\a\b"` / `"""複数行"""` | `"C:\\a\\b"` / `"1行目\n2行目"` | 逐語的文字列（`\` そのまま）と生文字列リテラル |
| `namespace MyApp;` | `namespace MyApp { ...ファイル全体... }` | 同じ（ファイルスコープ `namespace`。字下げが1段減る） |
| `Console.WriteLine("Hi");`（先頭に直書き） | `class Program { static void Main(string[] args) { ... } }` | 同じ（トップレベルステートメント。1プロジェクト1ファイルだけ） |
| `using StreamWriter w = new(path);` | `using (StreamWriter w = new StreamWriter(path)) { ... }` | **違い**: `{ }` で囲まない代わりに、今いるブロック `{ }` の末尾で自動解放される |
| `Task.FromResult(value)` / `Task.CompletedTask` | `async` メソッド内で `return value;` だけ行う | `await` せずに完了済みの `Task<T>` / `Task` を返す（主にダミー実装） |

### 4-1. よく迷う省略記法の「宣言＋使い方＋出力」確認集

#### ① `?.`（null 条件）と `??`（null 合体）

```csharp
using System;

// 【使い方】null のときと値があるときの両方を比べる
string? nickname = null;
string display1 = nickname?.Trim() ?? "名無し";
Console.WriteLine("nullのとき: " + display1);
// 出力: nullのとき: 名無し

nickname = "  たろう  ";
string display2 = nickname?.Trim() ?? "名無し";
Console.WriteLine("値があるとき: " + display2);
// 出力: 値があるとき: たろう

nickname = null;
nickname ??= "ゲスト"; // null のときだけ代入
Console.WriteLine("??= の後: " + nickname);
// 出力: ??= の後: ゲスト
```

#### ② ジェネリックメソッドの `<T>` 省略できる条件

```csharp
using System;
using System.Collections.Generic;

// 【宣言】引数に T が出てくるメソッド
public static class ListHelper
{
    public static T FirstItem<T>(List<T> items)
    {
        return items[0];
    }
}

// 【使い方】省略しない形と省略した形（どちらも同じ結果になる）
List<string> names = ["坊っちゃん", "こころ"];

string full = ListHelper.FirstItem<string>(names); // 省略しない形
string omitted = ListHelper.FirstItem(names);      // 引数 names の型から T=string が決まるので省略可

Console.WriteLine($"省略なし={full} / 省略あり={omitted}");
// 出力: 省略なし=坊っちゃん / 省略あり=坊っちゃん
```

#### ③ `switch` 式と破棄 `_`

```csharp
using System;

// 【宣言】enum から日本語表示名を返す switch 式
public static class StatusLabel
{
    public static string ToJapanese(int code) => code switch
    {
        0 => "未読",
        1 => "読書中",
        2 => "読了",
        _ => "不明" // _ は「その他すべて（default）」
    };
}

// 【使い方】各コードを渡して結果を見る
Console.WriteLine("0 → " + StatusLabel.ToJapanese(0));
Console.WriteLine("2 → " + StatusLabel.ToJapanese(2));
Console.WriteLine("9 → " + StatusLabel.ToJapanese(9));
// 出力:
// 0 → 未読
// 2 → 読了
// 9 → 不明
```

#### ④ `out var`（インライン宣言）と `is Type 変数`（型パターン）

```csharp
using System;

// 【宣言・使い方】数値変換と型判定を同時に行う
string raw = "1200";
if (int.TryParse(raw, out int price))
{
    Console.WriteLine($"変換成功: {price}円");
}
// 出力: 変換成功: 1200円

object boxed = "テスト文字列";
if (boxed is string text)
{
    Console.WriteLine($"文字列の長さ: {text.Length}");
}
// 出力: 文字列の長さ: 6
```

---

## 第5章 複合1行の段階的分解トレース例

実務のコードでは、複数の省略記法が1行に重なります。以下の **順分解手順（ステップ順）** で、省略のない形へ1つずつ戻して読みます。

### 例1：式形式メソッド `=>` ＋ 三項演算子 `? :` ＋ 文字列補間 `$""`

```csharp
// 元の1行（実務でよく見る省略形）
internal static string UserLabel(User user) => user.IsActive ? user.Name : $"{user.Name}（無効）";
```

| ステップ | 何を戻すか | 展開後の形 |
|---|---|---|
| **Step 1** | 枠を切る | 修飾子 `internal static` ＋ 戻り値 `string` ＋ メソッド名 `UserLabel(User user)` |
| **Step 2** | `=>` を `{ return ...; }` に戻す | `internal static string UserLabel(User user) { return user.IsActive ? user.Name : $"{user.Name}（無効）"; }` |
| **Step 3** | `? :` を `if / else` に戻す | `if (user.IsActive) { return user.Name; } else { return $"{user.Name}（無効）"; }` |
| **Step 4** | `$""` を `+` 結合に戻す | `return user.Name + "（無効）";` |

```csharp
using System;

public sealed record User(string Name, bool IsActive);

public static class UserDisplay
{
    internal static string UserLabel(User user) => user.IsActive ? user.Name : $"{user.Name}（無効）";

    internal static string UserLabelExpanded(User user)
    {
        if (user.IsActive)
        {
            return user.Name;
        }
        return user.Name + "（無効）";
    }
}

User inactive = new User("山田太郎", false);
Console.WriteLine("省略形: " + UserDisplay.UserLabel(inactive));
Console.WriteLine("展開形: " + UserDisplay.UserLabelExpanded(inactive));
// 出力:
// 省略形: 山田太郎（無効）
// 展開形: 山田太郎（無効）
```

### 例2：LINQ ＋ ラムダ `=>` ＋ コレクション式 `[]` ＋ スプレッド `..`

```csharp
// 元の1行
List<string> titles = [.. books.Where(b => b.Price >= 500).Select(b => b.Title)];
```

| ステップ | 何を戻すか | 意味 |
|---|---|---|
| **Step 1** | `Where(b => b.Price >= 500)` | `books` から `Price >= 500` の要素だけを絞り込む |
| **Step 2** | `.Select(b => b.Title)` | 絞り込んだ各 `b` から `Title`（`string`）だけを取り出す |
| **Step 3** | `[.. ...]` | 取り出した結果を新しい `List<string>` に詰める（基礎編の `foreach` + `if` + `Add` と同じ） |

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

public sealed record BookItem(string Title, int Price);

List<BookItem> books = [new BookItem("吾輩は猫である", 400), new BookItem("こころ", 550)];
List<string> titles = [.. books.Where(b => b.Price >= 500).Select(b => b.Title)];

Console.WriteLine("抽出件数: " + titles.Count + " / 先頭: " + titles[0]);
// 出力: 抽出件数: 1 / 先頭: こころ
```

---

## 第6章 ファイル・型をまたぐ追い方（interface → 実装 → DI → 呼び出し元）

複数のファイルに分かれた設計を読むときは、**「① 契約（`interface`）→ ② 実装（`class`）→ ③ 受け取り側（コンストラクタ注入）→ ④ 組み立てと実行」** の順に追います（順に実行する読み方手順）。

| 順番 | 見る場所 | 何を確かめるか |
|---|---|---|
| **1** | `interface` 定義 | 「何ができる部品か（メソッド名・引数・戻り値が同期 `T` か非同期 `Task<T>` か）」だけを見る |
| **2** | 実装クラス（`: I...`） | 実際にどう動かすか（本番用の DB / ファイル実装と、テスト用のダミー実装 `Task.FromResult` 等） |
| **3** | 使う側のクラス（コンストラクタ引数） | `private readonly I... _field;` で受け取り、メソッド内でいつ呼んでいるか（`await` の有無） |
| **4** | 起動場所（`Program.cs` 等） | どの実装を `new` して渡しているか（本番実装かテスト用ダミーか） |

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

// 1. 【契約（interface）】アクセス修飾子は省略で自動 public。interface に async は書けない
internal interface ITaxCalculator
{
    int CalcIncludedTax(int basePrice); // 同期：メモリ計算のみ
}

internal interface IServerClock
{
    Task<DateTime> NowAsync(CancellationToken ct = default); // 非同期：外部へ問い合わせ
}

// 2. 【実装クラス】interface の実装メソッドには public が必須
internal sealed class StandardTaxCalculator : ITaxCalculator
{
    public int CalcIncludedTax(int basePrice)
    {
        return (int)(basePrice * 1.1m);
    }
}

internal sealed class FakeClock : IServerClock
{
    private readonly DateTime _fixedTime;
    public FakeClock(DateTime fixedTime) => _fixedTime = fixedTime;

    public Task<DateTime> NowAsync(CancellationToken ct = default)
    {
        // 通信せず固定値を即座に返すダミー実装（await しないので async も不要）
        return Task.FromResult(_fixedTime);
    }
}

// 3. 【使う側（DI）】interface をコンストラクタで受け取り、必要なときだけ await する
internal sealed class BillingService
{
    private readonly ITaxCalculator _calculator;
    private readonly IServerClock _clock;

    public BillingService(ITaxCalculator calculator, IServerClock clock)
    {
        _calculator = calculator;
        _clock = clock;
    }

    public async Task<string> CreateSummaryAsync(int basePrice, CancellationToken ct = default)
    {
        DateTime now = await _clock.NowAsync(ct); // 非同期なので await で取り出す
        int total = _calculator.CalcIncludedTax(basePrice); // 同期なのでそのまま呼ぶ
        return $"{now:yyyyMM} 税込: {total}円";
    }
}

// 4. 【組み立て・実行】
BillingService service = new BillingService(
    new StandardTaxCalculator(),
    new FakeClock(new DateTime(2026, 4, 1)));

string summary = await service.CreateSummaryAsync(1000);
Console.WriteLine(summary);
// 出力: 202604 税込: 1100円
```

---

## 次のステップ（4冊の使い分け）

- **明示的な最小構成で書いてみたいとき** → [① 基礎編（`01-basics.md`）](./01-basics.md)
- **動くコードを綺麗に直したいとき** → [② 発展編（`02-advanced.md`）](./02-advanced.md)
- **`elysion-ii/dev-standards` 準拠の設計を見たいとき** → [③ `dev-standards` 編（`03-dev-standards.md`）](./03-dev-standards.md)
