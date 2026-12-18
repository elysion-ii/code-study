[← C# 教科書の目次へ戻る](../README.md)

# 発展 02：失敗の伝え方を使い分ける（戻り値 `Result` 型 vs 例外・検査前後の型分け）

> **このページのゴール**: 「入力ミス」のように普通に起きうる失敗と、「ファイルが壊れている」などの異常な失敗を分けて扱えるようになること。

---

## 1. 失敗をどう伝えるか（排他な2択）

| 失敗の種類 | 選び方 | 理由 |
|---|---|---|
| **想定内の失敗**（入力ミス・未登録・在庫不足） | **戻り値（`Result` 用の型）で返す** | 例外を投げず、呼び出し元に「成功と失敗の両方を処理させる」ため |
| **想定外の異常**（通信断・設定ファイル破損） | **例外（`throw`）＋ `catch when` で処理する** | 通常の流れを止めて上位のエラー処理へ渡すため |

- **組み合わせて使う工夫**: 「ユーザーから受け取った未検査の入力（`RawBookInput`）」と「検査を通った安全なデータ（`ValidatedBook`）」を別の型に分けると、検査忘れをコンパイル時に防げます。

---

## 2. 戻り値による失敗伝達と型分け・`catch when` の例

```csharp
using System;
using System.IO;

namespace MyApp
{
    public sealed record RawBookInput(string Title, string PriceText);
    public sealed record ValidatedBook(string Title, int Price);

    public sealed record ValidationResult(bool IsSuccess, ValidatedBook? Book, string ErrorMessage);

    public static class BookValidator
    {
        public static ValidationResult Validate(RawBookInput raw)
        {
            if (string.IsNullOrWhiteSpace(raw.Title))
            {
                return new ValidationResult(false, null, "書名が空です");
            }
            if (!int.TryParse(raw.PriceText, out int price) || price < 0)
            {
                return new ValidationResult(false, null, "価格は0以上の整数にしてください");
            }
            return new ValidationResult(true, new ValidatedBook(raw.Title.Trim(), price), "");
        }
    }

    public class Program
    {
        public static void Main(string[] args)
        {
            // 1. 想定内の失敗は戻り値で受け取る
            ValidationResult ng = BookValidator.Validate(new RawBookInput("こころ", "abc"));
            Console.WriteLine("検証NG: " + ng.ErrorMessage);

            ValidationResult ok = BookValidator.Validate(new RawBookInput("  こころ ", "500"));
            if (ok.IsSuccess && ok.Book is not null)
            {
                Console.WriteLine("検証OK: " + ok.Book.Title + " / " + ok.Book.Price + "円");
            }

            // 2. 想定外の異常は catch when で条件を絞って受け止める
            try
            {
                throw new IOException("disk full");
            }
            catch (IOException ex) when (ex.Message.Contains("disk", StringComparison.Ordinal))
            {
                Console.WriteLine("容量不足を捕捉: " + ex.Message);
            }
        }
    }
}
// 出力:
// 検証NG: 価格は0以上の整数にしてください
// 検証OK: こころ / 500円
// 容量不足を捕捉: disk full
```

---

次へ → [発展 03：テストで部品を差し替える（DI と非同期 `interface`）](./03-di-testing.md)
