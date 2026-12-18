[← C# 教科書の目次へ戻る](../README.md)

# 基礎 09：同期処理と非同期処理（`Task` / `async` / `await`）

> **このページのゴール**: 「いつ `Task` を使わず（同期）、いつ `Task` を使うか（非同期）」の基準がわかり、`async` と `await` を安全に書けるようになること。

---

## 1. 同期処理と非同期処理の使い分け（排他な3択）

処理が **「CPU とメモリの内側で一瞬で終わるか」** それとも **「外側とやり取りして待ち時間が発生するか」** で決めます。

| 処理の種類 | 戻り値の型 | 呼び出し方 | 代表例 |
|---|---|---|---|
| **メモリ内の計算・変換**（待ち時間なし） | `void`・`string`・`int` 等（`Task` を使わない） | そのまま呼ぶ（`await` なし） | 文字列結合、四則演算、`List<T>` の並べ替え |
| **外部との入出力（I/O）**（待ち時間あり） | `Task`（値なし）／`Task<T>`（値あり） | `await` を付けて呼ぶ | **自分の PC 内のファイル読み書き（SSD/HDD へのアクセス）**、DB 問い合わせ、Web API 通信、一定時間の待機 |
| **例外：重い CPU 計算**（数秒かかる集計など） | `Task` / `Task<T>`（`Task.Run` で包む） | `await` を付けて呼ぶ | 何十万件もの集計や画像加工を別スレッドへ逃がして画面のフリーズを防ぐ場合 |

### なぜ待ち時間のない処理には `Task` を付けないのか

- 待ち時間がない処理を `Task` にすると、余分なメモリ確保や状態管理の負荷がかかり、呼び出し側にも不要な `await` を強制してしまうためです。

### なぜ `void` や `async void` ではなく `Task` / `Task<T>` にするのか

1. **スレッド（実行担当）を占有しない**: 通信やファイル待ちの間、担当を解放して画面のフリーズやサーバーの詰まりを防ぎます。
2. **完了を待てる（`await` できる）**: `async void` は投げっぱなしになり完了を待てませんが、`Task` なら「保存が終わってから完了メッセージを出す」と順序を守れます。
3. **エラーを安全に受け止められる**: 処理中に起きた例外を `Task` が保持し、`await` の場所で再発生させるため `try / catch` で捕まえられます（`async void` 内で捕まえなかった例外はアプリごと落ちます）。

---

## 2. 同期・非同期・`Task.Run`・例外捕捉を1セットで確認

```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;

namespace MyApp
{
    public class WorkService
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

        // 2. 同期（戻り値なし）：メモリ上のリストに追加するだけなので void
        public void AddPrice(List<int> prices, int basePrice)
        {
            prices.Add((int)(basePrice * 1.10m));
        }

        // 3. 非同期（戻り値あり Task<string>）：外部の応答待ちを模擬
        public async Task<string> FetchMessageAsync(bool shouldFail)
        {
            await Task.Delay(30);
            if (shouldFail)
            {
                throw new InvalidOperationException("通信エラー");
            }
            return "取得OK";
        }

        // 4. 非同期（戻り値なし Task）：完了待ちは必要だが返す値はない
        public async Task SaveLogAsync(string message)
        {
            await Task.Delay(20);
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
            WorkService service = new WorkService();

            // 同期処理は await なしでそのまま呼ぶ
            string label = WorkService.FormatUserLabel("山田太郎", false);
            List<int> prices = new List<int>();
            service.AddPrice(prices, 1000);
            Console.WriteLine("同期: " + label + " / 税込=" + prices[0] + "円");

            // 非同期処理は await を付けて完了を待つ
            string message = await service.FetchMessageAsync(false);
            await service.SaveLogAsync(message);

            int heavy = await service.CalcHeavySumAsync(100);
            Console.WriteLine("重い計算: " + heavy);

            // await 地点で例外を try / catch できる
            try
            {
                await service.FetchMessageAsync(true);
            }
            catch (InvalidOperationException ex)
            {
                Console.WriteLine("捕捉したエラー: " + ex.Message);
            }
        }
    }
}
// 出力:
// 同期: 山田太郎（無効） / 税込=1100円
// 保存完了: 取得OK
// 重い計算: 5050
// 捕捉したエラー: 通信エラー
```

- **補足（`Task.FromResult` / `Task.CompletedTask`）**: `interface` の約束上は `Task<T>` や `Task` を返す必要があるのに、テスト用ダミーなどで待ち時間がまったくないときは、`async` を付けず `return Task.FromResult(値);` や `return Task.CompletedTask;` で完了済みの `Task` をそのまま返せます。

---

次へ → [基礎 10：入力変換・`try / catch`・ファイルと JSON](./10-errors-files.md)
