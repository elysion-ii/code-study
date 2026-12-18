[← C# 教科書の目次へ戻る](../README.md)

# 発展 05：待ち処理の途中キャンセル（`CancellationToken`）

> **このページのゴール**: 時間がかかる非同期処理を、画面が閉じられたときや時間切れのときに安全に途中停止できるようになること。

---

## 1. 役割の分担（項目別の整理）

| 役割 | 使う部品 | やること |
|---|---|---|
| **呼ばれる側（処理を止めてほしいメソッド）** | `CancellationToken ct = default` | 引数で受け取り、中の `await Task.Delay(..., ct)` などへそのまま渡す |
| **呼ぶ側（キャンセルを発動する元）** | `CancellationTokenSource` | `cts.Cancel()` または時間切れ指定で合図を出し、`cts.Token` を渡す |

---

## 2. 時間切れキャンセルと `OperationCanceledException` の捕捉

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace MyApp
{
    public static class SlowWorker
    {
        public static async Task<int> CountAsync(int max, CancellationToken ct = default)
        {
            int done = 0;
            for (int i = 1; i <= max; i++)
            {
                await Task.Delay(80, ct); // キャンセルされるとここで OperationCanceledException が発生する
                done = i;
                Console.WriteLine("処理中: " + done + "/" + max);
            }
            return done;
        }
    }

    public class Program
    {
        public static async Task Main(string[] args)
        {
            // 200ms で自動キャンセルする設定で動かす
            using (CancellationTokenSource cts = new CancellationTokenSource(TimeSpan.FromMilliseconds(200)))
            {
                try
                {
                    int finished = await SlowWorker.CountAsync(5, cts.Token);
                    Console.WriteLine("完了: " + finished + "件");
                }
                catch (OperationCanceledException)
                {
                    Console.WriteLine("途中でキャンセルされました。");
                }
            }
        }
    }
}
// 出力（目安）:
// 処理中: 1/5
// 処理中: 2/5
// 途中でキャンセルされました。
```

---

次へ → [発展 06：SQLite（パラメータ化クエリとトランザクション）](./06-sqlite.md)
