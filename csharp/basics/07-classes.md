[← C# 教科書の目次へ戻る](../README.md)

# 基礎 07：`class`（設計図）と `new`（実物）と公開範囲

> **このページのゴール**: `class`（データと処理をまとめた設計図）と `new`（実物を作ること）の関係、そして `public` / `private` の使い分けがわかるようになること。

---

## 1. クラスの中に書く3つの部品（項目別の役割）

| 部品 | 役割 | 書き方の例 |
|---|---|---|
| **フィールド** | クラス内部で値を覚える変数（通常 `private` で外から隠す） | `private int _price;` |
| **コンストラクタ** | `new` で実物を作るときに最初に1回だけ動く初期化処理（クラス名と同じ名前・戻り値型なし） | `public Book(string title, int price) { ... }` |
| **プロパティ** | 外から安全に読んだり書いたりするための窓口 | `public string Title { get; set; }` |

- **暗黙ルール**: クラスの中の変数やメソッドに `public` や `private` を何も書かないと、自動的に **`private`**（そのクラスの中だけ）になります。

---

## 2. 設計図を作り、`new` で2冊の実物を作って確認

```csharp
using System;

namespace MyApp
{
    public class Book
    {
        // フィールド（private なので外から直接書き換えられない）
        private int _price;

        // プロパティ（外から読めるが、変更は専用メソッド経由に絞る例）
        public string Title { get; }

        // コンストラクタ（new Book(...) の瞬間に呼ばれる）
        public Book(string title, int price)
        {
            Title = title;
            _price = price;
        }

        public int GetPrice()
        {
            return _price;
        }

        public void ApplyDiscount(int amount)
        {
            if (amount < 0)
            {
                return;
            }
            _price = _price - amount;
        }
    }

    public class Program
    {
        public static void Main(string[] args)
        {
            // 1つの設計図から別々の実物（インスタンス）を2つ作る
            Book bookA = new Book("こころ", 500);
            Book bookB = new Book("三四郎", 600);

            bookA.ApplyDiscount(100);

            Console.WriteLine("A: " + bookA.Title + " / " + bookA.GetPrice() + "円");
            Console.WriteLine("B: " + bookB.Title + " / " + bookB.GetPrice() + "円");
        }
    }
}
// 出力:
// A: こころ / 400円
// B: 三四郎 / 600円
```

- **補足（`struct` との違い）**: 通常のデータと処理は `class` を使います。座標や色など「ごく小さな値そのもの」を表し、代入のたびに中身ごとコピーしたいときだけ `struct` を使います。

---

次へ → [基礎 08：`interface`（外向けの約束）と実装](./08-interfaces.md)
