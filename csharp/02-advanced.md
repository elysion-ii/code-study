# C# アプリ作成の教科書 ② 発展編（綺麗な書き方と省略記法）

> **この教科書のゴール**: [① 基礎編（`01-basics.md`）](./01-basics.md) で動くものを書けるようになったあとに、**「壊れにくく読みやすいモダンな C#」へ書き換える判断基準**と、**他人のコードに出てくる省略記法を基礎編の形に戻して読む力**を身につけること。
>
> - **引き方**:
>   - 自分のコードを綺麗に直したいとき → **第1章**（基礎編の部品 → 綺麗な部品）
>   - 読んでいるコードの省略記法が分からないとき → **第2章**（省略した書き方 → 基礎編の形）
> - **コードの見方**: 基礎編と同じく、**宣言 → 作成 → 操作 → `Console.WriteLine`（`// 出力: ...` 付き）** で値の変化が見える形にしています。

---

## 目次

- [第1章 基礎編の書き方 → 綺麗な書き方（ステップアップ逆引き）](#第1章-基礎編の書き方--綺麗な書き方ステップアップ逆引き)
  - [1-0. ステップアップ全体早見表](#1-0-ステップアップ全体早見表)
  - [1-1. 書き換わらないデータの入れ物（record / record struct / readonly / init）](#1-1-書き換わらないデータの入れ物record--record-struct--readonly--init)
  - [1-2. 外へ渡す一覧を守りたい（IReadOnlyList）](#1-2-外へ渡す一覧を守りたいireadonlylistt)
  - [1-3. 絞り込み・変換・集計を短く書く（LINQ）](#1-3-絞り込み変換集計を短く書くlinq)
  - [1-4. その場限りで2つ以上の値を返す（タプルと分解）](#1-4-その場限りで2つ以上の値を返すタプルと分解)
  - [1-5. 失敗の伝え方を使い分ける（戻り値 vs 例外 ＋ 型分け）](#1-5-失敗の伝え方を使い分ける戻り値-vs-例外--型分け)
  - [1-6. テストで保存先を偽物に差し替える（interface とコンストラクタ注入）](#1-6-テストで保存先を偽物に差し替えるinterface-とコンストラクタ注入)
  - [1-7. WPF の画面とロジックを分ける（MVVM の最小形）](#1-7-wpf-の画面とロジックを分けるmvvm-の最小形)
  - [1-8. 非同期処理を途中で止められるようにする（CancellationToken）](#1-8-非同期処理を途中で止められるようにするcancellationtoken)
  - [1-9. JSON からデータベースへ移行する（SQLite のパラメータ化とトランザクション）](#1-9-json-からデータベースへ移行するsqlite-のパラメータ化とトランザクション)
  - [1-10. フォルダ分割と公開範囲の引き締め（機能単位・internal・sealed）](#1-10-フォルダ分割と公開範囲の引き締め機能単位internalsealed)
- [第2章 省略した書き方 → 基礎編（省略しない形）の逆引き表](#第2章-省略した書き方--基礎編省略しない形の逆引き表)

---

## 第1章 基礎編の書き方 → 綺麗な書き方（ステップアップ逆引き）

### 1-0. ステップアップ全体早見表

| 基礎編の書き方 | 困り始めるサイン | 発展編で選ぶ部品 | 節 |
|---|---|---|---|
| `class`（どこからでも書き換え可） | 知らないうちに値が書き換わってバグが出る | `record` / `record struct` / `init` / `readonly` | [1-1](#1-1-書き換わらないデータの入れ物record--record-struct--readonly--init) |
| `List<T>` をそのまま返す | 呼び出し元が勝手に `.Add()` / `.Clear()` できてしまう | `IReadOnlyList<T>` | [1-2](#1-2-外へ渡す一覧を守りたいireadonlylistt) |
| `foreach` + `if` で絞り込み・集計 | 新しい一覧や合計変数を毎回作るのが長い | LINQ（`Where` / `Select` / `Sum` 等） | [1-3](#1-3-絞り込み変換集計を短く書くlinq) |
| 結果用 `class` を毎回作る | 呼び出し元ですぐ分解して捨てるだけなのに型が増える | タプル `(Book?, List<string>)` | [1-4](#1-4-その場限りで2つ以上の値を返すタプルと分解) |
| 全部 `try / catch` か全部 `bool` | 入力ミスとシステム異常が混ざって処理しにくい | 戻り値 vs 例外（`catch when`）＋ 検査前/検査済みの型分け | [1-5](#1-5-失敗の伝え方を使い分ける戻り値-vs-例外--型分け) |
| クラスの中で直接 `new BookJsonStore()` | テストのたびに本物のファイルや DB を触ってしまう | `interface` ＋ コンストラクタ注入 | [1-6](#1-6-テストで保存先を偽物に差し替えるinterface-とコンストラクタ注入) |
| WPF の `x:Name` + `Click` に全部書く | 画面が増えると `.xaml.cs` が肥大化してテストできない | MVVM（`ViewModel` / `Binding` / `ICommand`） | [1-7](#1-7-wpf-の画面とロジックを分けるmvvm-の最小形) |
| `async` / `await` だけ | 画面を閉じたり中止を押したりしても処理が止まらない | `CancellationToken` | [1-8](#1-8-非同期処理を途中で止められるようにするcancellationtoken) |
| JSON ファイルに全件上書き | 件数が増える・同時更新や途中失敗でデータが不整合になる | SQLite（パラメータ化クエリ＋トランザクション） | [1-9](#1-9-json-からデータベースへ移行するsqlite-のパラメータ化とトランザクション) |
| 1ファイル・全部 `public` | 関連ファイルを探しにくく、意図しない場所から呼ばれる | 機能単位フォルダ分割・`internal`・`sealed` | [1-10](#1-10-フォルダ分割と公開範囲の引き締め機能単位internalsealed) |

---

### 1-1. 書き換わらないデータの入れ物（`record` / `record struct` / `readonly` / `init`）

| 作りたい型 | 選ぶ部品 | 特徴 |
|---|---|---|
| 値を持つだけで、作った後に書き換えない型 | `record` | 中身が同じなら `==` が `true`。一部だけ変えたコピーを `with` で作れる |
| 2〜3個の値の小さな組（検索キーなど、`null` 不要） | `readonly record struct` | 値型で `HashSet` や `Dictionary` のキーにそのまま使える |
| 仕事をする型（保存処理・画面状態など） | `class`（フィールドに `readonly`） | 状態や振る舞いを持つ。コンストラクタ後に入れ替えない参照には `readonly` を付ける |

```csharp
using System;

// 【宣言1】不変なデータ型（record）と、小さな組のキー（readonly record struct）
public sealed record Book(string Title, int Price);
public readonly record struct BookKey(string Title, string Author);

// 【宣言2】仕事をする型（class）で、初期化後だけ書き換え禁止にする（readonly と init）
public sealed class StoreConfig
{
    private readonly string _baseDir;          // コンストラクタ後に入れ替え不可
    public string AppName { get; init; } = ""; // new の初期化時だけセット可能

    public StoreConfig(string baseDir)
    {
        _baseDir = baseDir;
    }

    public string GetInfo() => $"{AppName} (保存先={_baseDir})";
}

// 【使い方1】record：with で一部だけ変えた別コピーを作り、値比較を確認する
Book original = new Book("こころ", 500);
Book discounted = original with { Price = 400 }; // original 自体は変わらない

Console.WriteLine("元の本: " + original);
Console.WriteLine("値引後: " + discounted);
// 出力:
// 元の本: Book { Title = こころ, Price = 500 }
// 値引後: Book { Title = こころ, Price = 400 }

Book sameBook = new Book("こころ", 500);
Console.WriteLine("同じ中身か (==): " + (original == sameBook));
// 出力: 同じ中身か (==): True

// 【使い方2】readonly record struct：値比較で同じキーとみなされる
BookKey key1 = new BookKey("こころ", "夏目漱石");
BookKey key2 = new BookKey("こころ", "夏目漱石");
Console.WriteLine("同じキーか (==): " + (key1 == key2));
// 出力: 同じキーか (==): True

// 【使い方3】class + readonly + init：初期化時だけ設定でき、その後は変更できない
StoreConfig config = new StoreConfig("books-data") { AppName = "BookApp" };
Console.WriteLine("設定: " + config.GetInfo());
// config.AppName = "別名"; // ← コンパイルエラー！（init プロパティは後から書き換え不可）
// 出力: 設定: BookApp (保存先=books-data)
```

- **つまずきやすい点**: 通常の `class` では `new Book("こころ", 500) == new Book("こころ", 500)` は別インスタンスのため `false` になります。`record` は中身で比べるため `true` になります。

---

### 1-2. 外へ渡す一覧を守りたい（`IReadOnlyList<T>`）

| 場面 | 使う型 |
|---|---|
| メソッドの中で要素を足していく作業用の一覧 | `List<T>` |
| メソッドの戻り値やプロパティで「外へ見せるだけ」の一覧 | `IReadOnlyList<T>` |

```csharp
using System;
using System.Collections.Generic;

// 【宣言】内部では List<string> で持ち、外へは IReadOnlyList<string> として見せる
public sealed class Shelf
{
    private readonly List<string> _titles = new List<string>();

    public IReadOnlyList<string> Titles => _titles;

    public void Add(string title)
    {
        _titles.Add(title);
    }
}

// 【使い方】Add メソッド経由でのみ追加でき、受け取る側は読むだけ
Shelf shelf = new Shelf();
shelf.Add("坊っちゃん");
shelf.Add("こころ");

IReadOnlyList<string> snapshot = shelf.Titles;
Console.WriteLine("件数: " + snapshot.Count + " / 0番目: " + snapshot[0]);
// 出力: 件数: 2 / 0番目: 坊っちゃん

// snapshot.Add("三四郎"); // ← コンパイルエラー！外からは書き換えられない
```

- **つまずきやすい点**: `IReadOnlyList<T>` は「外から `Add` できない窓口」ですが、中の `List<T>` 自体を `shelf.Add(...)` で変えると `snapshot` 側からも変わって見えます。完全に切り離したスナップショットを返したいときは `_titles.ToList()` で新しい一覧にして返します。

---

### 1-3. 絞り込み・変換・集計を短く書く（LINQ）

| やりたいこと | 基礎編 | 発展編（LINQ：`using System.Linq;`） |
|---|---|---|
| 条件に合うものだけ残す | `foreach` + `if` + `new List` | `.Where(x => 条件)` |
| 各要素を別の形に変える | `foreach` + `new List` | `.Select(x => 変換式)` |
| 並べ替える | 手動ソート | `.OrderBy(x => キー)` / `.OrderByDescending(...)` |
| 最初の1件を取る（なければ `null`） | `foreach` + `if` + `break` | `.FirstOrDefault(x => 条件)` |
| 合計・件数・存在チェック | 変数を作って `foreach` | `.Sum(...)` / `.Count(...)` / `.Any(...)` |

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

// 【宣言】対象データ（1-1 の Book record を使用）
List<Book> books = new List<Book>
{
    new Book("坊っちゃん", 400),
    new Book("こころ", 500),
    new Book("吾輩は猫である", 800)
};

// 【使い方1】500円以上の本を価格の安い順に並べ、書名の一覧にする
List<string> expensiveTitles = books
    .Where(b => b.Price >= 500)
    .OrderBy(b => b.Price)
    .Select(b => b.Title)
    .ToList(); // ToList() でここで1回だけ確定させる

Console.WriteLine("500円以上: " + string.Join(", ", expensiveTitles));
// 出力: 500円以上: こころ, 吾輩は猫である

// 【使い方2】合計金額・条件に合う1件・存在チェック
int total = books.Sum(b => b.Price);
Book? found = books.FirstOrDefault(b => b.Title == "こころ");
bool hasOver1000 = books.Any(b => b.Price >= 1000);

Console.WriteLine($"合計={total}円 / 検索結果={found?.Price}円 / 1000円以上あり={hasOver1000}");
// 出力: 合計=1700円 / 検索結果=500円 / 1000円以上あり=False
```

- **つまずきやすい点**: `Where` や `Select` は書いた時点ではまだ実行されず（遅延実行）、`ToList()` や `foreach` の時点で実行されます。複数回使う結果は `.ToList()` で一度確定させます。途中に複雑な分岐やエラー処理が混ざる場合は、無理に LINQ にせず基礎編の `foreach` のほうが読みやすいです。

---

### 1-4. その場限りで2つ以上の値を返す（タプルと分解）

| 場面 | 選ぶ部品 |
|---|---|
| 呼び出した直後に2つに分けて使い切る（例：検査結果とエラー一覧） | タプル `(Book? Book, IReadOnlyList<string> Errors)` |
| 複数のクラスやテストへ何度も持ち回る | 名前付きの `record` |
| `if (...)` の条件にそのまま書きたい標準風の変換 | `bool` 戻り値 ＋ `out` 引数（`TryParse` パターン） |

```csharp
using System;
using System.Collections.Generic;

// 【宣言①：タプル】その場で分解して使い切る
public static class BookValidator
{
    public static (Book? Book, IReadOnlyList<string> Errors) Validate(string title, int price)
    {
        List<string> errors = new List<string>();
        string trimmed = title.Trim();
        if (trimmed.Length == 0) errors.Add("書名が空です。");
        if (price < 0) errors.Add("価格がマイナスです。");

        return errors.Count > 0 ? (null, errors) : (new Book(trimmed, price), errors);
    }
}

// 【宣言②：名前付き record】複数箇所へ持ち回る結果
public sealed record ImportSummary(int AddedCount, int SkippedCount);

public static class Importer
{
    public static ImportSummary Run(int total, int invalid)
        => new ImportSummary(total - invalid, invalid);
}

// 【宣言③：bool + out】if 文の条件に直接書く標準 TryParse 風
public static class PriceParser
{
    public static bool TryParseYen(string text, out int price)
    {
        return int.TryParse(text.Replace("円", ""), out price) && price >= 0;
    }
}

// 【使い方①】タプルをその場で2変数へ分解
var (ngBook, ngErrors) = BookValidator.Validate("  ", -10);
Console.WriteLine($"①タプル(NG): Book={ngBook?.Title ?? "なし"} / エラー={string.Join(" / ", ngErrors)}");
var (okBook, okErrors) = BookValidator.Validate("  こころ  ", 500);
Console.WriteLine($"①タプル(OK): Book={okBook?.Title}({okBook?.Price}円) / エラー数={okErrors.Count}");
// 出力:
// ①タプル(NG): Book=なし / エラー=書名が空です。 / 価格がマイナスです。
// ①タプル(OK): Book=こころ(500円) / エラー数=0

// 【使い方②】名前付き record として受け取り、別メソッドや画面へそのまま渡せる
ImportSummary summary = Importer.Run(total: 10, invalid: 2);
Console.WriteLine($"②record: 追加={summary.AddedCount}件 / スキップ={summary.SkippedCount}件");
// 出力: ②record: 追加=8件 / スキップ=2件

// 【使い方③】bool + out は if 文の条件にそのまま書ける
if (PriceParser.TryParseYen("500円", out int yen))
{
    Console.WriteLine($"③bool+out: パース成功={yen}円");
}
// 出力: ③bool+out: パース成功=500円
```

---

### 1-5. 失敗の伝え方を使い分ける（戻り値 vs 例外 ＋ 型分け）

まず**軸1（失敗をどう伝えるか：排他な2択）**を決め、入力検査の場面では**型分け（別軸の工夫）**を組み合わせて使います。

#### 軸1：失敗をどう伝えるか（2択）

| 失敗の種類 | 選ぶ方法 | 理由 |
|---|---|---|
| 入力ミスなど「普通に起きる失敗」 | **① 戻り値**（エラー一覧や `null`） | 呼び出し元がすぐ画面に理由を出せる |
| 処理の奥で起きた異常（重複登録・ファイル故障・DB障害） | **② 例外（`throw`）** | 途中の処理を一気に中断して境界の `catch` まで戻せる |

#### 組み合わせて使う工夫：検査前と検査済みを型で分ける

- 画面や CSV からの生データ（`BookInput`）と検査済みデータ（`BookDraft`）を別型にし、保存メソッドの引数を `BookDraft` だけにすると、**未検査データを誤って保存へ渡すミスをコンパイルエラーで防げる**。

```csharp
using System;
using System.Collections.Generic;
using System.IO;

// 【宣言】型分け（BookInput → BookDraft）＋ 戻り値での検査 ＋ 独自例外
public sealed record BookInput(string Title, string PriceText);
public sealed record BookDraft(string Title, int Price);

public sealed class DuplicateBookException : Exception
{
    public DuplicateBookException(string title)
        : base($"同じ書名がすでに登録されています: {title}") { }
}

public static class RegistrationFlow
{
    // ① 普通に起きる入力ミスは「戻り値」で返す
    public static (BookDraft? Draft, IReadOnlyList<string> Errors) Validate(BookInput input)
    {
        List<string> errors = new List<string>();
        string title = input.Title.Trim();
        if (title.Length == 0) errors.Add("書名が空です。");
        if (!int.TryParse(input.PriceText, out int price) || price < 0) errors.Add("価格が不正です。");
        return errors.Count > 0 ? (null, errors) : (new BookDraft(title, price), errors);
    }

    // ② 保存処理は検査済みの BookDraft しか受け取らない。処理の奥の異常は例外を投げる
    public static void Save(BookDraft draft, bool alreadyExists, bool diskBroken)
    {
        if (alreadyExists) throw new DuplicateBookException(draft.Title);
        if (diskBroken) throw new IOException("書き込み先ファイルが開けません。");
        Console.WriteLine($"保存成功: {draft.Title} ({draft.Price}円)");
    }
}

// 【使い方①：入力ミスは戻り値で受け取る】
BookInput badInput = new BookInput("", "abc");
// RegistrationFlow.Save(badInput, false, false); // ← コンパイルエラー！（BookInput は BookDraft に渡せない）

var (badDraft, badErrors) = RegistrationFlow.Validate(badInput);
Console.WriteLine($"①戻り値(NG): Draft={badDraft is not null} / 理由={string.Join(", ", badErrors)}");
// 出力: ①戻り値(NG): Draft=False / 理由=書名が空です。, 価格が不正です。

// 【使い方②：検査に通った BookDraft を保存し、例外と catch when の両方の枝を見る】
var (okDraft, _) = RegistrationFlow.Validate(new BookInput("こころ", "500"));

foreach (bool isDiskError in new[] { false, true })
{
    try
    {
        RegistrationFlow.Save(okDraft!, alreadyExists: !isDiskError, diskBroken: isDiskError);
    }
    catch (DuplicateBookException ex)
    {
        Console.WriteLine("②独自例外: " + ex.Message);
    }
    catch (Exception ex) when (ex is IOException or UnauthorizedAccessException)
    {
        Console.WriteLine("②catch when(I/O系): " + ex.Message);
    }
}
// 出力:
// ②独自例外: 同じ書名がすでに登録されています: こころ
// ②catch when(I/O系): 書き込み先ファイルが開けません。
```

---

### 1-6. テストで保存先を偽物に差し替える（`interface` とコンストラクタ注入）

| 受け取る相手 | 書く型 |
|---|---|
| テストのときに本物（DB・ファイル・ダイアログ）を偽物に差し替えたい | `interface` を作り、コンストラクタ引数で受け取る |
| テストでも本物をそのまま使う（純粋な計算クラスなど） | クラスのままでよい（不要な `interface` は作らない） |

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

// 【宣言①：差し替えたい相手には interface を切る】
public interface IBookRepository
{
    void Add(Book book);
    IReadOnlyList<Book> GetAll();
}

// 実装A：通常テスト用のメモリ保存
public sealed class InMemoryBookRepository : IBookRepository
{
    private readonly List<Book> _items = new List<Book>();
    public void Add(Book book) => _items.Add(book);
    public IReadOnlyList<Book> GetAll() => _items.ToList();
}

// 実装B：最初から1冊入っている状態のテスト用偽物
public sealed class SeededFakeRepository : IBookRepository
{
    private readonly List<Book> _items = new List<Book> { new Book("初期データ", 300) };
    public void Add(Book book) => _items.Add(book);
    public IReadOnlyList<Book> GetAll() => _items.ToList();
}

// 【宣言②：差し替え不要な純粋計算クラスは interface を作らずそのまま使う】
public sealed class TaxCalculator
{
    public int WithTax(int price) => (int)(price * 1.1m);
}

// 【宣言③：保存先は interface で受け取り、計算クラスはそのまま受け取る】
public sealed class BookAppService
{
    private readonly IBookRepository _repository;
    private readonly TaxCalculator _taxCalculator;

    public BookAppService(IBookRepository repository, TaxCalculator taxCalculator)
    {
        _repository = repository;
        _taxCalculator = taxCalculator;
    }

    public int AddAndGetTotalWithTax(string title, int price)
    {
        _repository.Add(new Book(title, price));
        return _repository.GetAll().Sum(b => _taxCalculator.WithTax(b.Price));
    }
}

// 【使い方】同じ BookAppService の中身を変えずに、渡す保存先だけ差し替えられる
TaxCalculator tax = new TaxCalculator();

BookAppService serviceA = new BookAppService(new InMemoryBookRepository(), tax);
Console.WriteLine("実装A（空から追加）税込合計: " + serviceA.AddAndGetTotalWithTax("こころ", 500) + "円");
// 出力: 実装A（空から追加）税込合計: 550円

BookAppService serviceB = new BookAppService(new SeededFakeRepository(), tax);
Console.WriteLine("実装B（初期1冊あり＋追加）税込合計: " + serviceB.AddAndGetTotalWithTax("こころ", 500) + "円");
// 出力: 実装B（初期1冊あり＋追加）税込合計: 880円
```

---

### 1-7. WPF の画面とロジックを分ける（MVVM の最小形）

基礎編では `MainWindow.xaml.cs` に直接 `TitleTextBox.Text` や `Click` 処理を書きました。画面が大きくなると、**「画面の状態と操作」を `ViewModel` クラスへ分離（MVVM）**します。

| 役割 | 基礎編 | 発展編（MVVM） |
|---|---|---|
| 画面の見た目（View） | `MainWindow.xaml`（`x:Name` と `Click`） | `MainWindow.xaml`（`Text="{Binding ...}"`、`Command="{Binding ...}"`） |
| 画面の状態・操作（ViewModel） | `.xaml.cs` の中に直書き | `MainViewModel` クラス（WPF の画面部品を知らないので単体テストできる） |
| 値が変わったことを画面へ通知 | `StatusTextBlock.Text = ...` と手動更新 | `INotifyPropertyChanged` で自動通知 |

```csharp
using System;
using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Runtime.CompilerServices;
using System.Windows.Input;

// 【宣言1】ボタンとつなぐ最小のコマンド部品
public sealed class RelayCommand : ICommand
{
    private readonly Action _execute;
    public RelayCommand(Action execute) => _execute = execute;

    public event EventHandler? CanExecuteChanged;
    public bool CanExecute(object? parameter) => true;
    public void Execute(object? parameter) => _execute();
}

// 【宣言2】画面部品に依存しない ViewModel
public sealed class MainViewModel : INotifyPropertyChanged
{
    private string _titleInput = "";
    private string _status = "件数: 0件";

    public event PropertyChangedEventHandler? PropertyChanged;

    public string TitleInput
    {
        get => _titleInput;
        set { _titleInput = value; OnPropertyChanged(); }
    }

    public string Status
    {
        get => _status;
        private set { _status = value; OnPropertyChanged(); }
    }

    public ObservableCollection<string> Titles { get; } = new ObservableCollection<string>();
    public ICommand AddCommand { get; }

    public MainViewModel()
    {
        AddCommand = new RelayCommand(AddBook);
    }

    private void AddBook()
    {
        string trimmed = TitleInput.Trim();
        if (trimmed.Length == 0)
        {
            Status = "書名を入力してください。";
            return;
        }

        Titles.Add(trimmed);
        TitleInput = "";
        Status = $"追加しました（合計: {Titles.Count}件）";
    }

    private void OnPropertyChanged([CallerMemberName] string? name = null)
        => PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(name));
}

// 【使い方】WPF 画面を開かなくても、コンソールやテストから ViewModel の動きを確認できる！
MainViewModel vm = new MainViewModel();
vm.TitleInput = "こころ";
vm.AddCommand.Execute(null);

Console.WriteLine($"画面のステータス: {vm.Status}");
Console.WriteLine($"画面の入力欄(クリア後): '{vm.TitleInput}'");
Console.WriteLine($"画面の一覧: {string.Join(", ", vm.Titles)}");
// 出力:
// 画面のステータス: 追加しました（合計: 1件）
// 画面の入力欄(クリア後): ''
// 画面の一覧: こころ
```

XAML 側は `DataContext = new MainViewModel();` をセットし、次のように結びます。

```xml
<TextBox Text="{Binding TitleInput, UpdateSourceTrigger=PropertyChanged}" />
<Button Content="追加" Command="{Binding AddCommand}" />
<TextBlock Text="{Binding Status}" />
<ListBox ItemsSource="{Binding Titles}" />
```

---

### 1-8. 非同期処理を途中で止められるようにする（`CancellationToken`）

| やりたいこと | 使う部品 |
|---|---|
| 時間がかかる非同期処理を、途中でキャンセルできるようにする | `CancellationToken` を引数に受け取り、中の `await` へそのまま渡す |
| 呼び出し元からキャンセルを発動する | `CancellationTokenSource`（`cts.Cancel()` または時間切れ指定） |

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

// 【宣言】キャンセルを受け取れる非同期メソッド
public static class SlowWorker
{
    public static async Task<int> CountAsync(int max, CancellationToken ct = default)
    {
        int done = 0;
        for (int i = 1; i <= max; i++)
        {
            await Task.Delay(100, ct); // キャンセルされたらここで OperationCanceledException が飛ぶ
            done = i;
            Console.WriteLine($"処理中: {done}/{max}");
        }
        return done;
    }
}

// 【使い方】250ms で自動キャンセルする設定で動かす
using CancellationTokenSource cts = new CancellationTokenSource(TimeSpan.FromMilliseconds(250));
try
{
    int finished = await SlowWorker.CountAsync(5, cts.Token);
    Console.WriteLine($"完了: {finished}件");
}
catch (OperationCanceledException)
{
    Console.WriteLine("途中でキャンセルされました。");
}
// 出力（目安）:
// 処理中: 1/5
// 処理中: 2/5
// 途中でキャンセルされました。
```

---

### 1-9. JSON からデータベースへ移行する（SQLite のパラメータ化とトランザクション）

JSON ファイル保存で困ってきたら（検索が重い・複数件を安全に同時更新したい）、`Microsoft.Data.Sqlite` パッケージで SQLite を使います。

| 守るべき基本 | 書き方 |
|---|---|
| 値を SQL 文字列へ直接つながない（SQL インジェクション防止） | `@title` などのパラメータ（`Parameters.Add("@title", SqliteType.Text)`）で型を明示して渡す |
| 複数の更新を「全部成功か、全部取り消し」にする | `BeginTransaction()` → `Commit()`（非同期では `BeginTransactionAsync` → `CommitAsync`） |

```csharp
using System;
using Microsoft.Data.Sqlite; // NuGet: Microsoft.Data.Sqlite

// 【使い方】メモリ上の SQLite でテーブル作成 → トランザクション挿入 → 検索して表示
using SqliteConnection connection = new SqliteConnection("Data Source=:memory:");
connection.Open();

using (SqliteCommand createCmd = connection.CreateCommand())
{
    createCmd.CommandText = "CREATE TABLE Books (Title TEXT NOT NULL, Price INTEGER NOT NULL);";
    createCmd.ExecuteNonQuery();
}

// トランザクションで2件まとめて登録する
using (SqliteTransaction tx = connection.BeginTransaction())
{
    using (SqliteCommand insertCmd = connection.CreateCommand())
    {
        insertCmd.Transaction = tx;
        insertCmd.CommandText = "INSERT INTO Books (Title, Price) VALUES (@title, @price);";
        SqliteParameter titleParam = insertCmd.Parameters.Add("@title", SqliteType.Text);
        SqliteParameter priceParam = insertCmd.Parameters.Add("@price", SqliteType.Integer);

        titleParam.Value = "坊っちゃん";
        priceParam.Value = 400;
        insertCmd.ExecuteNonQuery();

        titleParam.Value = "こころ";
        priceParam.Value = 500;
        insertCmd.ExecuteNonQuery();
    }
    tx.Commit();
}

// パラメータ付きで 500円以上を検索して表示する
using (SqliteCommand selectCmd = connection.CreateCommand())
{
    selectCmd.CommandText = "SELECT Title, Price FROM Books WHERE Price >= @minPrice;";
    selectCmd.Parameters.Add("@minPrice", SqliteType.Integer).Value = 500;

    using SqliteDataReader reader = selectCmd.ExecuteReader();
    while (reader.Read())
    {
        Console.WriteLine($"DB読込: {reader.GetString(0)} / {reader.GetInt32(1)}円");
    }
}
// 出力: DB読込: こころ / 500円
```

---

### 1-10. フォルダ分割と公開範囲の引き締め（機能単位・`internal`・`sealed`）

クラス宣言に付ける修飾子は、**独立した2つの軸を組み合わせて決めます**（例：`internal sealed class`、`public sealed class`）。どちらも実行時の計算ロジックを変えるものではなく、コンパイラに見張らせる安全柵です。

#### 軸1（排他・3択）：どこから見えてよいか（公開範囲）

| 修飾子 | 見える範囲 | イメージ |
|---|---|---|
| `public` | **どこからでも**使える（別プロジェクト `.csproj` からもOK） | 玄関（外のお客さんにも開いている） |
| `internal` | **同じプロジェクト（`.csproj`）の中だけ**で使える | 社員専用エリア（別プロジェクトからは見えない） |
| `private` | **そのクラス `{ ... }` の中だけ**で使える | 自分の机の引き出し |

#### 軸2（別軸・軸1と組み合わせて使う）：継承を禁止するか

| 修飾子 | 効果 | 組み合わせ例 |
|---|---|---|
| `sealed` あり | **継承（`:` で子クラスを作ること）を禁止**する（「子クラスは存在しない」と保証） | `internal sealed class`、`public sealed class` |
| `sealed` なし | 別クラスから継承できる（基底クラスにする予定があるときだけ外す） | `public class`、`internal class` |

#### 基礎編からの切り替え目安

| 項目 | 基礎編 | 発展編 |
|---|---|---|
| フォルダ構成 | ルートに並べる | 機能ごとに分ける（例：`Books/`・`Importing/`・`Data/`） |
| 型の公開範囲 | `public class` | アプリ内部の型は `internal`（同じプロジェクト内だけから見える） |
| 継承の禁止 | `class` | 継承する予定がないクラスには `sealed` を付けて意図を明確にする |

#### ① `public` / `internal` / `private` の動作（同じプロジェクト vs 別プロジェクト）

```csharp
using System;

// --- プロジェクトA（MyApp.csproj）の中に置くクラス ---
public class PublicBook
{
    public string Title { get; set; } = "こころ";  // どこからでも読める
    internal int Stock { get; set; } = 3;         // MyApp の中からだけ読める
    private int _cost = 200;                      // PublicBook の中からだけ読める

    public int GetProfit(int sellPrice)
    {
        return sellPrice - _cost; // 自分のクラスの中なので _cost を読める
    }
}

internal sealed class InternalHelper
{
    internal static string FormatLabel(string title, int stock)
    {
        return $"{title}（在庫: {stock}冊）";
    }
}

// 【使い方①：同じ MyApp プロジェクト内の別クラスから呼ぶ】
PublicBook book = new PublicBook();
Console.WriteLine("書名: " + book.Title);
Console.WriteLine("在庫: " + book.Stock);
Console.WriteLine("利益: " + book.GetProfit(500) + "円");
Console.WriteLine("ラベル: " + InternalHelper.FormatLabel(book.Title, book.Stock));
// Console.WriteLine(book._cost); // ← コンパイルエラー！（private は他クラスから見えない）
// 出力:
// 書名: こころ
// 在庫: 3
// 利益: 300円
// ラベル: こころ（在庫: 3冊）

// 【使い方②：別プロジェクト（OtherApp.csproj 等、ProjectReference で参照）から呼ぶ】
// PublicBook otherBook = new PublicBook();
// Console.WriteLine(otherBook.Title);            // OK（public）
// Console.WriteLine(otherBook.Stock);            // ← コンパイルエラー！（internal は別プロジェクトから見えない）
// InternalHelper.FormatLabel("こころ", 3);       // ← コンパイルエラー！（internal は別プロジェクトから見えない）
```

> **テストプロジェクトだけ例外的に `internal` を見せる仕組み**:
> アプリの `.csproj` に `<InternalsVisibleTo Include="MyApp.Tests" />` と1行書くと、テストプロジェクト（`MyApp.Tests`）からだけは `internal` の型やメソッドが見えるようになります。テストのためだけに本番クラスを `public` へ広げずに済みます。

#### ② `sealed` の動作（継承できる vs コンパイルエラーで止まる）

```csharp
using System;

// 【sealed なし】子クラスを作って引き継げる
public class Animal
{
    public string Name { get; set; } = "動物";
}

public class Dog : Animal // OK（Animal を継承）
{
    public string Speak() => $"{Name}: ワン！";
}

// 【sealed あり】継承をコンパイルエラーで禁止する
public sealed class SealedBook
{
    public string Title { get; set; } = "こころ";
}

// public class SpecialBook : SealedBook { }
// ↑ コンパイルエラー！（'SpecialBook': cannot derive from sealed type 'SealedBook'）

// 【使い方】
Dog dog = new Dog { Name = "ポチ" };
Console.WriteLine(dog.Speak());
// 出力: ポチ: ワン！

SealedBook sealedBook = new SealedBook();
Console.WriteLine("sealed クラスも普通に new して使える: " + sealedBook.Title);
// 出力: sealed クラスも普通に new して使える: こころ
```

---

## 第2章 省略した書き方 → 基礎編（省略しない形）の逆引き表

新しい C# のコードが読みにくい一番の原因は「省略記法」です。以下の表で、**省略形を見たら基礎編のフル表記に頭の中で戻せる**ようにします。

### 2-1. 省略記法・一覧早見表

| 省略した書き方 | 省略しない形（基礎編の形） | 動作上の注意点（完全に同じでない点） |
|---|---|---|
| `var list = new List<Book>();` | `List<Book> list = new List<Book>();` | 同じ。右辺から型をコンパイラが決めて固定する |
| `List<Book> list = new();` | `List<Book> list = new List<Book>();` | 同じ（左辺の型から右辺の型名を省く） |
| `List<Book> list = [];` | `List<Book> list = new List<Book>();` | 同じ（空のコレクション式） |
| `List<string> a = ["A", "B"];` | `List<string> a = new List<string> { "A", "B" };` | 同じ（要素入りのコレクション式） |
| `First(names)` | `First<string>(names)` | 同じ。引数に型 `T` が出る場合だけ `<string>` を省略可 |
| `int Double(int x) => x * 2;` | `int Double(int x) { return x * 2; }` | 同じ（1行の式形式メソッド） |
| `x => x.Price >= 500` | `delegate(Book x) { return x.Price >= 500; }` | 同じ（名前のない小さな関数＝ラムダ式） |
| `string s = $"価格: {price}円";` | `string s = "価格: " + price + "円";` | 同じ（文字列補間） |
| `name?.Trim()` | `name == null ? null : name.Trim()` | **違い**: `?.` は `name` を1回しか評価しない |
| `name ?? "未設定"` | `name != null ? name : "未設定"` | **違い**: `??` は `name` を1回しか評価しない |
| `name ??= "未設定";` | `if (name == null) { name = "未設定"; }` | 同じ（`null` のときだけ代入） |
| `if (x is null)` / `is not null` | `if (x == null)` / `x != null` | **違い**: `is null` は独自に上書きされた `==` 演算子の影響を受けない |
| `string label = n switch { 1 => "一", _ => "他" };` | `switch (n) { case 1: label = "一"; break; ... }` | `switch` 式は値をそのまま返せる（`_` は `default`） |
| `record Book(string Title, int Price);` | プロパティ＋コンストラクタ＋値比較＋`with`＋`ToString` を持つ型 | **違い**: 値による `==` 比較や `with` 式も自動生成される |
| `class Box(int size)` | `class Box { public Box(int size) { ... } }` | プライマリコンストラクタ（引数をクラス全体で使える） |
| `var (book, errors) = Validate(...);` | `var r = Validate(...); var book = r.Book; var errors = r.Errors;` | タプル分解。要らない値は `_` で捨てられる（`var (_, errors) = ...;`） |
| `namespace MyApp;` | `namespace MyApp { ...ファイル全体... }` | 同じ（ファイルスコープ `namespace`。字下げが1段減る） |
| `Console.WriteLine("Hi");`（先頭に直書き） | `class Program { static void Main(string[] args) { ... } }` | 同じ（トップレベルステートメント。1プロジェクト1ファイルだけ） |
| `using StreamWriter w = new(path);` | `using (StreamWriter w = new StreamWriter(path)) { ... }` | **違い**: `{ }` で囲まない代わりに、今いるブロック `{ }` の末尾で自動解放される |

---

### 2-2. よく迷う省略記法の「宣言＋使い方＋出力」確認集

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

---

## 次のステップ

ここまでで「素直に書く力（基礎編）」と「モダンな C# で綺麗に書き、省略記法も読む力（発展編）」がそろいました。
さらに **実務レベルの設計規律（`elysion-ii/dev-standards`）を当てるとコードがどう変わるか** を見比べたいときは、**[③ `dev-standards` 編（`03-dev-standards.md`）](./03-dev-standards.md)** へ進んでください。
