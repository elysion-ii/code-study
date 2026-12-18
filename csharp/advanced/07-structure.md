[← C# 教科書の目次へ戻る](../README.md)

# 発展 07：機能単位フォルダ分割と公開範囲の引き締め（`internal`・`sealed`）

> **このページのゴール**: ファイルが増えたときに「どこに何があるか」をすぐ探せる構成にし、意図しない場所からの呼び出しや継承を言語の機能で防げるようになること。

---

## 1. 公開範囲と継承制御（独立した2つの軸）

### 軸1：どこから見えてよいか（排他な3択）

| キーワード | 見える範囲 | 使いどころ |
|---|---|---|
| `public` | どのプロジェクトからでも見える | 外部へ公開するライブラリやテストクラス（`xUnit` のクラスなど） |
| `internal` | **同じプロジェクトの内側だけ** から見える | 実行アプリ（コンソール・WPF）の通常のクラスや `interface` |
| `private` | **そのクラスの中だけ** から見える | 内部だけで使う補助メソッドやフィールド |

### 軸2：継承してよいか（軸1と組み合わせる）

| キーワード | 意味 | 使いどころ |
|---|---|---|
| **なし** | 他のクラスが `: 親クラス` で引き継げる | 継承される予定の親クラス |
| **`sealed`** | **これ以上の継承を禁止する** | 継承する予定のない通常のクラス（基本はすべて `sealed` にする） |

- **テストプロジェクトから `internal` を呼ぶ方法**: アプリ側の `.csproj` に `<InternalsVisibleTo Include="MyApp.Tests" />` を1行書くと、アプリ本体を `public` に広げずにテストからだけ呼べます。

---

## 2. 機能単位フォルダ構成と `internal sealed` の例

```text
MyApp/
├── Books/              # 「書籍」機能で1フォルダにまとめる
│   ├── Book.cs         # namespace MyApp.Books;
│   └── BookService.cs  # namespace MyApp.Books;
└── Shared/             # 横断で使う共通部品
    └── Clock.cs        # namespace MyApp.Shared;
```

```csharp
using System;

namespace MyApp
{
    // 同じプロジェクト内だけから使え、継承も禁止されたクラス
    internal sealed class InternalTaxHelper
    {
        internal int WithTax(int price) => (int)(price * 1.10m);
    }

    public class Program
    {
        public static void Main(string[] args)
        {
            InternalTaxHelper helper = new InternalTaxHelper();
            Console.WriteLine("税込: " + helper.WithTax(500) + "円");
        }
    }
}
// 出力: 税込: 550円
```

---

次へ → [③ 読み方編（翻訳カード辞書）](../reading.md) / [④ `dev-standards` 編](../dev-standards.md)
