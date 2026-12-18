[← TypeScript 教科書の目次へ戻る](../README.md)

# 基礎 02：`const` / `let` と型の選び方

> **このページのゴール**: 変数の宣言（`const` と `let`）と基本的な型（`string`・`number`・`boolean`）を明示して使えるようになること。

---

## 1. `const` と `let` の使い分け（排他な2択）

| 宣言 | 意味 | 選び方 |
|---|---|---|
| **`const`** | あとから別の値に入れ替えられない | **基本はいつもこちら**を使う |
| **`let`** | あとから別の値に入れ替えられる | 合計値や回数など、本当に書き換えるときだけ使う |

## 2. 基本の型（排他な3択）

| 扱いたい値 | 書く型 | 例 |
|---|---|---|
| **文字列** | `string` | `"こころ"` |
| **数値（整数・小数）** | `number` | `500` / `0.1` |
| **はい / いいえ（真偽）** | `boolean` | `true` / `false` |

```ts
const title: string = "こころ";
let count: number = 1;
const unitPrice: number = 500;
const isSoldOut: boolean = false;

count = count + 2; // let なので入れ替えられる
const totalPrice: number = unitPrice * count;

console.log("操作後: " + count + "冊 合計=" + totalPrice + "円 売切=" + isSoldOut + " (" + title + ")");
// 出力: 操作後: 3冊 合計=1500円 売切=false (こころ)
```

---

次へ → [基礎 03：空（`null` / `undefined`）の扱い](./03-null.md)
