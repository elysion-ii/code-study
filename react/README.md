[← 言語一覧へ戻る](../README.md)

# React の教科書（やりたいこと逆引き 3冊セット）

**「いつ・どういうときに・どの React 部品を・どう使えばいいか」** をやりたいことから逆引きし、一人称で React（TypeScript）の画面を読んで書けるようになるための3冊セットです。

---

## 3冊の使い分け

| 冊子 | ファイル | 開くタイミング | 扱う書き方 |
|---|---|---|---|
| **① 基礎編** | [`01-basics.md`](./01-basics.md) | **まず1人で動く React 画面を作りたいとき** | 省略なしの最小構成だけ（`function` コンポーネント・`props`・`useState`・`onClick`/`onChange`・配列コピー更新・`useEffect` 初回取得） |
| **② 発展編** | [`02-advanced.md`](./02-advanced.md) | **画面を綺麗に整理したいとき・React 特有の省略記法を読みたいとき** | 状態ユニオン型・派生値・カスタムフック・`AbortController` クリーンアップ・Zod フォーム ＋ JSX 省略記法の逆引き表 |
| **③ `dev-standards` 編** | [`03-dev-standards.md`](./03-dev-standards.md) | **`elysion-ii/dev-standards`（v5.0.1 時点）の共有ルールに沿った画面設計を見たいとき** | UI 委譲＋表示判断のテスト容易化・ライフタイム管理・認可境界/XSS 防止の3段階書き比べ ＋ ルール別逆引き表 |

---

## 学習の進め方（おすすめ）

1. TypeScript 自体の文法が不安なときは先に [`../typescript/01-basics.md`](../typescript/01-basics.md) を引く。
2. **`01-basics.md` の第0章**で Vite + React + TypeScript プロジェクトを作り、入力 → 追加 → 一覧表示が動く画面を1人で作る。
3. **`02-advanced.md`** で状態設計と省略記法（`useState` の分割代入・JSX 内の `.map` や `&&` 等）を押さえる。
4. **`03-dev-standards.md`** で、画面を描画せずにロジックをテストできる分離設計を見比べる。
