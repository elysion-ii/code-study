[← C# 教科書の目次へ戻る](../README.md)

# 基礎 03：「値が入っていない（`null`）」の安全な扱い方

> **このページのゴール**: 「空かもしれない箱（`string?` 等）」と「空ではない箱（`string`）」の違いがわかり、中身が空のときにアプリが落ちないように安全に取り出せるようになること。

---

## 1. 空を許すかどうかを選ぶ表（排他な2択）

| 状態 | 書く型 | 意味 |
|---|---|---|
| **必ず値が入っている**（空を許さない） | `string`・`int` | `null` を入れようとするとコンパイラが警告・エラーで止める |
| **値が入っていないかもしれない**（空を許す） | `string?`・`int?` | 型名の後ろに **`?`** を付けると `null`（空）を入れられる |

---

## 2. 安全に中身を取り出す方法（`is null` / `is not null`）

`string?` の中身をそのまま `.Length` や `.Trim()` で使おうとすると、本当に `null` だったときに実行時エラー（`NullReferenceException`）でアプリが落ちます。必ず **`if` で空でないか確かめてから** 使います。

```csharp
using System;

namespace MyApp
{
    public class Program
    {
        public static void PrintNickname(string? nickname)
        {
            if (nickname is null)
            {
                Console.WriteLine("あだ名: 未設定");
                return;
            }

            // ここへ来た時点で nickname は空でないと確定している
            Console.WriteLine("あだ名: " + nickname + "（" + nickname.Length + "文字）");
        }

        public static void Main(string[] args)
        {
            string? emptyName = null;
            string? filledName = "たろう";

            PrintNickname(emptyName);
            PrintNickname(filledName);

            // int?（空かもしれない整数）の取り出し
            int? discount = 100;
            if (discount is not null)
            {
                Console.WriteLine("値引額: " + discount.Value + "円");
            }
        }
    }
}
// 出力:
// あだ名: 未設定
// あだ名: たろう（3文字）
// 値引額: 100円
```

- **つまずきやすい点**: `nickname == null` ではなく **`nickname is null` / `nickname is not null`** と書くと、独自に上書きされた `==` の影響を受けず純粋に「空かどうか」を調べられます。

---

次へ → [基礎 04：条件分岐とくり返し](./04-branch-loop.md)
