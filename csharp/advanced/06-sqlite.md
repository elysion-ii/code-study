[← C# 教科書の目次へ戻る](../README.md)

# 発展 06：SQLite（パラメータ化クエリとトランザクション）

> **このページのゴール**: JSON ファイル保存からデータベース（SQLite）へ移る目安がわかり、SQL インジェクションを防ぐパラメータ化と一括更新（トランザクション）を書けるようになること。

---

## 1. JSON から SQLite へ移る目安と安全ルール（項目別の整理）

| 観点 | やること | 理由 |
|---|---|---|
| **SQL へ値を埋め込むとき** | 必ず **`$name` などのパラメータ化** を使う | 文字列結合 `"WHERE title = '" + input + "'"` は SQL 改ざん（SQL インジェクション）の原因になる |
| **複数件をまとめて保存するとき** | **`BeginTransaction()` 〜 `Commit()`** で囲む | 途中で失敗したときに `Rollback()` で元の状態へ戻せる |
| **必要なパッケージ** | `dotnet add package Microsoft.Data.Sqlite` | .NET 標準の外部パッケージとして追加して使う |

---

## 2. パラメータ化クエリとトランザクションの最小例

```csharp
using System;
using Microsoft.Data.Sqlite;

namespace MyApp
{
    public class Program
    {
        public static void Main(string[] args)
        {
            using (SqliteConnection conn = new SqliteConnection("Data Source=:memory:"))
            {
                conn.Open();

                using (SqliteCommand createCmd = conn.CreateCommand())
                {
                    createCmd.CommandText = "CREATE TABLE Books (Title TEXT NOT NULL, Price INTEGER NOT NULL);";
                    createCmd.ExecuteNonQuery();
                }

                // 1. トランザクション開始＋パラメータ化で安全に登録
                using (SqliteTransaction tx = conn.BeginTransaction())
                {
                    using (SqliteCommand insertCmd = conn.CreateCommand())
                    {
                        insertCmd.Transaction = tx;
                        insertCmd.CommandText = "INSERT INTO Books (Title, Price) VALUES ($title, $price);";
                        insertCmd.Parameters.AddWithValue("$title", "こころ");
                        insertCmd.Parameters.AddWithValue("$price", 500);
                        insertCmd.ExecuteNonQuery();
                    }
                    tx.Commit();
                }

                // 2. パラメータ化で検索
                using (SqliteCommand selectCmd = conn.CreateCommand())
                {
                    selectCmd.CommandText = "SELECT Title, Price FROM Books WHERE Price >= $min;";
                    selectCmd.Parameters.AddWithValue("$min", 300);
                    using (SqliteDataReader reader = selectCmd.ExecuteReader())
                    {
                        while (reader.Read())
                        {
                            Console.WriteLine(reader.GetString(0) + " / " + reader.GetInt32(1) + "円");
                        }
                    }
                }
            }
        }
    }
}
// 出力: こころ / 500円
```

---

次へ → [発展 07：フォルダ分割と公開範囲の引き締め](./07-structure.md)
