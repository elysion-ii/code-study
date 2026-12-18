[← C# 教科書の目次へ戻る](../README.md)

# 基礎 06：メソッドの読み方・作り方（宣言の枠・`static`・戻り値・引数）

> **このページのゴール**: メソッド（処理をひとまとめにして名前を付けた部品）の頭に並ぶキーワードを左から順番に読めるようになり、自分で切り出して作れるようになること。

---

## 1. メソッド宣言の「枠（スロット）」の並び順

メソッドの頭には、必ず次の順番でキーワードが並びます。

```text
[①-A 公開範囲]  [①-B 動き方]  [② 戻り値の型（1つ必須）]  メソッド名(引数1, 引数2)
  public          static        int                       AddTax(int price, decimal rate)
  public                        void                      Discount(int amount)
```

### 枠 ①-A：公開範囲（どこから呼べるか：排他な4択）

| キーワード | どこから呼べるか |
|---|---|
| `public` | プログラムのどこからでも呼べる |
| `internal` | 同じプロジェクト（アプリ本体）の内側からだけ呼べる |
| `private` | このクラス自身の内側からだけ呼べる（書かないと自動でこれになる） |
| `protected` | このクラス自身と、このクラスを引き継いだ子クラスからだけ呼べる |

### 枠 ①-B と 枠 ② の組み合わせ（独立した2つの軸の 2×2 マトリクス）

- **軸1（`static` か インスタンスか）**: クラスが持つデータ（フィールド）を使わず引数だけで計算するなら `static`、クラス内のデータを読む・書き換えるなら `static` を付けない（インスタンスメソッド）。
- **軸2（戻り値ありか `void` か）**: 計算結果を呼び出し元へ返すなら型名（`int`・`string` 等）、返さないなら `void`。

| 軸1 ＼ 軸2 | **戻り値あり**（結果を返す） | **`void`**（結果を返さない） |
|---|---|---|
| **`static`**（`new` 不要で呼ぶ） | ① `PriceHelper.AddTax(500, 0.1m)` | ② `PriceHelper.PrintReceipt("こころ", 500)` |
| **インスタンス**（`new` してから呼ぶ） | ③ `book.GetLabel()` | ④ `book.Discount(100)` |

---

## 2. 2×2 の4パターンと「デフォルト引数・結果用クラス」の確認

```csharp
using System;

namespace MyApp
{
    // 2つ以上の結果をまとめて返したいときに使う専用の入れ物
    public class DiscountResult
    {
        public int FinalPrice { get; }
        public int SavedAmount { get; }

        public DiscountResult(int finalPrice, int savedAmount)
        {
            FinalPrice = finalPrice;
            SavedAmount = savedAmount;
        }
    }

    public class PriceHelper
    {
        // ① static × 戻り値あり（デフォルト引数 rate = 0.10m 付き）
        public static int AddTax(int price, decimal rate = 0.10m)
        {
            return (int)(price * (1m + rate));
        }

        // ② static × void（表示するだけで何も返さない）
        public static void PrintReceipt(string title, int price)
        {
            int total = AddTax(price); // rate を省略したので 0.10m が使われる
            Console.WriteLine(title + ": 税抜 " + price + "円 / 税込 " + total + "円");
        }

        // 2つの値を結果用クラスで返す例
        public static DiscountResult CalcDiscount(int price, int percent)
        {
            int saved = price * percent / 100;
            return new DiscountResult(price - saved, saved);
        }
    }

    public class BookItem
    {
        private string _title;
        private int _price;

        public BookItem(string title, int price)
        {
            _title = title;
            _price = price;
        }

        // ③ インスタンス × 戻り値あり（自分の _title と _price を使って返す）
        public string GetLabel()
        {
            return _title + "（" + _price + "円）";
        }

        // ④ インスタンス × void（自分の _price を書き換える）
        public void Discount(int amount)
        {
            _price = _price - amount;
        }
    }

    public class Program
    {
        public static void Main(string[] args)
        {
            // ①② static メソッドは new せずクラス名から呼ぶ
            Console.WriteLine("8%税込: " + PriceHelper.AddTax(rate: 0.08m, price: 500) + "円"); // 名前付き引数
            PriceHelper.PrintReceipt("こころ", 500);

            DiscountResult result = PriceHelper.CalcDiscount(1000, 20);
            Console.WriteLine("割引後: " + result.FinalPrice + "円（お得額: " + result.SavedAmount + "円）");

            // ③④ インスタンスメソッドは new してから呼ぶ
            BookItem book = new BookItem("三四郎", 600);
            book.Discount(100);
            Console.WriteLine("値引後ラベル: " + book.GetLabel());
        }
    }
}
// 出力:
// 8%税込: 540円
// こころ: 税抜 500円 / 税込 550円
// 割引後: 800円（お得額: 200円）
// 値引後ラベル: 三四郎（500円）
```

---

次へ → [基礎 07：`class`（設計図）と `new`（実物）](./07-classes.md)
