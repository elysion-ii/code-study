[← 言語一覧へ戻る](../README.md)

# React の教科書（1テーマ1ファイル）

> **「今やりたいこと」「今読めない1行」から 1 クリックで引ける React（TypeScript）教科書です。**
> - TypeScript 自体の基本が不安なときは [TypeScript 基礎編（`../typescript/basics/01-setup.md`）](../typescript/basics/01-setup.md) を先に参照してください。
> - **画面の動きを明記**: すべてのコード例の下に、操作前後の画面表示の変化を書いています。

---

## 全体の使い分け

| フォルダ / ファイル | 役割 | 開くタイミング |
|---|---|---|
| [`00-glossary.md`](./00-glossary.md) | **ことばの辞書** | 「コンポーネント」「JSX」「`props`」「`State`」「フック」等の意味がわからないとき |
| [`basics/`](./basics/01-setup.md) | **① 基礎編（5ファイル）** | **まず1人で動く React 画面を作りたいとき**。省略なしの素直な書き方だけを学ぶ |
| [`advanced/`](./advanced/01-state-union.md) | **② 発展編（5ファイル）** | **画面を綺麗に整理したいとき**。状態ユニオン型・カスタムフック・`AbortController`・Zod フォーム |
| [`reading.md`](./reading.md) | **③ 読み方編（翻訳カード）** | **他人の React / JSX コードが読めないとき**。JSX の記号や暗黙ルールを3〜5行で日本語訳する |
| [`dev-standards.md`](./dev-standards.md) | **④ `dev-standards` 編（v6.0.0）** | **`elysion-ii/dev-standards`（v6.0.0）に沿った画面設計を見たいとき** |

---

## ① 基礎編（`basics/`）：まず動く画面を作る

| # | ファイル | 学ぶこと |
|---|---|---|
| 01 | [`basics/01-setup.md`](./basics/01-setup.md) | React・JSX・Vite の仕組みと最小コンポーネント |
| 02 | [`basics/02-components-props.md`](./basics/02-components-props.md) | 画面部品を作る・`props` を渡す・`if` で出し分ける |
| 03 | [`basics/03-state-events.md`](./basics/03-state-events.md) | `useState`・入力欄（`onChange`）・ボタン（`onClick`） |
| 04 | [`basics/04-lists.md`](./basics/04-lists.md) | 一覧を画面に出して増減させる（配列コピーと `key`） |
| 05 | [`basics/05-effect-fetch.md`](./basics/05-effect-fetch.md) | 外部 API から初回読み込みする（`useEffect`） |

---

## ② 発展編（`advanced/`）：壊れにくく綺麗に整える

| # | ファイル | 学ぶこと |
|---|---|---|
| 01 | [`advanced/01-state-union.md`](./advanced/01-state-union.md) | 矛盾しない状態設計（ユニオン State）と派生値 |
| 02 | [`advanced/02-custom-hooks.md`](./advanced/02-custom-hooks.md) | 状態と取得ロジックをカスタムフックへ切り出す |
| 03 | [`advanced/03-async-cleanup.md`](./advanced/03-async-cleanup.md) | アンマウント・連打で壊れない非同期取得（`AbortController`） |
| 04 | [`advanced/04-forms-zod.md`](./advanced/04-forms-zod.md) | フォーム送信と Zod 入力検証（`onSubmit` ＋ `preventDefault`） |
| 05 | [`advanced/05-presentational.md`](./advanced/05-presentational.md) | 表示専用コンポーネントとコールバック `props` |
