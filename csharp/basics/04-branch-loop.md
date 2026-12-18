[← C# 教科書の目次へ戻る](../README.md)

# 基礎 04：条件で分ける（`if` / `switch`）とくり返す（`foreach` / `for` / `while`）

> **このページのゴール**: やりたいことに応じて「分岐」と「くり返し」の構文を迷わず選べるようになること。

---

## 1. 条件で処理を分ける（排他な2択）

| やりたいこと | 使う構文 | 向いている場面 |
|---|---|---|
| **大小比較（`>=` など）や複雑な条件で分ける** | `if` / `else if` / `else` | `price >= 1000` や `isOk && count > 0` など |
| **1つの値がどの決まった候補に一致するかで分ける** | `switch` | ステータス番号 `0, 1, 2` や `enum` の分岐 |

---

## 2. 処理をくり返す（排他な3択）

| やりたいこと | 使う構文 | 向いている場面 |
|---|---|---|
| **リストや配列の中身を先頭から1件ずつ全部見る** | `foreach` | 件数を数える必要がないとき（一番よく使う） |
| **決まった回数（0番目から N-1 番目まで）くり返す** | `for` | 「何番目か（`i`）」を使いたいとき |
| **ある条件を満たしている間ずっとくり返す** | `while` | 「終了と入力されるまで繰り返す」など回数が決まらないとき |

---

## 3. すべての構文を1セットで確認

```csharp
using System;
using System.Collections.Generic;

namespace MyApp
{
    public class Program
    {
        public static void Main(string[] args)
        {
            // 1. if / else if / else（大小比較で分ける）
            int price = 1200;
            if (price >= 1000)
            {
                Console.WriteLine("if: 高額です");
            }
            else if (price >= 500)
            {
                Console.WriteLine("if: 標準です");
            }
            else
            {
                Console.WriteLine("if: 手頃です");
            }

            // 2. switch（決まった候補で分ける）
            int statusCode = 1;
            switch (statusCode)
            {
                case 0:
                    Console.WriteLine("switch: 未読");
                    break;
                case 1:
                    Console.WriteLine("switch: 読書中");
                    break;
                default:
                    Console.WriteLine("switch: 不明");
                    break;
            }

            // 3. foreach（リストを1件ずつ全部見る）
            List<string> titles = new List<string> { "吾輩は猫である", "こころ", "三四郎" };
            foreach (string title in titles)
            {
                Console.WriteLine("foreach: " + title);
            }

            // 4. for（何番目かを使いながら回す）
            for (int i = 0; i < titles.Count; i++)
            {
                Console.WriteLine("for: " + (i + 1) + "冊目 = " + titles[i]);
            }

            // 5. while（条件を満たす間くり返す）
            int remaining = 2;
            while (remaining > 0)
            {
                Console.WriteLine("while: 残り " + remaining);
                remaining = remaining - 1;
            }
        }
    }
}
// 出力:
// if: 高額です
// switch: 読書中
// foreach: 吾輩は猫である
// foreach: こころ
// foreach: 三四郎
// for: 1冊目 = 吾輩は猫である
// for: 2冊目 = こころ
// for: 3冊目 = 三四郎
// while: 残り 2
// while: 残り 1
```

---

次へ → [基礎 05：複数のデータをまとめる（コレクション）](./05-collections.md)
