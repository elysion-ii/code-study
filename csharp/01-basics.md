# C# アプリ作成の教科書 ① 基礎編（省略なしの最小構成）

> **この教科書のゴール**: 最初から綺麗に書けなくても、**1人で動く C# アプリ（コンソール → WPF）を白紙から作れるようになる**こと。
>
> - **書き方をそろえています**: 省略記法（`var`・`new()`・`[]`・`=>`・LINQ・トップレベルステートメント）は使いません。まずは「省略なしの素直な形」だけで書けるようにします。
> - **引き方**: 「今やりたいこと」から目次や表を引き、コードブロックをそのまま `Program.cs`（または WPF の XAML / `.xaml.cs`）に貼って動かしてみてください。
> - **コードの見方**: すべてのコンソール例は **宣言 → 作成 → 操作 → `Console.WriteLine` で結果確認（`// 出力: ...` 付き）** までを1セットにしています。

---

## 目次（やりたいことから引く）

- [第0章 最初の1歩（空のコンソールアプリを動かす骨組み）](#第0章-最初の1歩空のコンソールアプリを動かす骨組み)
- [第1章 値を入れる・分ける・くり返す](#第1章-値を入れる分けるくり返す)
- [第2章 データをまとめる・溜める・探す（入れ物逆引き）](#第2章-データをまとめる溜める探す入れ物逆引き)
- [第3章 処理を部品に分ける（メソッドとクラス）](#第3章-処理を部品に分けるメソッドとクラス)
- [第4章 外とやり取りする（入力・ファイル・JSON保存・最低限のエラー対処）](#第4章-外とやり取りする入力ファイルjson保存最低限のエラー対処)
- [第5章 画面付きアプリ（WPF）へつなぐ](#第5章-画面付きアプリwpfへつなぐ)
- [第6章 白紙から作るときの4ステップ・チェックリスト](#第6章-白紙から作るときの4ステップチェックリスト)

---

## 第0章 最初の1歩（空のコンソールアプリを動かす骨組み）

### 0-1. プロジェクトを作って動かす最小手順

| やりたいこと | 実行するコマンド |
|---|---|
| 新しいコンソールアプリを作る | `dotnet new console -n MyApp` |
| フォルダへ移動して実行する | `cd MyApp` のあとに `dotnet run` |

### 0-2. `Program.cs` の省略しない基本の骨組み

新しくプロジェクトを作ると1行だけの省略形（トップレベルステートメント）が生成されますが、基礎編では **どこに何を書いてよいか迷わない省略なしの骨組み** に書き換えて使います。

```csharp
using System;                      // Console など基本の部品を使う宣言
using System.Collections.Generic;  // List・Dictionary・HashSet を使う宣言

namespace MyApp                    // このアプリの名前空間（入れ物の名前）
{
    public class Program           // 起動の入口を持つクラス
    {
        public static void Main(string[] args)
        {
            // ここに書いた処理が上から順番に動く
            Console.WriteLine("アプリを起動しました。");
            // 出力: アプリを起動しました。
        }
    }
}
```

- **この教科書のコードを試す場所**:
  - クラスや `enum` の【宣言】は `namespace MyApp { ... }` の中（`Program` クラスの下）に置きます。
  - 【使い方】は `Main` メソッドの `{ ... }` の中に貼って `dotnet run` で動かします。

### 0-3. C# と .NET の仕組み（プロジェクト・ソリューション・ファイル追加）

`dotnet new console -n MyApp` を実行すると、`Program.cs` だけでなく `MyApp.csproj` も作られます。最初に全体像だけ押さえておくと迷いません。

| 言葉 | 正体（ひとことで） | 役割 |
|---|---|---|
| **C#** | プログラミング言語 | `class` や `if` などコードの書き方 |
| **.NET** | 動かす土台と道具箱の全部 | `dotnet` コマンド、ビルド仕組み、標準ライブラリ（`List`・`File`・`JsonSerializer` 等）、WPF |
| **プロジェクト（`.csproj`）** | **1つの成果物（`.exe` や `.dll`）の単位** | このフォルダ配下の `.cs` をまとめて1個にビルドする。使う外部ライブラリや参照先プロジェクトもここに書かれる |
| **ソリューション（`.sln` / `.slnx`）** | **複数プロジェクトを束ねる目録** | アプリ本体とテストなど複数の `.csproj` を1つにまとめ、Visual Studio や `dotnet build` で一括操作する |

```text
MySolution/
├── MySolution.slnx          ← 目録（複数プロジェクトを束ねる。1プロジェクトだけなら無くても動く）
├── MyApp/                   ← プロジェクトA（アプリ本体）
│   ├── MyApp.csproj         ← このフォルダ配下の .cs は全部「MyApp プロジェクト」扱い
│   ├── Program.cs
│   └── Books/
│       └── Book.cs          ← サブフォルダに置いただけでも同じ MyApp プロジェクトになる
└── MyApp.Tests/             ← プロジェクトB（別プロジェクト）
    ├── MyApp.Tests.csproj
    └── BookTests.cs
```

| よくある操作 | やり方 |
|---|---|
| 同じプロジェクトにクラスファイル（`Book.cs`）を増やす | `.csproj` と同じフォルダ（またはサブフォルダ）に `.cs` ファイルを置くだけ。**`.csproj` へファイル名を手書きする必要はない** |
| 外部ライブラリ（SQLite 等）を足す | `dotnet add package パッケージ名`（`.csproj` に自動で1行追加される） |
| 複数プロジェクトをソリューションにまとめる | `dotnet new sln -n MySolution` → `dotnet sln add MyApp/MyApp.csproj` |
| 別プロジェクトのクラスを使えるようにする | 使う側で `dotnet add reference ../相手/相手.csproj` |

---

## 第1章 値を入れる・分ける・くり返す

### 1-1. 値の型を選ぶ

| 入れたい値 | 使う型 | 例 |
|---|---|---|
| 普通の整数（件数・年齢・個数） | `int` | `10`、`0`、`-5` |
| お金・税率など誤差を出したくない小数 | `decimal` | `500m`、`0.1m`（末尾に `m`） |
| 割合・座標など普通の小数 | `double` | `3.14` |
| 文字・文章 | `string` | `"こころ"`、`""` |
| はい / いいえ（真偽） | `bool` | `true`、`false` |
| 日付だけ（時刻なし：購入日・誕生日） | `DateOnly` | `new DateOnly(2026, 4, 1)` |
| 日付と時刻（現在時刻・更新日時） | `DateTime` | `DateTime.Now` |

```csharp
// 【宣言と使い方】表の7型すべてを作って値を変え、前後を見る
int count = 1;
decimal price = 500m;
double discountRate = 0.15;
string title = "こころ";
bool isSoldOut = false;
DateOnly purchasedOn = new DateOnly(2026, 4, 1);
DateTime updatedAt = new DateTime(2026, 4, 1, 10, 30, 0);

Console.WriteLine("最初: " + title + " / " + count + "冊 / " + price + "円 / 割引率=" + discountRate);
Console.WriteLine("状態: 売切=" + isSoldOut + " / 購入日=" + purchasedOn + " / 更新日時=" + updatedAt);
// 出力:
// 最初: こころ / 1冊 / 500円 / 割引率=0.15
// 状態: 売切=False / 購入日=2026/04/01 / 更新日時=2026/04/01 10:30:00

count = count + 2;
decimal total = price * count;
discountRate = 0.2;
isSoldOut = true;
updatedAt = updatedAt.AddHours(1);

Console.WriteLine("操作後: " + count + "冊 / 合計=" + total + "円 / 割引率=" + discountRate + " / 売切=" + isSoldOut + " / 更新日時=" + updatedAt);
// 出力: 操作後: 3冊 / 合計=1500円 / 割引率=0.2 / 売切=True / 更新日時=2026/04/01 11:30:00
```

- **つまずきやすい点**:
  - `decimal` の数値リテラルには末尾に `m` を付けます（`500m`、`0.1m`）。付けないと `double` 扱いになりコンパイルエラーになります。
  - お金の計算に `double` を使うと `0.1 + 0.2` が `0.30000000000000004` のようにずれるため、金額は必ず `decimal`（または整数円なら `int`）を使います。

### 1-2. 「値がないかもしれない」を扱う（`?` と `null`）

次の2つを**セットで使います**（①宣言に `?` を付ける → ②使う前に `!= null` で確認する）。

| 手順 | 書き方 |
|---|---|
| ① 値が入らないことがある変数を宣言する | 型の後ろに `?` を付ける（`string?`、`int?`） |
| ② 値が入っているか確認してから使う | `if (x != null)` で調べてから使う（`int?` は確認後に `x.Value` で中身を取る） |

```csharp
// 【宣言と使い方1】string?（最初は null → 途中で値を入れる）
string? memo = null;

if (memo != null)
{
    Console.WriteLine("メモあり: " + memo);
}
else
{
    Console.WriteLine("メモなし");
}
// 出力: メモなし

memo = "あとで読む";

if (memo != null)
{
    Console.WriteLine("メモあり: " + memo + "（文字数=" + memo.Length + "）");
}
// 出力: メモあり: あとで読む（文字数=5）

// 【宣言と使い方2】int?（ページ数が未入力かもしれないとき）
int? pages = null;
if (pages != null)
{
    Console.WriteLine("ページ数: " + pages.Value);
}
else
{
    Console.WriteLine("ページ数は未入力");
}
// 出力: ページ数は未入力

pages = 320;
if (pages != null)
{
    int nextTarget = pages.Value + 10;
    Console.WriteLine("ページ数: " + pages.Value + "（+10すると " + nextTarget + "）");
}
// 出力: ページ数: 320（+10すると 330）
```

- **つまずきやすい点**: `null` のまま `memo.Length` のように中身へ触ると、実行時に `NullReferenceException` でアプリが落ちます。`?` が付いている変数は必ず `if (x != null)` を通してから使います。

### 1-3. 条件で処理を分ける（`if` / `switch`）

| やりたいこと | 使う部品 |
|---|---|
| 大小比較・複数条件（`&&` かつ、`||` または）で分ける | `if` / `else if` / `else` |
| 1つの変数が「どの決まった値か」で3通り以上に分ける | `switch` 文 |

```csharp
// 【if の例1】大小比較で価格帯ランクを決める
int price = 1200;
string rank = "";

if (price >= 2000)
{
    rank = "高価格";
}
else if (price >= 1000)
{
    rank = "標準";
}
else
{
    rank = "手頃";
}

Console.WriteLine("価格=" + price + " → ランク=" + rank);
// 出力: 価格=1200 → ランク=標準

// 【if の例2】複数条件（&& かつ、|| または）
bool isMember = true;
bool hasCoupon = false;

if (price >= 1000 && (isMember || hasCoupon))
{
    Console.WriteLine("割引対象です（1000円以上 かつ 会員またはクーポンあり）");
}
else
{
    Console.WriteLine("割引対象外です");
}
// 出力: 割引対象です（1000円以上 かつ 会員またはクーポンあり）

// 【switch の例】メニュー番号で処理を分ける
string command = "2";
string action = "";

switch (command)
{
    case "1":
        action = "一覧を表示";
        break;
    case "2":
        action = "新規登録";
        break;
    default:
        action = "不明な番号";
        break;
}

Console.WriteLine("入力=" + command + " → 動作=" + action);
// 出力: 入力=2 → 動作=新規登録
```

- **つまずきやすい点**:
  - 等しいかの比較は `==`（イコール2つ）です。`=` 1つは代入になります。
  - `switch` 文の各 `case` の最後には必ず `break;` を書きます。

### 1-4. 処理をくり返す（`foreach` / `for` / `while`）

| くり返したい場面 | 使う部品 |
|---|---|
| 一覧の中身を先頭から最後まで全部処理したい（何番目かは不要） | `foreach` |
| 何番目か（`0, 1, 2...`）を使いたい・決まった回数だけ回したい・途中から始めたい | `for` |
| 終わる回数が前もって分からず、条件を満たす間ずっと回したい（入力待ちなど） | `while` |

```csharp
using System;
using System.Collections.Generic;

// 準備する一覧
List<string> titles = new List<string>();
titles.Add("坊っちゃん");
titles.Add("こころ");
titles.Add("三四郎");

// 【foreach】全部を順番に表示する
Console.WriteLine("--- foreach ---");
foreach (string title in titles)
{
    Console.WriteLine(title);
}
// 出力:
// --- foreach ---
// 坊っちゃん
// こころ
// 三四郎

// 【for】番号付きで表示する（0始まりなので +1 して1番目から見せる）
Console.WriteLine("--- for ---");
for (int i = 0; i < titles.Count; i++)
{
    Console.WriteLine((i + 1) + "冊目: " + titles[i]);
}
// 出力:
// --- for ---
// 1冊目: 坊っちゃん
// 2冊目: こころ
// 3冊目: 三四郎

// 【while】合計が 1000 を超えるまで足し続ける
Console.WriteLine("--- while ---");
int sum = 0;
int step = 0;
while (sum < 1000)
{
    sum = sum + 350;
    step = step + 1;
    Console.WriteLine(step + "回目: 合計=" + sum);
}
// 出力:
// --- while ---
// 1回目: 合計=350
// 2回目: 合計=700
// 3回目: 合計=1050
```

- **つまずきやすい点**: `foreach` で回している最中に、その一覧自体へ `Add` や `Remove` をすると実行時エラーになります。消したいときは別の一覧に集めてから消します。

---

## 第2章 データをまとめる・溜める・探す（入れ物逆引き）

### 2-0. 入れ物選択フロー表（迷ったら上から順に答える）

| 問い | 答え | 選ぶ部品 |
|---|---|---|
| **1件のデータ**に複数の項目（書名と価格など）があるか？ | はい | `class`（2-1） |
| 決まった数個の**選択肢**（ジャンル・状態など）を表したいか？ | はい | `enum`（2-2） |
| **複数件**を順番に並べて、後から追加・削除するか？ | はい | `List<T>`（2-3） |
| **複数件**を「キー（ID や名前）→ 値」ですぐ引きたいか？ | はい | `Dictionary<TKey, TValue>`（2-4） |
| **複数件**の中に「すでに入っているか」だけを調べたいか？ | はい | `HashSet<T>`（2-5） |
| **複数件**で、作った瞬間に個数が固定されて増減しないか？ | はい | 配列 `T[]`（2-6） |

---

### 2-1. 1件のデータをまとめる（`class`）

| やりたいこと | 使う部品 |
|---|---|
| 関連する項目（書名・価格など）と、そのデータに対する操作を1つにまとめる | `class`（プロパティ＋コンストラクタ＋メソッド） |

```csharp
// 【宣言】1件のデータを表すクラス
public class Book
{
    public string Title { get; set; }
    public int Price { get; set; }

    public Book(string title, int price)
    {
        Title = title;
        Price = price;
    }

    public void Discount(int amount)
    {
        Price = Price - amount;
    }
}

// 【使い方】作る → 確認 → 操作 → 確認
Book book = new Book("こころ", 500);
Console.WriteLine("最初: " + book.Title + " / " + book.Price + "円");
// 出力: 最初: こころ / 500円

book.Discount(100);
Console.WriteLine("値引後: " + book.Title + " / " + book.Price + "円");
// 出力: 値引後: こころ / 400円

book.Title = "こころ（改訂版）";
Console.WriteLine("書名変更後: " + book.Title + " / " + book.Price + "円");
// 出力: 書名変更後: こころ（改訂版） / 400円
```

- **つまずきやすい点**:
  - `class` は「設計図」です。`new Book(...)` を呼んで初めて実際の1件（インスタンス）が作られます。
  - コンストラクタ（`public Book(...)`）はクラス名と同じ名前にし、戻り値の型は書きません。

---

### 2-2. 決まった選択肢を表す（`enum`）

| やりたいこと | 使う部品 |
|---|---|
| ジャンルや状態など、決まった選択肢以外が入らないようにしたい | `enum`（列挙型） |

```csharp
// 【宣言】選択肢の一覧を決める
public enum BookStatus
{
    Unread,
    Reading,
    Finished
}

// 【使い方】値を入れる → 変更する → switch で日本語に変えて表示する
BookStatus status = BookStatus.Unread;
Console.WriteLine("最初: " + status);
// 出力: 最初: Unread

status = BookStatus.Finished;
string label = "";
switch (status)
{
    case BookStatus.Unread:
        label = "未読";
        break;
    case BookStatus.Reading:
        label = "読書中";
        break;
    case BookStatus.Finished:
        label = "読了";
        break;
}
Console.WriteLine("変更後: " + status + "（表示名=" + label + "）");
// 出力: 変更後: Finished（表示名=読了）
```

- **つまずきやすい点**: 文字列（`"読了"` vs `"読み終わり"`）で持つとタイプミスに気づけません。選択肢が固定なら最初から `enum` にすると、入力補完が効き間違いがコンパイルエラーで止まります。

---

### 2-3. 複数件を並べて増減・絞り込み・合計する（`List<T>`）

| やりたいこと | 使う部品 |
|---|---|
| 0件から始めて、処理しながら1件ずつ追加・削除・絞り込み・集計する | `List<T>`（`using System.Collections.Generic;`） |

```csharp
using System;
using System.Collections.Generic;

// 【宣言と作成】Book を入れる空のリストを作る（Book クラスは 2-1 のもの）
List<Book> books = new List<Book>();
books.Add(new Book("坊っちゃん", 400));
books.Add(new Book("こころ", 500));
books.Add(new Book("吾輩は猫である", 800));

Console.WriteLine("登録件数: " + books.Count);
// 出力: 登録件数: 3

// 【操作1】先頭（0番目）の本の価格を変更する
books[0].Price = 450;
Console.WriteLine("変更後 0番目: " + books[0].Title + " / " + books[0].Price + "円");
// 出力: 変更後 0番目: 坊っちゃん / 450円

// 【操作2】500円以上の本だけを別のリストに絞り込み、合計金額を出す
List<Book> filtered = new List<Book>();
int totalPrice = 0;
foreach (Book book in books)
{
    if (book.Price >= 500)
    {
        filtered.Add(book);
        totalPrice = totalPrice + book.Price;
    }
}

Console.WriteLine("500円以上の件数: " + filtered.Count + " / 合計=" + totalPrice + "円");
foreach (Book book in filtered)
{
    Console.WriteLine(" - " + book.Title + " (" + book.Price + "円)");
}
// 出力:
// 500円以上の件数: 2 / 合計=1300円
//  - こころ (500円)
//  - 吾輩は猫である (800円)

// 【操作3】1件削除して件数を確認する
books.RemoveAt(0);
Console.WriteLine("削除後の件数: " + books.Count + " / 先頭=" + books[0].Title);
// 出力: 削除後の件数: 2 / 先頭=こころ
```

- **つまずきやすい点**: 添字は `0` から始まります。3件あるときの最後は `books[2]` です。`books[3]` に触ると `ArgumentOutOfRangeException` で落ちます。

---

### 2-4. キーで1件をすぐ引く（`Dictionary<TKey, TValue>`）

| やりたいこと | 使う部品 |
|---|---|
| ID や名前（キー）を渡して、対応するデータ（値）を1発で引きたい | `Dictionary<TKey, TValue>` |

```csharp
using System;
using System.Collections.Generic;

// 【宣言と作成】キーが string（商品コード）、値が int（価格）の辞書を作る
Dictionary<string, int> pricesByCode = new Dictionary<string, int>();
pricesByCode.Add("B001", 400);
pricesByCode.Add("B002", 500);

Console.WriteLine("件数: " + pricesByCode.Count);
// 出力: 件数: 2

// 【操作1】既存キーの値を上書きする（[] 代入なら新規追加・上書きの両方に使える）
pricesByCode["B002"] = 550;
Console.WriteLine("B002の更新後: " + pricesByCode["B002"] + "円");
// 出力: B002の更新後: 550円

// 【操作2】あるか分からないキーは TryGetValue で安全に引く
int foundPrice;
if (pricesByCode.TryGetValue("B001", out foundPrice))
{
    Console.WriteLine("B001が見つかった: " + foundPrice + "円");
}
// 出力: B001が見つかった: 400円

int missingPrice;
if (pricesByCode.TryGetValue("B999", out missingPrice))
{
    Console.WriteLine("B999が見つかった: " + missingPrice + "円");
}
else
{
    Console.WriteLine("B999は登録されていない");
}
// 出力: B999は登録されていない
```

- **つまずきやすい点**:
  - 存在しないキーを `pricesByCode["B999"]` で直接読むと `KeyNotFoundException` で落ちます。あるか分からないキーは必ず `TryGetValue` を使います。
  - 同じキーで `Add` を2回呼ぶとエラーになります。上書きしたいときは `pricesByCode["B002"] = 550;` を使います。

---

### 2-5. 重複チェック・存在確認だけをする（`HashSet<T>`）

| やりたいこと | 使う部品 |
|---|---|
| 「もう処理済みか」「同じ名前がすでにあるか」だけを調べたい（対応する値は不要） | `HashSet<T>` |

```csharp
using System;
using System.Collections.Generic;

// 【宣言と作成】処理済みの書名を入れる集合を作る
HashSet<string> seenTitles = new HashSet<string>();

// 【操作1】Add は「新しく入ったなら true、すでにあったなら false」を返す
bool added1 = seenTitles.Add("こころ");
bool added2 = seenTitles.Add("坊っちゃん");
bool added3 = seenTitles.Add("こころ"); // 重複

Console.WriteLine("1回目(こころ): " + added1);
Console.WriteLine("2回目(坊っちゃん): " + added2);
Console.WriteLine("3回目(こころ重複): " + added3);
Console.WriteLine("登録件数: " + seenTitles.Count);
// 出力:
// 1回目(こころ): True
// 2回目(坊っちゃん): True
// 3回目(こころ重複): False
// 登録件数: 2

// 【操作2】入っているかどうかを Contains で確認する
Console.WriteLine("こころは入っているか: " + seenTitles.Contains("こころ"));
Console.WriteLine("三四郎は入っているか: " + seenTitles.Contains("三四郎"));
// 出力:
// こころは入っているか: True
// 三四郎は入っているか: False
```

- **つまずきやすい点**: `HashSet<T>` は順番を保証しません。順番どおりに並べたいなら `List<T>` を使い、重複チェック用だけ `HashSet<T>` を別に持ちます。

---

### 2-6. 個数が固定された並びを扱う（配列 `T[]`）

| やりたいこと | 使う部品 |
|---|---|
| CSV の1行をカンマで分割した結果など、個数が決まって増減しない並びを受ける | 配列 `T[]` |

```csharp
using System;

// 【宣言と作成】カンマ区切りの1行を分割すると string[] が返ってくる
string csvLine = "こころ,夏目漱石,500";
string[] columns = csvLine.Split(',');

Console.WriteLine("項目数: " + columns.Length);
Console.WriteLine("0番目(書名): " + columns[0]);
Console.WriteLine("1番目(著者): " + columns[1]);
Console.WriteLine("2番目(価格): " + columns[2]);
// 出力:
// 項目数: 3
// 0番目(書名): こころ
// 1番目(著者): 夏目漱石
// 2番目(価格): 500

// 【操作】要素の中身だけ書き換える（個数は変えられない）
columns[2] = "600";
Console.WriteLine("変更後の価格列: " + columns[2]);
// 出力: 変更後の価格列: 600
```

- **つまずきやすい点**: 配列の個数は `Length`、`List<T>` の個数は `Count` です。後から要素を増やしたいときは配列ではなく `List<T>` を選びます。

---

## 第3章 処理を部品に分ける（メソッドとクラス）

### 3-1. 処理をメソッドに切り出す（`static` かインスタンスか × 戻り値ありか `void` か）

メソッドを作るときは、**独立した2つの軸をそれぞれ決めます**（4つから1つ選ぶ排他ではなく、**2×2＝4パターン**の組み合わせです）。

- **軸1（`static` かインスタンスか）**: そのクラス自身のフィールド・プロパティを使わないなら `static`、使うならインスタンスメソッド（`static` を付けない）
- **軸2（戻り値ありか `void` か）**: 計算結果を呼び出し元へ返すなら型名（`int`・`string` 等）、返す値がないなら `void`

| 軸1 ＼ 軸2 | **戻り値あり**（結果を返す） | **`void`**（結果を返さない） |
|---|---|---|
| **`static`**（クラスのフィールドを使わない・`new` 不要で呼ぶ） | **① `static` × 戻り値あり**<br>例: 税抜価格を受け取り税込価格を返す | **② `static` × `void`**<br>例: 渡された書名と価格を画面へ表示するだけ |
| **インスタンス**（自分のフィールドを読む・書き換える・`new` してから呼ぶ） | **③ インスタンス × 戻り値あり**<br>例: 自分の現在残高に利息を足した額を計算して返す | **④ インスタンス × `void`**<br>例: 自分の価格フィールドを値引きして書き換える |

```csharp
using System;

// 【宣言①②】static メソッド（受け取った引数だけで完結する処理）
public class PriceHelper
{
    // ① static × 戻り値あり（int を返す）
    public static int AddTax(int price, decimal taxRate)
    {
        decimal withTax = price * (1m + taxRate);
        return (int)withTax;
    }

    // ② static × void（表示するだけで何も返さない）
    public static void PrintReceipt(string title, int price)
    {
        int total = AddTax(price, 0.1m);
        Console.WriteLine(title + ": 税抜 " + price + "円 / 税込 " + total + "円");
    }
}

// 【宣言③④】インスタンスメソッド（自分のフィールド _price を読む・書き換える処理）
public class BookItem
{
    private string _title;
    private int _price;

    public BookItem(string title, int price)
    {
        _title = title;
        _price = price;
    }

    // ③ インスタンス × 戻り値あり（自分の _price を使って計算結果を返す）
    public int GetPriceWithTax(decimal taxRate)
    {
        decimal withTax = _price * (1m + taxRate);
        return (int)withTax;
    }

    // ④ インスタンス × void（自分の _price を書き換えるだけで何も返さない）
    public void ApplyDiscount(int amount)
    {
        _price = _price - amount;
    }

    public string GetSummary()
    {
        return _title + " / 現在価格=" + _price + "円";
    }
}

// 【使い方】4パターンすべての呼び方と出力を比べる
// ①② static は new せずに「クラス名.メソッド名」で呼ぶ
int taxed = PriceHelper.AddTax(500, 0.1m);
Console.WriteLine("① static×戻り値あり: " + taxed + "円");
// 出力: ① static×戻り値あり: 550円

PriceHelper.PrintReceipt("こころ", 500);
// 出力: こころ: 税抜 500円 / 税込 550円

// ③④ インスタンスメソッドは new してから「変数名.メソッド名」で呼ぶ
BookItem item = new BookItem("坊っちゃん", 400);
Console.WriteLine("③ インスタンス×戻り値あり(値引前税込): " + item.GetPriceWithTax(0.1m) + "円");
// 出力: ③ インスタンス×戻り値あり(値引前税込): 440円

item.ApplyDiscount(100); // ④ インスタンス×void（item 自身の _price が 300 に変わる）
Console.WriteLine("④ インスタンス×void後: " + item.GetSummary() + " / 値引後税込=" + item.GetPriceWithTax(0.1m) + "円");
// 出力: ④ インスタンス×void後: 坊っちゃん / 現在価格=300円 / 値引後税込=330円
```

- **つまずきやすい点**: 戻り値が `void` 以外のメソッドは、すべての分岐で必ず `return 値;` に到達しないとコンパイルエラーになります。

---

### 3-2. 2つ以上の結果を返したいとき（結果用の `class` を作る）

基礎編では、複数値を返すときにタプルや自作 `out` で迷わず、**「結果を入れる専用のクラス」を作って1つ返す**のが一番読みやすく間違いにくいです。

| やりたいこと | 使う部品 |
|---|---|
| 「成功したか」と「エラー一覧（または作ったデータ）」をまとめて返したい | 結果用 `class` を作って返す |

```csharp
using System;
using System.Collections.Generic;

// 【宣言】検査結果をまとめるクラスと、検査メソッド
public class ValidationResult
{
    public bool IsValid { get; set; }
    public List<string> Errors { get; set; }

    public ValidationResult(bool isValid, List<string> errors)
    {
        IsValid = isValid;
        Errors = errors;
    }
}

public class BookChecker
{
    public static ValidationResult Check(string title, int price)
    {
        List<string> errors = new List<string>();

        if (title.Trim().Length == 0)
        {
            errors.Add("書名を入力してください。");
        }
        if (price < 0)
        {
            errors.Add("価格は0円以上にしてください。");
        }

        bool isValid = errors.Count == 0;
        return new ValidationResult(isValid, errors);
    }
}

// 【使い方】NGデータとOKデータの両方を渡して結果を見る
ValidationResult ng = BookChecker.Check("", -100);
Console.WriteLine("NG結果: IsValid=" + ng.IsValid + " / エラー数=" + ng.Errors.Count);
foreach (string error in ng.Errors)
{
    Console.WriteLine(" - " + error);
}
// 出力:
// NG結果: IsValid=False / エラー数=2
//  - 書名を入力してください。
//  - 価格は0円以上にしてください。

ValidationResult ok = BookChecker.Check("こころ", 500);
Console.WriteLine("OK結果: IsValid=" + ok.IsValid + " / エラー数=" + ok.Errors.Count);
// 出力: OK結果: IsValid=True / エラー数=0
```

---

### 3-3. 処理のまとまりをクラスにする・公開範囲（`public` / `private`）の動作

`public` と `private` は、計算結果を変えるものではなく **「このクラスの外から触ってよいか」をコンパイラに見張らせる安全柵** です。

| メンバーをどこから呼ぶか | 書く修飾子 | イメージ |
|---|---|---|
| 他のクラス（`Program` や WPF の画面）から呼ぶ | `public` | 外へ開いた窓口 |
| このクラス `{ ... }` の中だけで使う（下請けメソッド・内部フィールド） | `private` | 自分の机の引き出し（外から触るとコンパイルエラー） |

```csharp
using System;

// 【宣言】外へ見せる窓口（public）と、中に隠すデータ・下請け（private）
public class Wallet
{
    private int _balance; // 外から直接書き換えられない

    public Wallet(int initialBalance)
    {
        _balance = initialBalance;
    }

    public int GetBalance()
    {
        return _balance;
    }

    public void Deposit(int amount)
    {
        if (IsValidAmount(amount))
        {
            _balance = _balance + amount;
        }
    }

    // このクラスの中だけで使うチェック処理
    private bool IsValidAmount(int amount)
    {
        return amount > 0;
    }
}

// 【使い方】public 経由なら動き、private へ直接触るとコンパイルエラーになる
Wallet wallet = new Wallet(1000);
Console.WriteLine("最初: " + wallet.GetBalance() + "円");
// 出力: 最初: 1000円

wallet.Deposit(500);
Console.WriteLine("500円入金後: " + wallet.GetBalance() + "円");
// 出力: 500円入金後: 1500円

wallet.Deposit(-300); // マイナスの入金は内部チェックで弾かれる
Console.WriteLine("マイナス入金試行後: " + wallet.GetBalance() + "円");
// 出力: マイナス入金試行後: 1500円

// wallet._balance = -9999;          // ← コンパイルエラー！（private なので外から触れない）
// bool ok = wallet.IsValidAmount(1); // ← コンパイルエラー！（private なので外から呼べない）
```

- **ファイルを分ける目安**: 最初は `Program.cs` 1ファイルに全部書いて構いません。見づらくなってきたら、`Wallet` クラスを `Wallet.cs` のように「1クラス＝1ファイル」へ移し、`.csproj` と同じフォルダへ置いて同じ `namespace MyApp` にすればそのまま動きます。
- **補足**: 同じプロジェクト内だけに限定する `internal` や、継承を禁止する `sealed` の詳しい動作は [② 発展編（`02-advanced.md`）](./02-advanced.md#1-10-フォルダ分割と公開範囲の引き締め機能単位internalsealed) で扱います。

---

## 第4章 外とやり取りする（入力・ファイル・JSON保存・最低限のエラー対処）

### 4-1. ユーザーから入力を受け取り、数値や日付へ安全に変換する

| やりたいこと | 使う部品 |
|---|---|
| コンソールから1行読む | `Console.ReadLine()`（戻り値は `string?`） |
| 文字列を失敗しても落ちずに整数へ変える | `int.TryParse(text, out result)` |
| 文字列を失敗しても落ちずに日付へ変える | `DateOnly.TryParse(text, out date)` |

```csharp
using System;

// 【使い方1】コンソールから実際に1行読み込み、安全に int へ変換する
Console.Write("価格を入力してください: ");
string? typed = Console.ReadLine(); // Enter だけ押すと ""、入力終了時は null になり得る

int typedPrice;
if (typed != null && int.TryParse(typed, out typedPrice))
{
    Console.WriteLine("入力された価格: " + typedPrice + "円（2冊で " + (typedPrice * 2) + "円）");
}
else
{
    Console.WriteLine("数字として読み取れませんでした: " + typed);
}
// 入力例 "500" の出力: 入力された価格: 500円（2冊で 1000円）
// 入力例 "abc" の出力: 数字として読み取れませんでした: abc

// 【使い方2】文字列を安全に DateOnly へ変換する
string dateText = "2026-04-01";
DateOnly date;
if (DateOnly.TryParse(dateText, out date))
{
    Console.WriteLine("日付変換成功: " + date.Year + "年" + date.Month + "月" + date.Day + "日");
}
// 出力: 日付変換成功: 2026年4月1日
```

- **つまずきやすい点**: `int.Parse("abc")` は変換できないと例外で落ちます。ユーザー入力やファイルの中身は必ず `TryParse` を使います。

---

### 4-2. テキストファイルを読み書きする（`File` と `Path.Combine`）

| やりたいこと | 使う部品 |
|---|---|
| フォルダ名とファイル名を OS に合わせて安全につなぐ | `Path.Combine(folder, fileName)` |
| ファイルが存在するか調べる | `File.Exists(path)` |
| 行のリストをまとめて書き出す | `File.WriteAllLines(path, lines)` |
| 全行をまとめて読む | `File.ReadAllLines(path)`（戻り値は `string[]`） |

```csharp
using System;
using System.Collections.Generic;
using System.IO;

// 【使い方】一時フォルダにファイルを書いて、読み直して確認する
string filePath = Path.Combine(Path.GetTempPath(), "books-sample.txt");

List<string> linesToWrite = new List<string>();
linesToWrite.Add("坊っちゃん,400");
linesToWrite.Add("こころ,500");

File.WriteAllLines(filePath, linesToWrite);
Console.WriteLine("保存完了: " + File.Exists(filePath));
// 出力: 保存完了: True

string[] loadedLines = File.ReadAllLines(filePath);
Console.WriteLine("読み込んだ行数: " + loadedLines.Length);
foreach (string line in loadedLines)
{
    Console.WriteLine("読込行: " + line);
}
// 出力:
// 読み込んだ行数: 2
// 読込行: 坊っちゃん,400
// 読込行: こころ,500
```

- **つまずきやすい点**: パスを手で `"folder\\" + name` とつなぐと区切り文字の抜け・重複が起きます。必ず `Path.Combine` を使います。

---

### 4-3. `List<Book>` を丸ごと JSON ファイルに保存・復元する

データベースをまだ使わなくても、`System.Text.Json` を使えば `List<Book>` をそのままファイルへ保存・復元できます。1人で実用アプリを作るときの最短ルートです。

| やりたいこと | 使う部品 |
|---|---|
| `List<T>` やオブジェクトを JSON 文字列にする | `JsonSerializer.Serialize(data, options)` |
| JSON 文字列から `List<T>` やオブジェクトに戻す | `JsonSerializer.Deserialize<List<T>>(json)` |

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Text.Json;

// 【宣言】JSON保存に使うクラス（復元のため引数なしコンストラクタがあると確実）
public class SavedBook
{
    public string Title { get; set; }
    public int Price { get; set; }

    public SavedBook()
    {
        Title = "";
        Price = 0;
    }

    public SavedBook(string title, int price)
    {
        Title = title;
        Price = price;
    }
}

// 【宣言】保存・読み込みを担当するクラス（第5章の WPF からもそのまま使える）
public class BookJsonStore
{
    private string _filePath;

    public BookJsonStore(string filePath)
    {
        _filePath = filePath;
    }

    public void Save(List<SavedBook> books)
    {
        JsonSerializerOptions options = new JsonSerializerOptions();
        options.WriteIndented = true; // 人間が読めるように改行・字下げする
        string json = JsonSerializer.Serialize(books, options);
        File.WriteAllText(_filePath, json);
    }

    public List<SavedBook> Load()
    {
        if (!File.Exists(_filePath))
        {
            return new List<SavedBook>();
        }

        string json = File.ReadAllText(_filePath);
        List<SavedBook>? loaded = JsonSerializer.Deserialize<List<SavedBook>>(json);
        if (loaded == null)
        {
            return new List<SavedBook>();
        }
        return loaded;
    }
}

// 【使い方】保存 → JSON中身を見る → 別のリストとして読み込み直して確認
string jsonPath = Path.Combine(Path.GetTempPath(), "books.json");
BookJsonStore store = new BookJsonStore(jsonPath);

List<SavedBook> original = new List<SavedBook>();
original.Add(new SavedBook("坊っちゃん", 400));
original.Add(new SavedBook("こころ", 500));

store.Save(original);
Console.WriteLine("保存されたJSON:");
Console.WriteLine(File.ReadAllText(jsonPath));

List<SavedBook> restored = store.Load();
Console.WriteLine("復元件数: " + restored.Count);
foreach (SavedBook book in restored)
{
    Console.WriteLine("復元: " + book.Title + " / " + book.Price + "円");
}
// 出力:
// 復元件数: 2
// 復元: 坊っちゃん / 400円
// 復元: こころ / 500円
```

- **つまずきやすい点**: `JsonSerializer` は `public` な `{ get; set; }` プロパティを保存・復元します。`private` なフィールドは保存されません。

---

### 4-4. 失敗でアプリが落ちないようにする最低限の `try / catch` と `using`

| やりたいこと | 使う部品 |
|---|---|
| ファイルがない・壊れている等の失敗を受け止めて案内を出す | `try { ... } catch (例外型 ex) { ... }` |
| ファイルストリームなど「開いたら閉じる部品」を確実に閉じる | `using (型 変数 = ...) { ... }` |

```csharp
using System;
using System.IO;

// 【try / catch の例】存在しないファイルを読もうとしても落ちずに案内する
string missingPath = Path.Combine(Path.GetTempPath(), "not-found-file.txt");

try
{
    string content = File.ReadAllText(missingPath);
    Console.WriteLine("中身: " + content);
}
catch (FileNotFoundException ex)
{
    Console.WriteLine("ファイルが見つかりませんでした。先に保存してください。");
    Console.WriteLine("詳細: " + ex.Message);
}
// 出力:
// ファイルが見つかりませんでした。先に保存してください。
// 詳細: Could not find file '...'

// 【using の例】StreamWriter を使い終わったら自動で閉じる
string logPath = Path.Combine(Path.GetTempPath(), "mini-log.txt");
using (StreamWriter writer = new StreamWriter(logPath))
{
    writer.WriteLine("1行目を書き込み");
    writer.WriteLine("2行目を書き込み");
} // ここで writer が確実に閉じられる（途中でエラーが出ても閉じる）

Console.WriteLine("書いた結果:");
Console.WriteLine(File.ReadAllText(logPath));
// 出力:
// 書いた結果:
// 1行目を書き込み
// 2行目を書き込み
```

- **つまずきやすい点**: `catch (Exception) { }` のように中身を空にすると、何が失敗したのか分からなくなります。最低限「何が起きたか」を表示します。

---

### 4-5. 待ち時間のある処理を扱う（同期処理 vs 非同期 `Task` / `async` / `await`）

処理が **「CPU とメモリの内側で一瞬で終わるか」** それとも **「外側（ファイル・DB・通信・待機）とやり取りして待ち時間が発生するか」** で、`Task` を使わない同期メソッドか、`Task` を使う非同期メソッドかを選びます（**排他な3択**）。

| 処理の種類 | 戻り値の型 | 呼び出し方 | 代表例 |
|---|---|---|---|
| **メモリ内の計算・変換**（待ち時間なし） | `void`・`string`・`int` 等（`Task` を使わない） | そのまま呼ぶ（`await` なし） | 文字列結合、四則演算、`List<T>` 操作 |
| **外部との入出力（I/O）**（待ち時間あり） | `Task`（戻り値なし）／`Task<T>`（戻り値あり） | `await` を付けて呼ぶ | 自分の PC 内のファイル読み書き（SSD/HDD へのアクセス）、DB 問い合わせ、Web API 通信、一定時間の待機 |
| **例外：重い CPU 計算**（数秒かかる集計など） | `Task` / `Task<T>`（`Task.Run` で包む） | `await` を付けて呼ぶ | 大量データの集計や画像加工を別スレッドへ逃がして画面フリーズを防ぐ場合 |

- **なぜ待ち時間のない処理には `Task` を付けないのか**:
  - 待ち時間がない処理を `Task` にすると、余分なメモリ確保や状態管理のオーバーヘッドが発生し、呼び出し側にも不要な `await` を強制してしまうためです。
- **なぜ `void` や `async void` ではなく `Task` / `Task<T>` にするのか**:
  1. **スレッドを占有しない**: 通信やファイル待ちの間、スレッドを解放して画面のフリーズやサーバーの詰まりを防ぎます。
  2. **完了を待てる（`await` できる）**: `async void` は投げっぱなしになり完了を待てませんが、`Task` なら「保存が終わってから完了メッセージを出す」と順序を保証できます。
  3. **エラーを安全に受け止められる**: 処理中に起きた例外を `Task` が保持し、`await` 地点で再発生させるため `try / catch` で捕まえられます（`async void` 内で捕まえなかった例外はアプリ全体が落ちます。`async void` は WPF のボタン押下などのイベントハンドラだけに限り、必ず中で `try / catch` します）。

```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;

namespace MyApp
{
    public class SyncAndAsyncService
    {
        // 1. 同期（戻り値あり）：メモリ内の文字列加工だけなので Task も async も付けない
        public static string FormatUserLabel(string userName, bool isActive)
        {
            if (isActive)
            {
                return userName;
            }
            return userName + "（無効）";
        }

        // 2. 同期（戻り値なし）：メモリ上のリストへ追加するだけなので void
        public void AddTaxIncludedPrice(List<int> prices, int basePrice)
        {
            int total = (int)(basePrice * 1.1m);
            prices.Add(total);
        }

        // 3. 非同期（戻り値あり Task<string>）：外部の応答待ちを模擬
        public async Task<string> FetchServerMessageAsync(bool shouldFail)
        {
            await Task.Delay(50);
            if (shouldFail)
            {
                throw new InvalidOperationException("サーバー応答エラー");
            }
            return "取得OK";
        }

        // 4. 非同期（戻り値なし Task）：完了待ちは必要だが返す値はない
        public async Task SaveLogAsync(string message)
        {
            await Task.Delay(30);
            Console.WriteLine("保存完了: " + message);
        }

        // 5. 例外：重い CPU 計算を Task.Run で別スレッドへ逃がす
        public async Task<int> CalcHeavySumAsync(int max)
        {
            int sum = await Task.Run(delegate
            {
                int total = 0;
                for (int i = 1; i <= max; i++)
                {
                    total = total + i;
                }
                return total;
            });
            return sum;
        }
    }

    public class Program
    {
        public static async Task Main(string[] args)
        {
            SyncAndAsyncService service = new SyncAndAsyncService();

            // 同期処理は await なしでそのまま呼ぶ
            string label = SyncAndAsyncService.FormatUserLabel("山田太郎", false);
            List<int> prices = new List<int>();
            service.AddTaxIncludedPrice(prices, 1000);
            Console.WriteLine("同期: " + label + " / 税込=" + prices[0]);

            // 非同期処理は await を付けて完了を待ち、例外は try / catch で捕まえる
            string message = await service.FetchServerMessageAsync(false);
            await service.SaveLogAsync(message);

            int heavySum = await service.CalcHeavySumAsync(100);
            Console.WriteLine("重い計算結果: " + heavySum);

            try
            {
                await service.FetchServerMessageAsync(true);
            }
            catch (InvalidOperationException ex)
            {
                Console.WriteLine("捕捉したエラー: " + ex.Message);
            }
        }
    }
}
// 出力:
// 同期: 山田太郎（無効） / 税込=1100
// 保存完了: 取得OK
// 重い計算結果: 5050
// 捕捉したエラー: サーバー応答エラー
```

- **関連**: 途中で処理をキャンセルできる `CancellationToken` は [② 発展編（`02-advanced.md` 1-8）](./02-advanced.md#1-8-非同期処理を途中で止められるようにするcancellationtoken)、修飾子の並び順や `interface` での非同期ルールは [④ 読み方編（`04-reading.md`）](./04-reading.md) で整理しています。

---

## 第5章 画面付きアプリ（WPF）へつなぐ

### 5-1. コンソールと WPF の一番の違い

| 項目 | コンソールアプリ | WPF アプリ |
|---|---|---|
| 動き方 | `Main` の上から下へ動いて終わる | 画面が開いたまま待ち、**ボタンが押されるたびに**対応メソッドが動く |
| 画面の作り方 | `Console.WriteLine` / `ReadLine` | `MainWindow.xaml` に部品を並べ、`MainWindow.xaml.cs` に処理を書く |
| 一覧の入れ物 | `List<T>` | `ObservableCollection<T>`（追加・削除すると画面が自動で描き換わる） |
| 作成コマンド | `dotnet new console -n MyApp` | `dotnet new wpf -n MyWpfApp` |

### 5-2. 素直な最小 WPF アプリ（入力 → 追加 → 一覧更新 → JSON保存）

基礎編では、まず **`x:Name`（部品に名前を付ける）＋ `Click="..."`（押されたら呼ぶメソッド名）** の一番まっすぐな形で動かします。
**注目ポイント**: 第4章で作った `SavedBook` と `BookJsonStore` を、そのまま1行も変えずに WPF から呼んでいます。

#### 画面の設計（`MainWindow.xaml`）

```xml
<Window x:Class="MyWpfApp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="ミニ蔵書メモ" Height="420" Width="520">
    <StackPanel Margin="16">
        <TextBlock Text="書名" />
        <TextBox x:Name="TitleTextBox" Margin="0,4,0,8" />

        <TextBlock Text="価格（円）" />
        <TextBox x:Name="PriceTextBox" Margin="0,4,0,8" />

        <StackPanel Orientation="Horizontal" Margin="0,0,0,12">
            <Button Content="追加" Width="80" Click="AddButton_Click" Margin="0,0,8,0" />
            <Button Content="保存" Width="80" Click="SaveButton_Click" Margin="0,0,8,0" />
            <Button Content="読込" Width="80" Click="LoadButton_Click" />
        </StackPanel>

        <TextBlock x:Name="StatusTextBlock" Text="件数: 0件" Margin="0,0,0,8" />

        <ListBox x:Name="BooksListBox" Height="180" />
    </StackPanel>
</Window>
```

#### 画面の裏側の処理（`MainWindow.xaml.cs`）

```csharp
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.IO;
using System.Threading.Tasks;
using System.Windows;

namespace MyWpfApp
{
    public partial class MainWindow : Window
    {
        // 画面の一覧に表示する入れ物（Add/Clear すると自動で ListBox が変わる）
        private ObservableCollection<string> _bookDisplayList;

        // 保存用の本体データ
        private List<SavedBook> _books;

        // 第4章で作った保存クラスをそのまま使う
        private BookJsonStore _store;

        public MainWindow()
        {
            InitializeComponent();

            _bookDisplayList = new ObservableCollection<string>();
            _books = new List<SavedBook>();

            string jsonPath = Path.Combine(Path.GetTempPath(), "my-wpf-books.json");
            _store = new BookJsonStore(jsonPath);

            // ListBox と ObservableCollection をつなぐ
            BooksListBox.ItemsSource = _bookDisplayList;
        }

        // 「追加」ボタンが押されたとき
        private void AddButton_Click(object sender, RoutedEventArgs e)
        {
            string title = TitleTextBox.Text.Trim();
            int price;

            if (title.Length == 0 || !int.TryParse(PriceTextBox.Text, out price))
            {
                MessageBox.Show("書名と、数字の価格を入力してください。");
                return;
            }

            // データを追加して画面を更新する
            SavedBook book = new SavedBook(title, price);
            _books.Add(book);
            _bookDisplayList.Add(book.Title + " / " + book.Price + "円");

            // 操作結果が画面に見える（入力欄を空にし、件数表示を更新）
            TitleTextBox.Text = "";
            PriceTextBox.Text = "";
            StatusTextBlock.Text = "追加しました（合計: " + _books.Count + "件）";
        }

        // 「保存」ボタンが押されたとき（画面を固めない async / await の最小形）
        private async void SaveButton_Click(object sender, RoutedEventArgs e)
        {
            try
            {
                StatusTextBlock.Text = "保存中...";

                // 時間のかかる保存処理を裏で動かして待つ（この間も画面が固まらない）
                await Task.Run(delegate
                {
                    _store.Save(_books);
                });

                StatusTextBlock.Text = "保存しました（" + _books.Count + "件）";
            }
            catch (Exception ex)
            {
                MessageBox.Show("保存に失敗しました: " + ex.Message);
                StatusTextBlock.Text = "保存に失敗しました";
            }
        }

        // 「読込」ボタンが押されたとき
        private async void LoadButton_Click(object sender, RoutedEventArgs e)
        {
            try
            {
                StatusTextBlock.Text = "読み込み中...";

                List<SavedBook> loaded = await Task.Run(delegate
                {
                    return _store.Load();
                });

                _books = loaded;
                _bookDisplayList.Clear();
                foreach (SavedBook book in _books)
                {
                    _bookDisplayList.Add(book.Title + " / " + book.Price + "円");
                }

                StatusTextBlock.Text = "読み込みました（" + _books.Count + "件）";
            }
            catch (Exception ex)
            {
                MessageBox.Show("読み込みに失敗しました: " + ex.Message);
                StatusTextBlock.Text = "読み込みに失敗しました";
            }
        }
    }
}
```

#### この WPF アプリで起きること（操作前後の画面の変化）
1. 書名に「こころ」、価格に「500」を入れて **追加** を押す → 一覧に `こころ / 500円` が現れ、ステータスが `追加しました（合計: 1件）` に変わる。
2. **保存** を押す → `保存中...` のあと `保存しました（1件）` に変わる。
3. アプリを閉じてもう一度開き、**読込** を押す → 一覧に `こころ / 500円` が復元され、`読み込みました（1件）` に変わる。

- **つまずきやすい点**:
  - `List<string>` を `BooksListBox.ItemsSource` に入れても、後から `Add` したときに画面は自動更新されません。画面に出す一覧は `ObservableCollection<T>` を使います。
  - ボタン処理で `await` を使うときは、メソッドに `async` を付け、中で `try / catch` しておきます（`async void` 内で捕まえなかった例外はアプリごと落ちます。詳しくは [4-5](#4-5-待ち時間のある処理を扱う同期処理-vs-非同期-task--async--await) を参照してください）。

---

## 第6章 白紙から作るときの4ステップ・チェックリスト

新しいアプリを1人で作り始めるときは、いきなり画面やフォルダ構成を考えず、次の順番で手を動かします。

| ステップ | 自分に問いかけること | 最初に書く部品 |
|---|---|---|
| **① データの型を決める** | 1件のデータに何の項目があるか？ | `class`（2-1）と固定選択肢の `enum`（2-2） |
| **② 入れ物を決める** | 複数件を並べるのか、キーで引くのか、重複チェックか？ | `List<T>` / `Dictionary` / `HashSet`（2-0 のフロー表） |
| **③ 処理をメソッドにする** | 入力チェック・計算・保存をそれぞれ1つの処理にできるか？ | `static` メソッド・結果用 `class`・保存用 `class`（第3〜4章） |
| **④ 入出力をつなぐ** | まずコンソールで動かして `Console.WriteLine` で確かめ、必要なら WPF を被せる | `Program.Main` → 動いたら `MainWindow.xaml`（第5章） |

---

## 次のステップ

この基礎編だけで、コンソールも WPF も1人で動かせるようになります。
「もっと短く綺麗に書きたい」と感じたら **[② 発展編（`02-advanced.md`）](./02-advanced.md)** へ、他人のコードの記号や省略記法を読みたいときは **[④ 読み方編（`04-reading.md`）](./04-reading.md)** へ進んでください。
