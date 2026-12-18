[← C# 教科書の目次へ戻る](../README.md)

# 基礎 05：複数のデータをまとめる（`List<T>`・`Dictionary`・`HashSet`・配列）

> **このページのゴール**: 複数のデータを溜めたいときに、4つの入れ物から目的に合う1つを迷わず選び、追加・検索・削除ができるようになること。

---

## 1. 入れ物の選び方（上から順に当てはまるものを1つ選ぶ：排他な4択）

| 順番 | 質問 | 当てはまったら選ぶ入れ物 | 代表例 |
|---|---|---|---|
| **1** | **「キー（ID や名前）」で 1 件をすぐ引きたいか？** | `Dictionary<TKey, TValue>` | 商品コード → 価格 |
| **2** | **「すでに登録済みか」の重複チェック・存在確認だけしたいか？** | `HashSet<T>` | 処理済み ID の集合 |
| **3** | **件数が最初からずっと固定か？** | 配列 `T[]` | 曜日の並び（7個固定） |
| **4** | **それ以外（あとから増減する一覧）** | `List<T>` | 買い物かご、書籍一覧（一番よく使う） |

---

## 2. 4つの入れ物をまとめて動かす

```csharp
using System;
using System.Collections.Generic;

namespace MyApp
{
    public class Program
    {
        public static void Main(string[] args)
        {
            // 1. List<T>: あとから増減する一覧（<string> の部分に中身の型を書く）
            List<string> books = new List<string>();
            books.Add("吾輩は猫である");
            books.Add("こころ");
            books.Remove("吾輩は猫である");
            Console.WriteLine("List 件数: " + books.Count + " / 先頭: " + books[0]);

            // 2. Dictionary<TKey, TValue>: キーですぐ引く
            Dictionary<string, int> prices = new Dictionary<string, int>();
            prices.Add("B001", 500);
            prices["B002"] = 800; // 追加または上書き
            if (prices.TryGetValue("B001", out int foundPrice))
            {
                Console.WriteLine("Dictionary B001: " + foundPrice + "円");
            }

            // 3. HashSet<T>: 重複を許さず存在確認する
            HashSet<string> seenIds = new HashSet<string>();
            bool added1 = seenIds.Add("U01"); // 1回目は true
            bool added2 = seenIds.Add("U01"); // 2回目は重複なので false
            Console.WriteLine("HashSet 1回目=" + added1 + " / 2回目=" + added2 + " / 含むか=" + seenIds.Contains("U01"));

            // 4. 配列 T[]: 個数が固定の並び
            string[] weekdays = new string[] { "月", "火", "水" };
            Console.WriteLine("配列 長さ: " + weekdays.Length + " / 2番目: " + weekdays[1]);
        }
    }
}
// 出力:
// List 件数: 1 / 先頭: こころ
// Dictionary B001: 500円
// HashSet 1回目=True / 2回目=False / 含むか=True
// 配列 長さ: 3 / 2番目: 火
```

---

次へ → [基礎 06：メソッドの読み方・作り方](./06-methods.md)
