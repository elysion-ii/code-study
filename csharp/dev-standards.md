[← C# 教科書の目次へ戻る](./README.md)

# C# アプリ作成の教科書 ④ `dev-standards` 編（`v6.0.0` 準拠）

> **この教科書のゴール**: [基礎編（`basics/`）](./basics/01-setup.md) と [発展編（`advanced/`）](./advanced/01-immutability.md) のコードに、`elysion-ii/dev-standards`（**v6.0.0**）の設計・実装ルール（`standard.md`・`dotnet.md`・`dotnet-client.md`・`values.md`・`testing.md`）を当てると **どこがどう変わるか** を理解すること。

---

## 第1部 同じ題材の3段階比較（基礎 → 発展 → `v6.0.0` 準拠）

題材：**「書籍の税込計算と保存記録を作る」**（時刻・丸め・文字比較・公開範囲・非同期・キャンセルがどう変わるか）

### 段階1：基礎編の書き方（まず動く最小構成）

- 公開範囲は `public`、時刻は中で直接 `DateTime.Now`、丸め方は `(int)` 切り捨て任せ、`CancellationToken` なし。

### 段階2：発展編の書き方（壊れにくく整理）

- `record`・`IReadOnlyList<T>`・`internal sealed`・`CancellationToken ct = default` を導入。

### 段階3：`dev-standards` v6.0.0 準拠の書き方

| 変えた点 | `v6.0.0` のルール ID | 何が良くなるか |
|---|---|---|
| ファイルスコープ `namespace`（`namespace MyApp;`） | `NAMESPACE` | ファイル全体の字下げを1段減らし、フォルダ構成と一致させる |
| 実行アプリ内の型を `internal sealed`、メンバーに修飾子明記 | `VISIBILITY` | 意図しない外部公開・継承を防ぎ、IDE 任せの暗黙 `private` をなくす |
| 現在時刻に `TimeProvider` を使い、UTC で記録 | `CLOCK` / `values.md` | テストで時刻を固定でき、タイムゾーンずれを防ぐ |
| 金額の丸め方を `Math.Round(..., MidpointRounding.AwayFromZero)` で明記 | `values.md` | 言語の既定（偶数丸め等）に頼らず仕様どおりに計算できる |
| 文字比較に `StringComparison.OrdinalIgnoreCase` を明示 | `STRING` | OS の言語設定（ロケール）による比較結果の揺れを防ぐ |
| すべての非同期 I/O に `CancellationToken ct = default` を受け渡す | `CANCEL` | 呼び出し側から途中で安全にキャンセルできる |
| `var` は右辺に型名がある `new T(...)` 等に限定、他は明示型 | `VAR` | エディタなしでも変数の型がソース上でひと目でわかる |

```csharp
using System;
using System.Globalization;
using System.Threading;
using System.Threading.Tasks;

namespace MyApp;

internal sealed record BookPriceQuote(
    string Title,
    int TaxIncludedYen,
    DateTimeOffset QuotedAtUtc);

internal sealed class BookQuoteService
{
    private const decimal TaxRate = 0.10m;
    private readonly TimeProvider _timeProvider;

    internal BookQuoteService(TimeProvider timeProvider)
    {
        _timeProvider = timeProvider;
    }

    internal async Task<BookPriceQuote> CreateQuoteAsync(
        string title,
        decimal basePriceYen,
        CancellationToken ct = default)
    {
        // 非同期 I/O を模擬（受け取った ct を必ず先へ渡す）
        await Task.Delay(10, ct);

        // 文字列比較は必ず StringComparison を明示する
        string normalizedTitle = title.Trim();
        if (normalizedTitle.Equals("FREE", StringComparison.OrdinalIgnoreCase))
        {
            return new BookPriceQuote(normalizedTitle, 0, _timeProvider.GetUtcNow());
        }

        // お金の丸め方は仕様に合わせて明示する（四捨五入: AwayFromZero）
        decimal exactTotal = basePriceYen * (1m + TaxRate);
        int rounded = (int)Math.Round(exactTotal, 0, MidpointRounding.AwayFromZero);

        return new BookPriceQuote(normalizedTitle, rounded, _timeProvider.GetUtcNow());
    }
}

public class Program
{
    public static async Task Main(string[] args)
    {
        BookQuoteService service = new BookQuoteService(TimeProvider.System);
        BookPriceQuote quote = await service.CreateQuoteAsync("こころ", 505m);

        // 機械向けの出力はカルチャ非依存（InvariantCulture / ISO 8601）
        string output = string.Create(
            CultureInfo.InvariantCulture,
            $"{quote.Title} / {quote.TaxIncludedYen}円 / {quote.QuotedAtUtc:O}");
        Console.WriteLine("見積: " + output.Substring(0, output.IndexOf(" / 20", StringComparison.Ordinal)));
    }
}
// 出力: 見積: こころ / 556円
```

---

## 第2部 `dev-standards` v6.0.0 ルール別逆引き表

`elysion-ii/dev-standards` **v6.0.0**（`dotnet.md`・`dotnet-client.md`・`values.md`・`testing.md`）の主なルール一覧です（項目別の確認表）。

| ルール ID / 出典 | ルールの内容 | なぜ必要か |
|---|---|---|
| `NAMESPACE` / `ORG` | ファイルスコープ `namespace X;` を使い、1ファイル1トップレベル型（`<TypeName>.cs`）にする | フォルダ構成と名前空間を一致させ、迷子を防ぐ |
| `ASYNC` | ファイル・通信・DB には非同期 API（`ReadAllTextAsync` 等）を使い、`.Result` / `.Wait()` で止めない。実装に `await` がないときは `async` なしで `Task.FromResult` / `Task.CompletedTask` を返す | 画面フリーズやデッドロックを防ぐ |
| `DEFERRED` | LINQ の `Where` / `Select` の中で状態変更やログ出力をせず、使う前に `.ToList()` 等で1回確定させる | クエリの2重実行や意図しない副作用を防ぐ |
| `VISIBILITY` | 実行アプリの型は `internal`（継承しないクラスは `sealed`）、全メンバーに修飾子を明記。テストからは `InternalsVisibleTo` で参照する | 外からの不正呼び出しや継承を防ぐ |
| `VAR` | `var` は `new T(...)` など右辺に型名が書かれているときだけ使い、メソッドの戻り値などは型名を明記する | レビュー時にエディタなしでも型が読めるようにする |
| `STRING` | `Equals` / `Contains` / `StartsWith` 等に必ず `StringComparison.Ordinal` 等を渡す | 国・地域設定の違いによる文字列判定のバグを防ぐ |
| `CANCEL` | 制御可能なすべての非同期 I/O メソッドで `CancellationToken ct = default` を受け取り、中の `await` へそのまま渡す | 途中キャンセルが末端まで届くようにする |
| `CLOCK` | 時刻取得は `DateTimeOffset.UtcNow` または `TimeProvider` を使い、ローカル時刻への変換は表示直前だけにする | タイムゾーン差やテスト困難を防ぐ |
| `FILEPATH` | アプリ自身のパスは `AppContext.BaseDirectory` 等を起点にし、`Directory.GetCurrentDirectory()` は使わない | 起動フォルダが変わっても保存先がずれないようにする |
| `DESERIALIZE` | 信頼できない JSON は具象型を指定した `System.Text.Json` のみで復元する | 任意型を実行させる脆弱性を防ぐ |
| `CONSTANTS` / `COMMENTS` | 定数はそれを使う型の中に `const` で置く。通常コメントは `//`（外部公開ライブラリのみ `///`） | 巨大な定数クラスや不要な XML コメントを防ぐ |
| `TESTNAME` / `REQCOV` | xUnit テストクラスは `public`、テストメソッドは `internal` で `Method_Scenario_ExpectedResult` 命名＋`[Trait("Requirement", "...")]` | 失敗ログだけで仕様と条件がわかるようにする |
| `VERSION` | バージョン番号 `<Version>` は各 `.csproj` ではなく `Directory.Build.props` にだけ書く | 複数プロジェクト間のバージョンずれを防ぐ |
| `XAML-VISIBILITY` | WPF の XAML に `x:ClassModifier="internal"` を付け、コードビハインドの `internal partial class` と揃える | WPF 画面型も `internal` 規律に揃える |
| `VIRTUALIZATION` | 大量行の `DataGrid` / `ListBox` で仮想化を切らない（外を `ScrollViewer` 等で包まない） | 件数が増えても画面が重くならないようにする |
| `values.md` | お金・数量には `decimal` か整数を使い `double` は使わない。丸め方と UTC・日付型（`DateOnly`）・`InvariantCulture` を明示する | 誤差・ロケール依存・日付ずれを防ぐ |

---

## 次のステップ

- **基礎から書き直したいとき** → [基礎編（`basics/`）](./basics/01-setup.md)
- **設計を引き締めたいとき** → [発展編（`advanced/`）](./advanced/01-immutability.md)
- **目の前の1行を読みたいとき** → [③ 読み方編（`reading.md`）](./reading.md)
