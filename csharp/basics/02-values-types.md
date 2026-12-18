[← C# 教科書の目次へ戻る](../README.md)

# 基礎 02：値・変数・型（文字・整数・お金・真偽・日付）

> **このページのゴール**: 扱いたいデータの種類に合わせて **型（かた：データの種類）** を正しく選び、変数（名前付きの箱）に入れて表示・変換できるようになること。

---

## 1. 値の型を選ぶ表（排他：扱いたい値に応じて1つ選ぶ）

| 扱いたいデータ | 書く型 | 値の書き方（例） | 使うときの注意 |
|---|---|---|---|
| **文字列（名前・文章）** | `string` | `"こころ"` | ダブルクォート `"` で囲む |
| **整数（件数・年齢・円単位の価格）** | `int` | `500` | 小数点は入れられない |
| **正確なお金・税率（誤差を出したくない小数）** | `decimal` | `0.10m` | 数字の後ろに **`m`** を付ける（付けないと `double` 扱い） |
| **科学計算などの小数** | `double` | `3.14` | お金の計算には使わない（2進数のわずかな誤差が出るため） |
| **はい / いいえ（2択の旗）** | `bool` | `true` / `false` | 小文字で書く |
| **日付＋時刻** | `DateTime` | `new DateTime(2026, 4, 1, 10, 30, 0)` | 時分秒まで持つ |
| **日付だけ（誕生日・発売日）** | `DateOnly` | `new DateOnly(2026, 4, 1)` | 時刻を持たない |

---

## 2. 宣言 → 作成 → 計算 → 確認

```csharp
using System;

namespace MyApp
{
    public class Program
    {
        public static void Main(string[] args)
        {
            // 1. 各型の変数（名前付きの箱）を作って値を入れる
            string title = "こころ";
            int price = 500;
            decimal taxRate = 0.10m;
            double ratio = 1.5;
            bool isSoldOut = false;
            DateTime updatedAt = new DateTime(2026, 4, 1, 11, 30, 0);
            DateOnly releaseDate = new DateOnly(2026, 4, 1);

            // 2. 計算して結果を別の箱に入れる
            int priceWithTax = (int)(price * (1m + taxRate));

            // 3. 文字列を + でつないで画面に出す
            Console.WriteLine("書名: " + title + " / 税込: " + priceWithTax + "円");
            Console.WriteLine("倍率: " + ratio + " / 売切: " + isSoldOut);
            Console.WriteLine("更新: " + updatedAt.ToString("yyyy-MM-dd HH:mm") + " / 発売: " + releaseDate.ToString("yyyy-MM-dd"));
        }
    }
}
// 出力:
// 書名: こころ / 税込: 550円
// 倍率: 1.5 / 売切: False
// 更新: 2026-04-01 11:30 / 発売: 2026-04-01
```

- **つまずきやすい点**:
  - `(int)(...)` は小数点以下を切り捨てて整数 `int` へ直す型変換（キャスト）です。
  - 変数を作るときに「どんな値が入るか」を先に書かないと、コンパイラ（事前の文法検査）がエラーで止めてくれます。

---

次へ → [基礎 03：空（`null`）の扱い](./03-null.md)
