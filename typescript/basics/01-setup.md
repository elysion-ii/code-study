[← TypeScript 教科書の目次へ戻る](../README.md)

# 基礎 01：TypeScript の仕組みと実行手順

> **このページのゴール**: TypeScript・Node.js・`tsconfig.json` の役割がつかめ、1つの `.ts` ファイルを自分の手で実行できるようになること。

---

## 1. 登場人物の整理（項目別の整理）

| 名前 | 役割 |
|---|---|
| **TypeScript（`.ts`）** | 動かす前に「型（文字か数値かなど）の間違い」をチェックしてくれる言語 |
| **Node.js** | サーバーや自分の PC 上で TypeScript / JavaScript を実行する本体 |
| **`tsconfig.json`** | 「型チェックをどれくらい厳しくするか（`"strict": true` 等）」を決める設定ファイル |

---

## 2. プロジェクトを作って1ファイル動かす手順（順に実行）

| 順番 | やること | コマンド |
|---|---|---|
| **1** | フォルダを作って初期化する | `mkdir my-ts && cd my-ts && npm init -y` |
| **2** | TypeScript と実行ツール（`tsx`）を入れる | `npm install -D typescript tsx @types/node` |
| **3** | 厳しい型チェック設定を作る | `npx tsc --init`（`"strict": true` を確認） |
| **4** | `index.ts` を実行する | `npx tsx index.ts` |

```ts
// index.ts
const message: string = "こんにちは、TypeScript！";
console.log(message);
// 出力: こんにちは、TypeScript！
```

---

次へ → [基礎 02：`const` / `let` と型の選び方](./02-values-types.md)
