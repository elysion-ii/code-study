[← C# 教科書の目次へ戻る](../README.md)

# 発展 01：書き換えを防ぐ（`readonly`・`init`・`required`・`with`・`IReadOnlyList<T>`）

> **このページのゴール**: 「知らないうちに値が書き換わってバグになる」ことを、言語の仕組みで事前に防げるようになること。

---

## 1. 基礎編で困り始めるサイン → 選ぶ部品（項目別の対応表）

| 基礎編での困りごと | 選ぶ部品 | 何が守られるか |
|---|---|---|
| クラス内の依存部品や値を途中で差し替えたくない | `readonly` | コンストラクタ（作成時）以降、再代入できなくなる |
| 生成時（`new`）だけ値を設定し、以降は変更禁止にしたい | `init`＋`required` | 作成時の書き忘れを防ぎ、作成後の変更も止める |
| 一部の項目だけ変えた新しいコピーを作りたい | `record` の `with` 式 | 元のデータを壊さず、指定項目だけ変えたコピーを作る |
| 渡した `List<T>` を呼び出し元に勝手に `.Add()` / `.Clear()` されたくない | `IReadOnlyList<T>` | 読む（件数・番号アクセス）ことだけ許可し、変更メソッドを隠す |

---

## 2. 不変設計の動作確認

```csharp
using System;
using System.Collections.Generic;

namespace MyApp
{
    public sealed record BookDraft
    {
        public required string Title { get; init; }
        public required int Price { get; init; }
    }

    public sealed class BookShelf
    {
        private readonly List<BookDraft> _items = new List<BookDraft>();

        public void Add(BookDraft book)
        {
            _items.Add(book);
        }

        // 外へ渡すときは IReadOnlyList<T> にして勝手な .Add() を防ぐ（中身もコピーして渡す）
        public IReadOnlyList<BookDraft> GetAll()
        {
            return _items.ToArray();
        }
    }

    public class Program
    {
        public static void Main(string[] args)
        {
            BookDraft original = new BookDraft { Title = "こころ", Price = 500 };
            // 元の original は変えず、価格だけ 600 にしたコピーを作る
            BookDraft revised = original with { Price = 600 };

            BookShelf shelf = new BookShelf();
            shelf.Add(original);
            shelf.Add(revised);

            IReadOnlyList<BookDraft> snapshot = shelf.GetAll();
            Console.WriteLine("登録件数: " + snapshot.Count);
            Console.WriteLine("1冊目=" + snapshot[0].Price + "円 / 2冊目=" + snapshot[1].Price + "円");
        }
    }
}
// 出力:
// 登録件数: 2
// 1冊目=500円 / 2冊目=600円
```

---

次へ → [発展 02：失敗の伝え方を使い分ける](./02-error-design.md)
