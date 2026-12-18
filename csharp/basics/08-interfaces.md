[← C# 教科書の目次へ戻る](../README.md)

# 基礎 08：`interface`（外向けの約束）と実装・差し替え

> **このページのゴール**: 「何ができるかという約束（`interface`）」と「実際の処理（実装 `class`）」を分けて書く意味とルールがわかるようになること。

---

## 1. `interface` の基本ルール（項目別の確認表）

`interface` は「この部品を使うなら、必ずこのメソッドを備えていること」という外向けの仕様書（契約）です。

| 項目 | ルール | 理由 |
|---|---|---|
| **名前の慣習** | 先頭に大文字の **`I`** を付ける（例：`ITaxCalculator`） | ひと目で「約束（`interface`）だ」とわかるようにするため |
| **アクセス修飾子** | `interface` の中では **`public` を書かない**（自動で `public` 扱い） | 外向けの仕様書なので、中のメソッドは最初からすべて公開扱い |
| **実装クラス側** | `: ITaxCalculator` を付け、メソッドには **必ず `public` を書く** | クラスの既定は `private` なので、`public` を書かないと約束を果たせない |
| **`async` キーワード** | `interface` の中には **`async` を書けない** | 処理の中身 `{ }` がないため（実装側で `await` を使うときだけ付ける） |

---

## 2. 定義 → 実装（2種類）→ 呼び出し側での差し替え

```csharp
using System;

namespace MyApp
{
    // 1. 約束（interface）：「税抜価格を受け取ったら税込価格を返すこと」
    public interface ITaxCalculator
    {
        int CalcIncludedTax(int basePrice); // public は書かなくてよい（自動で public）
    }

    // 2-A. 実装クラス①（通常税率 10%）
    public class StandardTaxCalculator : ITaxCalculator
    {
        public int CalcIncludedTax(int basePrice) // 実装側には public が必須
        {
            return (int)(basePrice * 1.10m);
        }
    }

    // 2-B. 実装クラス②（軽減税率 8%）
    public class ReducedTaxCalculator : ITaxCalculator
    {
        public int CalcIncludedTax(int basePrice)
        {
            return (int)(basePrice * 1.08m);
        }
    }

    // 3. 使う側：具体的なクラス名ではなく「約束（ITaxCalculator）」だけを受け取る
    public class ReceiptService
    {
        private readonly ITaxCalculator _calculator;

        public ReceiptService(ITaxCalculator calculator)
        {
            _calculator = calculator;
        }

        public int GetTotal(int price)
        {
            return _calculator.CalcIncludedTax(price);
        }
    }

    public class Program
    {
        public static void Main(string[] args)
        {
            ReceiptService normal = new ReceiptService(new StandardTaxCalculator());
            ReceiptService reduced = new ReceiptService(new ReducedTaxCalculator());

            Console.WriteLine("通常(10%): " + normal.GetTotal(1000) + "円");
            Console.WriteLine("軽減(8%): " + reduced.GetTotal(1000) + "円");
        }
    }
}
// 出力:
// 通常(10%): 1100円
// 軽減(8%): 1080円
```

---

次へ → [基礎 09：同期処理と非同期処理（`Task` / `async` / `await`）](./09-async-task.md)
