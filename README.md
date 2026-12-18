# 逆引きプログラミング教科書（`code-study`）

**「いつ・どういうときに・どの部品を・どう使えばいいか」** をやりたいことから逆引きし、一人称で各言語・フレームワークのアプリを読んで書けるようになるための教科書リポジトリです。

---

## 言語・フレームワーク一覧

`csharp/` は **1テーマ1ファイル構成**（`00-glossary.md`・`basics/`・`advanced/`・`reading.md`・`dev-standards.md`）へ刷新済みです。`typescript/`・`hono/`・`react/` は旧4冊フォーマットのまま残っており、順次同じ構成へ移行します。
アプリの種類ごとの技術構成・言語の役割・Web 3方式の違いを見渡すときは [`app-architecture-map.md`](./app-architecture-map.md) を参照してください。

| フォルダ | 対象 | 扱うゴール | 入口 |
|---|---|---|---|
| **`csharp/`** | **C# / .NET（コンソール → WPF）** | 1テーマ1ファイルの基礎・発展・翻訳カード辞書と `dev-standards`（v6.0.0）を学ぶ | [`csharp/README.md`](./csharp/README.md) |
| **`typescript/`** | **TypeScript 言語本体** | 省略なしの最小 TypeScript でデータ処理・非同期通信を書き、モダン TS・省略記法・`dev-standards` へ引き上げる | [`typescript/README.md`](./typescript/README.md) |
| **`hono/`** | **Hono（Web API）** | 最小の HTTP API を1人で動かしてから、Zod 検証・DB・ミドルウェア、`dev-standards`（`web-api.md` 等）へ引き上げる | [`hono/README.md`](./hono/README.md) |
| **`react/`** | **React（UI）** | `useState` とイベントで動く画面を作ってから、カスタムフック・型安全な状態設計、`dev-standards` のロジック分離へ引き上げる | [`react/README.md`](./react/README.md) |

---

## 共通の役割分担（`csharp/` は1テーマ1ファイル、他3フォルダは4冊フォーマット）

| 冊子 / フォルダ | `csharp/`（新構成） | 他3フォルダ（旧構成） | 開くタイミング |
|---|---|---|---|
| **① 基礎編** | `basics/*.md` | `01-basics.md` | **まず1人で動くものを作りたいとき**。省略なしの最小構成で部品の選び方と使い方を引く |
| **② 発展編** | `advanced/*.md` | `02-advanced.md` | **動くコードを綺麗に直したいとき**。基礎編から壊れにくい書き方へのステップアップを引く |
| **③ `dev-standards` 編** | `dev-standards.md` | `03-dev-standards.md` | **`elysion-ii/dev-standards`（v6.0.0 時点）に沿った実務レベルの書き方を見たいとき** |
| **④ 読み方編** | `reading.md` | `04-reading.md` | **他人のコードが読めないとき（学習のどの段階でも）**。記号・暗黙ルール・省略記法を日本語に翻訳して引く |

---

## 特徴

- **単体完結**: 別の用語辞典へ飛ばず、開いたページだけで「いつ選ぶか」と「書き方」が分かります。
- **表が先・軸が明確**: やりたいことから1行で部品を引ける判断表を先頭に置き、排他選択か組み合わせかを明示しています。
- **宣言＋操作＋結果確認を1セット**: すべてのコード例に「作成 → 操作 → 出力確認（`Console.WriteLine` / `console.log` / 画面変化）」を並べ、手元でそのまま試せる形にしています。
