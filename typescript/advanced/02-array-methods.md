[← TypeScript 教科書の目次へ戻る](../README.md)

# 発展 02：絞り込み・変換・集計を短く書く（`filter`・`map`・`find`・`reduce`）

> **このページのゴール**: 基礎編の `for...of`＋新しい配列への `push` を、意味がひと目でわかる配列メソッドに書き換えられるようになること。

---

## 1. やりたいことから選ぶメソッド（排他な4択）

| やりたいこと | 使うメソッド | 返ってくるもの |
|---|---|---|
| **条件に合う要素だけ残す** | `.filter(...)` | 絞り込まれた新しい配列 |
| **各要素を別の形へ変換する** | `.map(...)` | 同じ件数の新しい配列 |
| **条件に合う最初の1件だけ探す** | `.find(...)` | 見つかった1件（または `undefined`） |
| **全要素を1つの値（合計など）にまとめる** | `.reduce(...)` | 集計結果の1つの値 |

```ts
interface BookItem {
  readonly id: string;
  readonly title: string;
  readonly price: number;
  readonly inStock: boolean;
}

const books: readonly BookItem[] = [
  { id: "1", title: "吾輩は猫である", price: 400, inStock: true },
  { id: "2", title: "こころ", price: 500, inStock: false },
  { id: "3", title: "三四郎", price: 600, inStock: true },
];

const inStockTitles: string[] = books.filter((b) => b.inStock).map((b) => b.title);
const firstMatch: BookItem | undefined = books.find((b) => b.id === "2");
const totalInStock: number = books
  .filter((b) => b.inStock)
  .reduce((sum, b) => sum + b.price, 0);

console.log("在庫あり:", inStockTitles.join(", "));
console.log("id=2:", firstMatch?.title ?? "なし");
console.log("在庫合計:", totalInStock + "円");
// 出力:
// 在庫あり: 吾輩は猫である, 三四郎
// id=2: こころ
// 在庫合計: 1000円
```

---

次へ → [発展 03：失敗の伝え方を使い分ける（`Result` 型 vs 例外）](./03-error-design.md)
