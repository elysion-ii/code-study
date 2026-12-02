[← 言語一覧へ戻る](../README.md)

# TypeScript の教科書（やりたいこと逆引き 3冊セット）

**「いつ・どういうときに・どの TypeScript 部品を・どう使えばいいか」** をやりたいことから逆引きし、一人称で TypeScript を読んで書けるようになるための3冊セットです。

---

## 3冊の使い分け

| 冊子 | ファイル | 開くタイミング | 扱う書き方 |
|---|---|---|---|
| **① 基礎編** | [`01-basics.md`](./01-basics.md) | **まず1人で動く TypeScript を書きたいとき** | 省略なしの最小構成だけ（`function`・明示型・`for`・`if`・`interface`・配列・`Map`・`Set`・`fetch`・`try / catch`） |
| **② 発展編** | [`02-advanced.md`](./02-advanced.md) | **動くコードを綺麗に直したいとき・他人の省略記法を読みたいとき** | `readonly`・判別可能なユニオン型・`map`/`filter`・Zod・`AbortSignal`・DI ＋ 省略記法の逆引き表 |
| **③ `dev-standards` 編** | [`03-dev-standards.md`](./03-dev-standards.md) | **`elysion-ii/dev-standards`（v5.0.1 時点）の共有ルールに沿った書き方を見たいとき** | 同じミニ機能の「基礎 → 発展 → `dev-standards`」3段階書き比べ ＋ ルール別逆引き表 ＋ `tsconfig` / Lint 基盤 |

---

## 学習の進め方（おすすめ）

1. **`01-basics.md` の第0章**で実行環境を用意し、気になる章のコードを貼って `console.log` の出力を確かめながら1人で動く処理を書く。
2. **`02-advanced.md`** でモダンな TypeScript の型設計と省略記法を押さえる。
3. **`03-dev-standards.md`** で、同じ処理が `dev-standards`（v5.0.1）の規律によってどう堅牢になるかを見比べる。
4. Web API を作るときは [`../hono/`](../hono/README.md)、画面を作るときは [`../react/`](../react/README.md) へ進む。
