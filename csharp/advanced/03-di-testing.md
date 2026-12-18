[← C# 教科書の目次へ戻る](../README.md)

# 発展 03：テストで部品を差し替える（DI・非同期 `interface`・`TimeProvider`）

> **このページのゴール**: テストのときに本物の DB や現在時刻へ触らず、偽物（ダミー実装）へ差し替えられる構造を作れるようになること。

---

## 1. 差し替えが必要かどうかの判断表（排他な2択）

| 受け取る相手 | 書く型 | 理由 |
|---|---|---|
| **外部とのやり取り（DB・ファイル・API・画面）** | `interface` を作り、コンストラクタ引数で受け取る | テスト時に本物ではなくダミー実装を渡せるようにするため |
| **現在時刻の取得・タイマー** | .NET 標準の **`TimeProvider`** を受け取る | 自作の時計 `interface` を増やさず、テスト用時刻へ差し替えられる |
| **純粋な計算クラス（外部に触らない）** | クラスのままでよい（`interface` 不要） | そのまま呼んでも毎回同じ結果になり安全だから |

- **非同期メソッドを含む `interface` のルール**:
  - `interface` の中身はアクセス修飾子なしで自動 `public`、そして **`async` は書けません**。
  - テスト用ダミー実装では通信しないため、`async` を付けず `Task.FromResult(固定値)` または `Task.CompletedTask` をそのまま返します。

---

## 2. コンストラクタ注入（DI）と `TimeProvider`・非同期 `interface` の確認

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace MyApp
{
    public interface IClockService
    {
        Task<DateTimeOffset> NowAsync(CancellationToken ct = default);
    }

    // テスト用ダミー実装：await しないので async を付けず Task.FromResult で返す
    public sealed class FakeClockService : IClockService
    {
        private readonly DateTimeOffset _fixedNow;

        public FakeClockService(DateTimeOffset fixedNow)
        {
            _fixedNow = fixedNow;
        }

        public Task<DateTimeOffset> NowAsync(CancellationToken ct = default)
        {
            return Task.FromResult(_fixedNow);
        }
    }

    // 純粋な計算クラスは interface を作らずそのまま使う
    public sealed class TaxCalculator
    {
        public int WithTax(int price) => (int)(price * 1.10m);
    }

    public sealed class BillingService
    {
        private readonly IClockService _clock;
        private readonly TaxCalculator _tax;
        private readonly TimeProvider _timeProvider;

        public BillingService(IClockService clock, TaxCalculator tax, TimeProvider timeProvider)
        {
            _clock = clock;
            _tax = tax;
            _timeProvider = timeProvider;
        }

        public async Task<string> CreateSummaryAsync(int price, CancellationToken ct = default)
        {
            DateTimeOffset asyncNow = await _clock.NowAsync(ct);
            DateTimeOffset syncNow = _timeProvider.GetUtcNow();
            int total = _tax.WithTax(price);
            return asyncNow.ToString("yyyyMM") + " / UTC年=" + syncNow.Year + " / 税込=" + total + "円";
        }
    }

    public class Program
    {
        public static async Task Main(string[] args)
        {
            BillingService service = new BillingService(
                new FakeClockService(new DateTimeOffset(2026, 4, 1, 0, 0, 0, TimeSpan.Zero)),
                new TaxCalculator(),
                TimeProvider.System);

            Console.WriteLine(await service.CreateSummaryAsync(1000));
        }
    }
}
// 出力: 202604 / UTC年=2026 / 税込=1100円
```

---

次へ → [発展 04：WPF の画面とロジックを分ける（MVVM）](./04-mvvm.md)
