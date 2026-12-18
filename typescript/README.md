[← 言語一覧へ戻る](../README.md)

# TypeScript の教科書（やりたいこと逆引き 4冊セット）

**「いつ・どういうときに・どの TypeScript 部品を・どう使えばいいか」** をやりたいことから逆引きし、一人称で TypeScript を読んで書けるようになるための4冊セットです。

---

## 4冊の使い分け

| 冊子 | ファイル | 開くタイミング | 扱う書き方 |
|---|---|---|---|
| **① 基礎編** | [`01-basics.md`](./01-basics.md) | **まず1人で動く TypeScript を書きたいとき** | 省略なしの最小構成だけ（`function`・明示型・`for`・`if`・`interface`・配列・`Map`・`Set`・`fetch`・`try / catch`） |
| **② 発展編** | [`02-advanced.md`](./02-advanced.md) | **動くコードを綺麗に直したいとき** | `readonly`・判別可能なユニオン型・`map`/`filter`・Zod・`AbortSignal`・DI |
| **③ `dev-standards` 編** | [`03-dev-standards.md`](./03-dev-standards.md) | **`elysion-ii/dev-standards`（v6.0.0 時点）の共有ルールに沿った書き方を見たいとき** | 同じミニ機能の「基礎 → 発展 → `dev-standards`」3段階書き比べ ＋ ルール別逆引き表 ＋ `tsconfig` / Lint 基盤 |
| **④ 読み方編** | [`04-reading.md`](./04-reading.md) | **他人のコードが読めないとき（学習のどの段階でも）** | 記号逆引き・宣言枠・暗黙ルール・省略記法（`=>`/分割代入/`??`/`satisfies` 等）→基礎編の形・複合分解 |

---

## 学習の進め方（おすすめ）

1. **`01-basics.md` の第0章**で実行環境を用意し、気になる章のコードを貼って `console.log` の出力を確かめながら1人で動く処理を書く。
2. **`02-advanced.md`** でモダンな TypeScript の型設計を押さえる。
3. **`03-dev-standards.md`** で、同じ処理が `dev-standards`（v6.0.0）の規律によってどう堅牢になるかを見比べる。
4. **`04-reading.md`** は学習のどの段階でも開ける辞書として使い、他人のコードの記号・暗黙ルール・省略記法を基礎編の形へ戻して読む。
5. Web API を作るときは [`../hono/`](../hono/README.md)、画面を作るときは [`../react/`](../react/README.md) へ進む。
