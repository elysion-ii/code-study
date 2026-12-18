[← C# 教科書の目次へ戻る](../README.md)

# 基礎 10：入力変換・`try / catch`・`using`・ファイルと JSON

> **このページのゴール**: 文字を安全に数値へ変換し、失敗しても落ちない `try / catch` と、ファイルや JSON の非同期読み書きができるようになること。

---

## 1. 外とのやり取りで使う部品（項目別の確認表）

| やりたいこと | 使う部品 | ポイント |
|---|---|---|
| **文字列を数値・日付へ安全に変換する** | `int.TryParse` / `DateOnly.TryParse` | 失敗しても落ちず `false` を返す |
| **ファイル読込などの失敗を受け止める** | `try` / `catch` / `finally` | `catch` の中を空にせず、失敗理由を記録・表示する |
| **開いたファイルや通信資源を確実に閉じる** | `using (...) { ... }` | 途中でエラーが起きても自動で片付けが走る |
| **OS に依存せずパスを組み立てる** | `Path.Combine` | `\` や `/` を自分で書かない |
| **テキストや JSON をファイルへ保存・復元する** | `File.WriteAllTextAsync` / `JsonSerializer` | ファイル I/O なので非同期版（`Async`）を使う |

---

## 2. 安全な変換・`using`・非同期 JSON 保存と読込

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Text.Json;
using System.Threading.Tasks;

namespace MyApp
{
    public class SavedBook
    {
        public string Title { get; set; } = "";
        public int Price { get; set; }
    }

    public class Program
    {
        public static async Task Main(string[] args)
        {
            // 1. 文字列 → 数値への安全な変換（失敗しても落ちない）
            string rawPrice = "abc";
            if (int.TryParse(rawPrice, out int parsed))
            {
                Console.WriteLine("変換成功: " + parsed);
            }
            else
            {
                Console.WriteLine("変換失敗: 数字ではありません（" + rawPrice + "）");
            }

            // 2. using で片付けを保証する（メモリ上の文字列リーダーの例）
            using (StringReader reader = new StringReader("1行目\n2行目"))
            {
                Console.WriteLine("読込: " + reader.ReadLine());
            }

            // 3. JSON ファイルの非同期保存と復元（一時フォルダを使用）
            string dir = Path.Combine(Path.GetTempPath(), "code-study-sample");
            Directory.CreateDirectory(dir);
            string jsonPath = Path.Combine(dir, "books.json");

            List<SavedBook> books = new List<SavedBook>();
            books.Add(new SavedBook { Title = "こころ", Price = 500 });

            try
            {
                string json = JsonSerializer.Serialize(books, new JsonSerializerOptions { WriteIndented = true });
                await File.WriteAllTextAsync(jsonPath, json);

                string loadedJson = await File.ReadAllTextAsync(jsonPath);
                List<SavedBook>? restored = JsonSerializer.Deserialize<List<SavedBook>>(loadedJson);
                if (restored is not null && restored.Count > 0)
                {
                    Console.WriteLine("JSON復元: " + restored[0].Title + " / " + restored[0].Price + "円");
                }
            }
            catch (IOException ex)
            {
                Console.WriteLine("ファイル操作に失敗: " + ex.Message);
            }
            finally
            {
                if (File.Exists(jsonPath))
                {
                    File.Delete(jsonPath);
                }
            }
        }
    }
}
// 出力:
// 変換失敗: 数字ではありません（abc）
// 読込: 1行目
// JSON復元: こころ / 500円
```

---

次へ → [基礎 11：`enum`・`record`・よく使う LINQ](./11-linq-record.md)
