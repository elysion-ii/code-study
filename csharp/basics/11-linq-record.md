[← C# 教科書の目次へ戻る](../README.md)

# 基礎 11：`enum`・`record`・よく使う LINQ（`Where` / `Select` / `Sum`）

> **このページのゴール**: 固定の選択肢（`enum`）、値で比べられるデータの型（`record`）、そして一覧の絞り込み・取り出し・合計（LINQ）の基本3つを使えるようになること。

---

## 1. 使う部品の早見表（項目別の整理）

| やりたいこと | 使う部品 | 意味 |
|---|---|---|
| **決まった選択肢（未読・読書中・読了など）を表す** | `enum` | 数値 `0, 1, 2` より意味がはっきりし、打ち間違いを防げる |
| **中身が同じなら同じとみなすデータの型を作る** | `record` | `==` で中身の値を比べられ、自動で中身が見やすい文字列になる |
| **条件に合うものだけ残す** | `.Where(...)` | `foreach` ＋ `if` で新しいリストに詰めるのと同じ |
| **各要素から欲しい項目だけ取り出す** | `.Select(...)` | `foreach` で1件ずつ別の形に変換するのと同じ |
| **合計・件数を出す** | `.Sum(...)` / `.Count(...)` | `foreach` で足し算するのを1行で書く |

---

## 2. `enum`・`record`・LINQ の確認（`foreach` と並べて理解）

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace MyApp
{
    public enum ReadStatus
    {
        Unread,
        Reading,
        Done
    }

    public sealed record BookRecord(string Title, int Price, ReadStatus Status);

    public class Program
    {
        public static void Main(string[] args)
        {
            // 1. record は「中身の値が同じ」なら == が True になる
            BookRecord b1 = new BookRecord("こころ", 500, ReadStatus.Done);
            BookRecord b2 = new BookRecord("こころ", 500, ReadStatus.Done);
            Console.WriteLine("値比較 b1 == b2: " + (b1 == b2));

            List<BookRecord> books = new List<BookRecord>
            {
                new BookRecord("吾輩は猫である", 400, ReadStatus.Unread),
                b1,
                new BookRecord("三四郎", 600, ReadStatus.Done)
            };

            // 2. LINQ: 読了（Done）の本だけ絞り、タイトルを取り出し、合計金額を出す
            // ※最後に .ToList() を付けて結果を確定させるのが安全
            List<BookRecord> doneBooks = books.Where(b => b.Status == ReadStatus.Done).ToList();
            List<string> doneTitles = doneBooks.Select(b => b.Title).ToList();
            int doneTotalPrice = doneBooks.Sum(b => b.Price);

            Console.WriteLine("読了タイトル: " + string.Join(", ", doneTitles));
            Console.WriteLine("読了合計: " + doneTotalPrice + "円");
        }
    }
}
// 出力:
// 値比較 b1 == b2: True
// 読了タイトル: こころ, 三四郎
// 読了合計: 1100円
```

- **つまずきやすい点**: `.Where(...)` や `.Select(...)` だけを書いた段階ではまだ検索が走っていません。一覧として使うときは **`.ToList()`** を付けて結果を確定させます。

---

次へ → [基礎 12：画面付きアプリ（WPF）の最小構成](./12-wpf-basics.md)
