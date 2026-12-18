# C# アプリ作成の教科書 ③ `dev-standards` 編

> **この教科書のゴール**: [① 基礎編（`01-basics.md`）](./01-basics.md) と [② 発展編（`02-advanced.md`）](./02-advanced.md) のコードに、`elysion-ii/dev-standards`（**v5.0.1 時点**）の設計・実装ルール（`standard.md`・`dotnet.md`・`dotnet-client.md`・`values.md` 等）を適用すると **具体的にどこがどう変わるのか** を、同じ題材の3段階比較とルール別逆引きで理解すること。
>
> - **基準バージョン**: 本書は **`elysion-ii/dev-standards` v5.0.1 時点**のルールに基づいて書いています。以降のバージョンでルールが改定された場合は、最新の `dev-standards` を正としてください。
> - **前提**: 最初から `dev-standards` 準拠で書く必要はありません。まず基礎編で動くものを作り、「本番で壊れない設計に引き上げるとどうなるか」を見るときに開いてください。
> - **コードの見方**: すべてのコンソール題材に、宣言・作成・操作・`Console.WriteLine`（`// 出力: ...` 付き）を載せています。

---

## 目次

- [第1部 同じミニ機能の「基礎 → 発展 → dev-standards」3段階書き比べ](#第1部-同じミニ機能の基礎--発展--dev-standards3段階書き比べ)
  - [題材1：データ定義と入力チェック（書籍登録）](#題材1データ定義と入力チェック書籍登録)
  - [題材2：JSON ファイルの保存と読み込み（非同期 I/O・パス・原子的書き込み）](#題材2json-ファイルの保存と読み込み非同期-ioパス原子的書き込み)
  - [題材3：ビジネス判断と時刻の扱い（Functional Core と不要な抽象の排除）](#題材3ビジネス判断と時刻の扱いfunctional-core-と不要な抽象の排除)
  - [題材4：WPF 画面処理（可視性・仮想化・イベントからの委譲）](#題材4wpf-画面処理可視性仮想化イベントからの委譲)
- [第2部 `dev-standards` ルール → C# の書き方 逆引き表](#第2部-dev-standards-ルール--c-の書き方-逆引き表)
- [第3部 プロジェクト構成とビルド基盤の早見表](#第3部-プロジェクト構成とビルド基盤の早見表)

---

## 第1部 同じミニ機能の「基礎 → 発展 → `dev-standards`」3段階書き比べ

### 題材1：データ定義と入力チェック（書籍登録）

**やりたいこと**: 画面やコンソールから受け取った「書名（文字列）」と「価格（文字列）」を検査し、正しければ登録用データを作り、不正なら理由の一覧を返す。

| 観点 | ① 基礎編 | ② 発展編 | ③ `dev-standards` 準拠 |
|---|---|---|---|
| 型の公開範囲 | `public class` | `public sealed record` | `internal sealed record`（Exe の型は `internal`） |
| 名前空間 | `namespace MyApp { ... }` | 同左またはファイルスコープ | ファイルスコープ `namespace MyApp.Books;` 必須 |
| 検査前／検査済み | 同じ `Book` にそのまま入れる | 検査メソッドが `Book?` を返す | **型を分ける**（`BookInput` → `BookDraft`） |
| 数値の型・パース | `int` / `int.TryParse` | 同左 | 金額は **`decimal`**、機械パースは **`CultureInfo.InvariantCulture`** |
| マジックナンバー | `200` をそのまま書く | 同左 | 所有クラスの **`internal const`** に切り出す |
| `var` の使い方 | 使わない | 何でも `var` | 右辺に型名がある `new T(...)` / キャストだけ `var`、それ以外は明示型 |

#### ① 基礎編（省略なしの最小構成）

```csharp
using System;
using System.Collections.Generic;

namespace MyApp
{
    public class Book
    {
        public string Title { get; set; }
        public int Price { get; set; }

        public Book(string title, int price)
        {
            Title = title;
            Price = price;
        }
    }

    public class BookChecker
    {
        public static List<string> Check(string title, string priceText, out Book? book)
        {
            List<string> errors = new List<string>();
            string trimmed = title.Trim();
            int price;

            if (trimmed.Length == 0 || trimmed.Length > 200)
            {
                errors.Add("書名は1〜200文字で入力してください。");
            }
            if (!int.TryParse(priceText, out price) || price < 0)
            {
                errors.Add("価格は0以上の整数で入力してください。");
            }

            if (errors.Count > 0)
            {
                book = null;
                return errors;
            }

            book = new Book(trimmed, price);
            return errors;
        }
    }
}

// 【使い方】
Book? b;
List<string> errs = BookChecker.Check("  こころ  ", "500", out b);
Console.WriteLine("エラー数=" + errs.Count + " / 書名=" + b!.Title + " / 価格=" + b.Price);
// 出力: エラー数=0 / 書名=こころ / 価格=500
```

#### ② 発展編（モダンな C#）

```csharp
using System;
using System.Collections.Generic;

public sealed record Book(string Title, int Price);

public static class BookValidator
{
    public static (Book? Book, IReadOnlyList<string> Errors) Validate(string title, string priceText)
    {
        var errors = new List<string>();
        var trimmed = title.Trim();

        if (trimmed.Length is 0 or > 200)
        {
            errors.Add("書名は1〜200文字で入力してください。");
        }
        if (!int.TryParse(priceText, out var price) || price < 0)
        {
            errors.Add("価格は0以上の整数で入力してください。");
        }

        return errors.Count > 0 ? (null, errors) : (new Book(trimmed, price), errors);
    }
}

// 【使い方】
var (book, errors) = BookValidator.Validate("  こころ  ", "500");
Console.WriteLine($"エラー数={errors.Count} / 結果={book}");
// 出力: エラー数=0 / 結果=Book { Title = こころ, Price = 500 }
```

#### ③ `dev-standards` 準拠

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;

namespace MyApp.Books; // NAMESPACE: ファイルスコープ＋フォルダ構成と一致

// VISIBILITY: アプリの型は internal。継承しないので sealed
// External Input / Enforce Invariants: 検査前の生入力（BookInput）と検査済み（BookDraft）を別型にする
internal sealed record BookInput(string Title, string PriceText);
internal sealed record BookDraft(string Title, decimal Price);

internal static class BookInputValidator
{
    // CONSTANTS: 意味のある上限値は所有クラスに定数として持つ
    internal const int TitleMaxLength = 200;

    internal static (BookDraft? Draft, IReadOnlyList<string> Errors) Validate(BookInput input)
    {
        // VAR: 右辺に型名がある new だけ var 可（明示型でも可）
        var errors = new List<string>();
        string title = input.Title.Trim(); // メソッド呼び出しの戻り値は明示型

        if (title.Length == 0 || title.Length > TitleMaxLength)
        {
            errors.Add($"書名は1〜{TitleMaxLength}文字で入力してください。");
        }

        // VALUES: 金額は decimal、機械パースは CultureInfo.InvariantCulture を明示
        bool parsed = decimal.TryParse(
            input.PriceText.Trim(),
            NumberStyles.Integer,
            CultureInfo.InvariantCulture,
            out decimal price);

        if (!parsed || price < 0m)
        {
            errors.Add("価格は0以上の整数で入力してください。");
        }

        if (errors.Count > 0)
        {
            return (null, errors);
        }

        return (new BookDraft(title, price), errors);
    }
}

// 【使い方】NG入力とOK入力を通して値を確認する
var ngInput = new BookInput("   ", "-50");
(BookDraft? ngDraft, IReadOnlyList<string> ngErrors) = BookInputValidator.Validate(ngInput);
Console.WriteLine($"NG: Draft={ngDraft is not null} / エラー={string.Join(" / ", ngErrors)}");
// 出力: NG: Draft=False / エラー=書名は1〜200文字で入力してください。 / 価格は0以上の整数で入力してください。

var okInput = new BookInput("  こころ  ", "500");
(BookDraft? okDraft, IReadOnlyList<string> okErrors) = BookInputValidator.Validate(okInput);
Console.WriteLine($"OK: Title={okDraft!.Title} / Price={okDraft.Price} / エラー数={okErrors.Count}");
// 出力: OK: Title=こころ / Price=500 / エラー数=0
```

- **なぜここまでやるか**: 以降の保存処理が `BookDraft` しか受け取らないようにすると、「入力チェックを通っていない生データ」を誤って DB やファイルへ渡すバグが **コンパイル時点で不可能** になります。

---

### 題材2：JSON ファイルの保存と読み込み（非同期 I/O・パス・原子的書き込み）

**やりたいこと**: 本の一覧を JSON ファイルへ保存し、読み戻す。

| 観点 | ① 基礎編 | ② 発展編 | ③ `dev-standards` 準拠 |
|---|---|---|---|
| 保存パス | `"books.json"` や `Path.GetTempPath()` | 同左 | **`AppContext.BaseDirectory` または `Environment.GetFolderPath(...)` 起点**（`CurrentDirectory` は禁止） |
| 同期 / 非同期 | 同期 `File.WriteAllText` | 非同期 `File.WriteAllTextAsync` | 非同期 BCL I/O ＋ **`CancellationToken ct = default`** 伝播 |
| 書き込みの安全性 | 既存ファイルへ直接上書き | 同左 | **一時ファイルへ書いてから `File.Move(..., overwrite: true)` で原子的置換**（途中クラッシュで壊れない） |
| 文字コード | 省略（既定任せ） | 省略 | **`new UTF8Encoding(false, throwOnInvalidBytes: true)`** を明示（不正バイトを黙って壊さない） |
| JSON 復元 | `JsonSerializer.Deserialize<T>` | 同左 | 具象 DTO 型へのデシリアライズのみ（多態デシリアライズ禁止） |

#### ① 基礎編（省略なしの最小構成：同期・相対パス・直接上書き）

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Text.Json;

// 【使い方】相対パスに同期で書いて、そのまま読み戻す
string path = "books.json"; // 作業フォルダに依存する相対パス
List<BookDto> toSave = new List<BookDto>();
toSave.Add(new BookDto("坊っちゃん", 400m));
toSave.Add(new BookDto("こころ", 500m));

string json = JsonSerializer.Serialize(toSave);
File.WriteAllText(path, json); // 途中で落ちるとファイルが壊れる恐れあり

string loadedJson = File.ReadAllText(path);
List<BookDto>? loaded = JsonSerializer.Deserialize<List<BookDto>>(loadedJson);
Console.WriteLine("基礎 読込件数=" + loaded!.Count + " / 先頭=" + loaded[0].Title);
// 出力: 基礎 読込件数=2 / 先頭=坊っちゃん
```

#### ② 発展編（非同期化：ただしパス基準・原子的置換・キャンセル伝播はまだなし）

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Text.Json;

// 【使い方】非同期メソッドで保存・読み込み（キャンセルや原子的置換は未対応）
string path = Path.Combine(Path.GetTempPath(), "books.json");
var toSave = new List<BookDto> { new("坊っちゃん", 400m), new("こころ", 500m) };
var options = new JsonSerializerOptions { WriteIndented = true };

string json = JsonSerializer.Serialize(toSave, options);
await File.WriteAllTextAsync(path, json);

string loadedJson = await File.ReadAllTextAsync(path);
var loaded = JsonSerializer.Deserialize<List<BookDto>>(loadedJson, options) ?? [];
Console.WriteLine($"発展 読込件数={loaded.Count} / 先頭={loaded[0].Title}");
// 出力: 発展 読込件数=2 / 先頭=坊っちゃん
```

#### ③ `dev-standards` 準拠

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Text;
using System.Text.Json;
using System.Threading;
using System.Threading.Tasks;

namespace MyApp.Data;

// VISIBILITY: System.Text.Json がバインドする DTO プロパティだけ public にする
internal sealed record BookDto(string Title, decimal Price);

internal sealed class BookJsonRepository
{
    // FILEEX: 不正なバイト列を黙って置き換えず例外で止める厳格な UTF-8
    private static readonly Encoding s_strictUtf8 =
        new UTF8Encoding(encoderShouldEmitUTF8Identifier: false, throwOnInvalidBytes: true);

    private static readonly JsonSerializerOptions s_jsonOptions = new JsonSerializerOptions
    {
        WriteIndented = true
    };

    private readonly string _filePath;

    // FILEPATH: 作業ディレクトリに依存させず、明示的な基準フォルダ（LocalApplicationData 等）からパスを組み立てる
    internal BookJsonRepository(string appDataDirectory)
    {
        _filePath = Path.Combine(appDataDirectory, "books.json");
    }

    // ASYNC / CANCEL: 非同期 I/O はすべて CancellationToken = default を受け取って下へ渡す
    internal async Task SaveAsync(IReadOnlyList<BookDto> books, CancellationToken ct = default)
    {
        string? directory = Path.GetDirectoryName(_filePath);
        if (directory is not null)
        {
            Directory.CreateDirectory(directory);
        }

        string json = JsonSerializer.Serialize(books, s_jsonOptions);

        // Writes That Hold Together: 一時ファイルへ書き切ってから原子的置換する
        string tempPath = _filePath + "." + Guid.NewGuid().ToString("N") + ".tmp";
        try
        {
            await File.WriteAllTextAsync(tempPath, json, s_strictUtf8, ct);
            File.Move(tempPath, _filePath, overwrite: true);
        }
        catch
        {
            // 途中で失敗してもゴミの一時ファイルを残さない（クリーンアップはキャンセル不可）
            if (File.Exists(tempPath))
            {
                File.Delete(tempPath);
            }
            throw; // Failure Handling: 握りつぶさず境界へ伝える
        }
    }

    internal async Task<IReadOnlyList<BookDto>> LoadAsync(CancellationToken ct = default)
    {
        if (!File.Exists(_filePath))
        {
            return Array.Empty<BookDto>();
        }

        string json = await File.ReadAllTextAsync(_filePath, s_strictUtf8, ct);
        // DESERIALIZE: 具象型 List<BookDto> へ明示的にデシリアライズ
        List<BookDto>? items = JsonSerializer.Deserialize<List<BookDto>>(json, s_jsonOptions);
        return items ?? new List<BookDto>();
    }
}

// 【使い方】安全な基準パスで保存 → 読み戻して値を確認する
string baseDir = Path.Combine(
    Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData),
    "MyAppSample");
var repo = new BookJsonRepository(baseDir);

IReadOnlyList<BookDto> toSave = new List<BookDto>
{
    new BookDto("坊っちゃん", 400m),
    new BookDto("こころ", 500m)
};

await repo.SaveAsync(toSave);
IReadOnlyList<BookDto> loaded = await repo.LoadAsync();
Console.WriteLine($"読込件数={loaded.Count} / 先頭={loaded[0].Title}({loaded[0].Price}円)");
// 出力: 読込件数=2 / 先頭=坊っちゃん(400円)
```

---

### 題材3：ビジネス判断と時刻の扱い（Functional Core と不要な抽象の排除）

**やりたいこと**: 「返却期限を過ぎている本だけを取り出し、延滞件数と対象書名を返す」。

| 観点 | ① 基礎編 | ② 発展編 | ③ `dev-standards` 準拠 |
|---|---|---|---|
| 現在日の取得 | 判断メソッドの中で `DateOnly.FromDateTime(DateTime.Today)` を直接呼ぶ | `IClock` のような自作インターフェースを切る | **外殻で日付を取り、純粋メソッドの引数 `DateOnly today` として渡す**（`CLOCK`） |
| インターフェース | 作らない | 何でも `interface` を作りがち | **差し替え要件が今ないなら作らない**（`Build for Current Requirements`） |
| 文字列比較 | `Contains("夏目")`（既定任せ） | 同左 | **`StringComparison.Ordinal`** を必ず明示（`STRING`） |
| LINQ の確定 | `foreach` | `IEnumerable<T>` のまま複数回なめる危険 | **`.ToList()` で1回だけ確定**し、クエリ内に副作用を書かない（`DEFERRED`） |

#### ① 基礎編（判断と現在時刻が混ざっている）

```csharp
using System;
using System.Collections.Generic;

public class LoanCheckerBasic
{
    public static List<string> FindOverdueTitles(List<LoanRecord> loans)
    {
        DateOnly today = DateOnly.FromDateTime(DateTime.Today); // 実行する日によって結果が変わる
        List<string> result = new List<string>();
        foreach (LoanRecord loan in loans)
        {
            if (loan.DueDate < today)
            {
                result.Add(loan.Title);
            }
        }
        return result;
    }
}

// 【使い方】実行当日の DateTime.Today に結果が依存してしまう
List<LoanRecord> sample = new List<LoanRecord>();
sample.Add(new LoanRecord("坊っちゃん", "Tanaka", new DateOnly(2020, 1, 1)));
List<string> titles = LoanCheckerBasic.FindOverdueTitles(sample);
Console.WriteLine("基礎 延滞件数=" + titles.Count + " / 先頭=" + titles[0]);
// 出力: 基礎 延滞件数=1 / 先頭=坊っちゃん
```

#### ② 発展編（自作 `IClock` を切りがち＋遅延 `IEnumerable` の2回列挙の危険が残る）

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

// テストのためにわざわざ自作インターフェース IClock を用意してしまう例
public interface IClock { DateOnly Today { get; } }
public sealed class FixedClock(DateOnly today) : IClock { public DateOnly Today => today; }

public sealed class LoanCheckerAdvanced(IClock clock)
{
    // IEnumerable<string> のまま返すと、呼び出し側で2回なめたときにクエリが2回走る
    public IEnumerable<string> FindOverdueTitles(IEnumerable<LoanRecord> loans)
    {
        var today = clock.Today;
        return loans.Where(l => l.DueDate < today).Select(l => l.Title);
    }
}

// 【使い方】
var checker = new LoanCheckerAdvanced(new FixedClock(new DateOnly(2026, 4, 5)));
var overdue = checker.FindOverdueTitles([new LoanRecord("坊っちゃん", "Tanaka", new DateOnly(2026, 4, 1))]);
Console.WriteLine($"発展 延滞件数={overdue.Count()} / 一覧={string.Join(", ", overdue)}"); // ← ここで2回列挙されている
// 出力: 発展 延滞件数=1 / 一覧=坊っちゃん
```

#### ③ `dev-standards` 準拠

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace MyApp.Loans;

internal sealed record LoanRecord(string Title, string Borrower, DateOnly DueDate);

// Functional Core: I/O も現在時刻取得もしない純粋な判断クラス。差し替え不要なので interface は作らない
internal static class OverduePolicy
{
    // CLOCK: 今日の日付は引数で受け取る → どの日でも同じ結果で即テストできる
    internal static IReadOnlyList<LoanRecord> FindOverdue(
        IReadOnlyList<LoanRecord> loans,
        DateOnly today,
        string? borrowerFilter = null)
    {
        IEnumerable<LoanRecord> query = loans.Where(loan => loan.DueDate < today);

        if (!string.IsNullOrWhiteSpace(borrowerFilter))
        {
            // STRING: 比較規則（Ordinal / OrdinalIgnoreCase）を必ず明示する
            query = query.Where(loan =>
                loan.Borrower.Contains(borrowerFilter, StringComparison.OrdinalIgnoreCase));
        }

        // DEFERRED: ここで .ToList() して1回だけ確定させる（CA1851 対策・呼び出し元での2回列挙を防ぐ）
        return query.ToList();
    }
}

// 【使い方】外殻（Shell）側で日付を決め、純粋な判断関数に渡して結果を見る
IReadOnlyList<LoanRecord> loans = new List<LoanRecord>
{
    new LoanRecord("坊っちゃん", "Tanaka", new DateOnly(2026, 4, 1)),
    new LoanRecord("こころ", "Sato", new DateOnly(2026, 4, 10)),
    new LoanRecord("三四郎", "tanaka", new DateOnly(2026, 4, 2))
};

DateOnly today = new DateOnly(2026, 4, 5); // 本番の外殻なら DateOnly.FromDateTime(DateTimeOffset.UtcNow.LocalDateTime) 等で取得
IReadOnlyList<LoanRecord> overdue = OverduePolicy.FindOverdue(loans, today, borrowerFilter: "tanaka");

Console.WriteLine($"基準日={today} / 延滞件数={overdue.Count}");
foreach (LoanRecord item in overdue)
{
    Console.WriteLine($" - {item.Title}（借主={item.Borrower}, 期限={item.DueDate}）");
}
// 出力:
// 基準日=2026/04/05 / 延滞件数=2
//  - 坊っちゃん（借主=Tanaka, 期限=2026/04/01）
//  - 三四郎（借主=tanaka, 期限=2026/04/02）
```

---

### 題材4：WPF 画面処理（可視性・仮想化・イベントからの委譲）

| 観点 | ① 基礎編 | ② 発展編（MVVM） | ③ `dev-standards` 準拠（`dotnet-client.md` + `standard.md`） |
|---|---|---|---|
| XAML クラスの公開範囲 | `public partial class` | `public partial class` | **`x:ClassModifier="internal"`** ＋ **`internal partial class`**（`XAML-VISIBILITY`） |
| コンストラクタ | `public MainWindow()` | 同左 | `StartupUri` で XAML が直接作る Window は `public` 引数なしコンストラクタを維持 |
| 一覧のレイアウト | `<StackPanel>` の中に `<ListBox>` | 同左になりがち | **`Grid` の `*` 行に置き、`ScrollViewer` や縦 `StackPanel` の中へ絶対に入れない**（`VIRTUALIZATION`：大量件数でも UI 仮想化が効く） |
| UI イベントハンドラ | ハンドラ内に判断・保存を直書き | `ICommand` で ViewModel へ | 判断を UI ハンドラに書かず委譲し、`async void` を使う場合は内部で全例外を捕まえ、安全な日本語メッセージへ変換して表示＋最小範囲で `VSTHRD100` 抑制 |

- **① 基礎編の全体コード**: [01-basics.md 第5章](./01-basics.md#第5章-画面付きアプリwpfへつなぐ)（`public partial class`・`StackPanel`＋`ListBox`・`Click` ハンドラ内に直書き）
- **② 発展編の全体コード**: [02-advanced.md 1-7](./02-advanced.md#1-7-wpf-の画面とロジックを分けるmvvm-の最小形)（`ViewModel`・`Binding`・`ICommand` へ分離）
- **③ 以下が `dev-standards` 準拠の形**: ①②に加えて、`x:ClassModifier="internal"`・`Grid` の `*` 行配置（仮想化保護）・`async void` での例外保護＋最小範囲 `VSTHRD100` 抑制を適用します。

#### ③ `dev-standards` 準拠の XAML 骨格（`MainWindow.xaml`）

```xml
<Window x:Class="MyWpfApp.MainWindow"
        x:ClassModifier="internal"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="ミニ蔵書メモ" Height="480" Width="640">
    <!-- VIRTUALIZATION: 縦 StackPanel ではなく Grid の * 行に一覧を置くことで仮想化を保つ -->
    <Grid Margin="16">
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto" />
            <RowDefinition Height="Auto" />
            <RowDefinition Height="*" />
        </Grid.RowDefinitions>

        <StackPanel Grid.Row="0" Orientation="Horizontal" Margin="0,0,0,8">
            <TextBox Width="220" Text="{Binding TitleInput, UpdateSourceTrigger=PropertyChanged}" Margin="0,0,8,0" />
            <Button Content="追加" Width="80" Command="{Binding AddCommand}" />
        </StackPanel>

        <TextBlock Grid.Row="1" Text="{Binding Status}" Margin="0,0,0,8" />

        <DataGrid Grid.Row="2"
                  ItemsSource="{Binding Books}"
                  AutoGenerateColumns="False"
                  IsReadOnly="True">
            <DataGrid.Columns>
                <DataGridTextColumn Header="書名" Binding="{Binding Title}" Width="*" />
                <DataGridTextColumn Header="価格" Binding="{Binding Price}" Width="100" />
            </DataGrid.Columns>
        </DataGrid>
    </Grid>
</Window>
```

#### ③ `dev-standards` 準拠のコードビハインド（`MainWindow.xaml.cs`）

```csharp
using System;
using System.Diagnostics.CodeAnalysis;
using System.Windows;

namespace MyWpfApp;

// XAML-VISIBILITY: XAML 側の x:ClassModifier="internal" と一致させる
internal partial class MainWindow : Window
{
    // XAML の StartupUri から Activator.CreateInstance で作られるためコンストラクタは public
    public MainWindow()
    {
        InitializeComponent();
        DataContext = new MainViewModel();
    }

    // ASYNC: フレームワークが void を強制するイベントで async void を使う場合の最小形
    [SuppressMessage(
        "Usage",
        "VSTHRD100:Avoid async void methods",
        Justification = "WPF RoutedEventHandler requires void return signature.")]
    private async void Window_Loaded(object sender, RoutedEventArgs e)
    {
        try
        {
            if (DataContext is MainViewModel vm)
            {
                await vm.InitializeAsync();
            }
        }
        catch (Exception)
        {
            // Failure Handling: 生の例外メッセージや内部パスをユーザーへそのまま見せない
            MessageBox.Show(
                "初期データの読み込みに失敗しました。ログを確認してください。",
                "エラー",
                MessageBoxButton.OK,
                MessageBoxImage.Error);
        }
    }
}
```

---

## 第2部 `dev-standards` ルール → C# の書き方 逆引き表

| ルール（出典） | 守るもの | やりがちな書き方（NG） | `dev-standards` 準拠（OK） | チェック |
|---|---|---|---|---|
| **NAMESPACE** (`dotnet.md`) | 字下げを減らしフォルダと論理名を一致 | `namespace A { ... }` / フォルダと別の名前空間 | ファイルスコープ `namespace MyApp.Books;`（フォルダ一致） | ビルドエラー (`IDE0161`, `IDE0130`) |
| **VISIBILITY** (`dotnet.md`) | 意図しない依存の広がりを防ぐ | Exe で `public class` / 修飾子省略 | `internal sealed class`・全宣言に明示修飾子・テストには `<InternalsVisibleTo>` | ビルドエラー (`CA1515`, `IDE0040`)＋AUDIT |
| **VAR** (`dotnet.md`) | IDE 外のレビューでも型を取り違えない | `var items = GetItems();` | `var list = new List<Book>();` だけ `var`、メソッド戻り値は明示型 | AUDIT（`.editorconfig` 提案） |
| **UNUSED** (`dotnet.md`) | 死んだコードを残さない | 使わない引数・フィールド・ローカル変数 | 使わなくなったら即削除（外部契約固定の引数のみ理由付き抑制） | ビルドエラー (`IDE0051`/`52`/`60`, `CS0168`) |
| **ASYNC** (`dotnet.md`) | デッドロック・UI フリーズ防止 | `.Result` / `.Wait()` / `await` のない `async` | 非同期 BCL I/O を `await`、同期実装は `Task.FromResult` | ビルドエラー (`VSTHRD002`/`100`, `CS1998`) |
| **CANCEL** (`dotnet.md`) | 途中で安全に止められる | `Task LoadAsync()`（トークンなし） | `Task LoadAsync(CancellationToken ct = default)` を下まで伝播 | AUDIT |
| **DEFERRED** (`dotnet.md`) | LINQ の2回実行・副作用事故を防ぐ | `Select` の中で保存・ログ、`IEnumerable` を2回ループ | クエリに副作用を書かず、`.ToList()` で1回確定、`try` は確定箇所を囲む | ビルドエラー (`CA1851`)＋AUDIT |
| **STRING** (`dotnet.md`) | OS の言語設定差によるバグを防ぐ | `name.StartsWith("A")` | `name.StartsWith("A", StringComparison.Ordinal)` | AUDIT |
| **FILEPATH** (`dotnet.md`) | 起動元の作業フォルダ差で壊れない | `Directory.GetCurrentDirectory()` / `"data.json"` | `AppContext.BaseDirectory` または `Environment.GetFolderPath(...)` 起点 | ビルドエラー (`RS0030` via `BannedSymbols.txt`)＋AUDIT |
| **VALUES** (`values.md` / `dotnet.md`) | 金額誤差・時差ズレ・ロケール差を防ぐ | 金額に `double`、日付に `DateTime.Now`、`decimal.Parse(s)` | 金額は `decimal`＋`MidpointRounding`、日付は `DateOnly`、時刻は UTC/`DateTimeOffset`、機械変換は `CultureInfo.InvariantCulture` | AUDIT |
| **DB** (`dotnet.md`) | SQL インジェクションと暗黙型変換を防ぐ | SQL 文字列連結、`Parameters.AddWithValue` | `@param` ＋ `SqliteType` / `SqlDbType` とサイズを明示 | AUDIT |
| **Failure Handling** (`standard.md`) | 黙殺や内部情報漏えいを防ぐ | 空の `catch { }` / `MessageBox.Show(ex.ToString())` | 境界で1回ログ記録し、ユーザーには安全な案内文と次の行動を表示 | AUDIT |
| **Comments** (`dotnet.md`) | 嘘になるコメントを増やさない | 処理を日本語で言い換えるコメント、アプリ内部の `/// <summary>` | 「なぜこの制約・順序が今必要か」だけを `//` で書く | AUDIT |
| **XAML-VISIBILITY / VIRTUALIZATION** (`dotnet-client.md`) | WPF の可視性統一と大量一覧の性能維持 | `public` な Window、`ScrollViewer` 内の `DataGrid` | `x:ClassModifier="internal"`、`Grid` の `*` 行に `DataGrid` | ビルドエラー (`CA1515`)＋AUDIT |

---

## 第3部 プロジェクト構成とビルド基盤の早見表

`dev-standards` はコードの書き方だけでなく、**「ミスをビルド時に自動で止める仕組み」**と**「変更しやすいフォルダ構成」**をセットにします。

### 3-1. フォルダ構成（技術レイヤーではなく、ビジネス機能で分ける）

```text
MyApp/
├── Directory.Build.props     # 全プロジェクト共通のビルド厳格設定・バージョン唯一の定義元
├── .editorconfig             # フォーマット・命名・診断レベルの唯一の定義元
├── BannedSymbols.txt         # 禁止 API リスト（CurrentDirectory 等を RS0030 でビルドエラー化）
├── MyApp/
│   ├── MyApp.csproj          # <InternalsVisibleTo Include="MyApp.Tests" /> を設定
│   ├── Books/                # ← 「書籍」機能でまとめる（Book・Validator・Repository 等）
│   ├── Loans/                # ← 「貸出」機能でまとめる
│   └── Data/                 # ← 機能横断の共有基盤（DB接続・マイグレーション等）
└── MyApp.Tests/
    └── Books/
        └── BookInputValidatorTests.cs
```

- `ViewModels/`・`Services/`・`Repositories/` のように技術レイヤーで分けると、1つの機能を変えるたびに複数フォルダを行き来することになります。**一緒に変わるものを同じ機能フォルダに置く**のが `standard.md`（Code Organization）の基本です。

### 3-2. ビルド基盤ファイルが守ってくれること

| ファイル | 中に入っている主な仕組み | これがあると何が助かるか |
|---|---|---|
| `Directory.Build.props` | `AnalysisLevel=latest-recommended`、`EnforceCodeStyleInBuild=true`、`TreatWarningsAsErrors=true`、`NuGetAudit`、`<Version>` | 警告をすべてビルドエラーにし、危険な書き方・脆弱パッケージ・バージョン分散を自動で止める |
| `Directory.Build.props`（パッケージ） | `Microsoft.VisualStudio.Threading.Analyzers`、`Microsoft.CodeAnalysis.BannedApiAnalyzers` | `.Result` のブロック（`VSTHRD002`）や禁止 API 呼び出し（`RS0030`）をビルド時に検出 |
| `.editorconfig` | ファイルスコープ `namespace`、`CA1515`、`IDE0040`、`IDE0051/52/60`、`CA1851`、インデント・改行規則 | `dotnet format --verify-no-changes` で表記ゆれゼロを機械保証 |
| `BannedSymbols.txt` | `Directory.GetCurrentDirectory`、`Environment.CurrentDirectory` | 作業ディレクトリ依存のパス事故をどのファイルでもビルドエラーで阻止 |
| `MyApp.csproj` | `<InternalsVisibleTo Include="MyApp.Tests" />` | テストのためだけに本番クラスを `public` に広げずに済む |
| テストクラス（xUnit） | クラスは `public`、テストメソッドは `internal`、命名は `Method_Scenario_ExpectedResult`、`[Trait("Requirement", "...")]` | 失敗ログだけで「何を・どの条件で・どう期待したか」が1行で分かる |

---

## 4冊の使い分けまとめ

1. **まず動くものを作るとき** → [① 基礎編（`01-basics.md`）](./01-basics.md)
2. **動くコードを綺麗に直したいとき** → [② 発展編（`02-advanced.md`）](./02-advanced.md)
3. **実務規律（`elysion-ii/dev-standards`）に沿って壊れにくく仕上げたいとき** → **③ 本書（`03-dev-standards.md`）**
4. **他人のコードの記号・宣言枠・暗黙ルール・省略記法を読みたいとき** → [④ 読み方編（`04-reading.md`）](./04-reading.md)
