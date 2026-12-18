[← TypeScript 教科書の目次へ戻る](../README.md)

# 基礎 05：複数のデータをまとめる（配列 `T[]`・`Map`・`Set`）

> **このページのゴール**: 複数のデータを扱うときに、配列・`Map`・`Set` から目的に合う1つを選び、追加・検索・削除ができるようになること。

---

## 1. 入れ物の選び方（上から順に当てはまるものを1つ選ぶ：排他な3択）

| 順番 | 質問 | 選ぶ入れ物 | 代表例 |
|---|---|---|---|
| **1** | **「キー（ID やコード）」で 1 件をすぐ引きたいか？** | `Map<K, V>` | 商品コード → 価格 |
| **2** | **「すでに登録済みか」の重複チェック・存在確認だけしたいか？** | `Set<T>` | 処理済み ID の集合 |
| **3** | **それ以外（順番に並べて増減・絞り込み・合計したい）** | 配列 `T[]` | 書籍一覧（一番よく使う） |

```ts
// 1. 配列 T[]: 順番に並べて増減する
const books: string[] = ["吾輩は猫である", "こころ"];
books.push("三四郎");
books.splice(0, 1); // 先頭を削除
console.log("配列 件数:", books.length, "/ 先頭:", books[0]);

// 2. Map<K, V>: キーで 1 件をすぐ引く
const prices: Map<string, number> = new Map<string, number>();
prices.set("B001", 500);
prices.set("B002", 800);
const foundPrice: number | undefined = prices.get("B001");
if (foundPrice !== undefined) {
  console.log("Map B001:", foundPrice + "円");
}

// 3. Set<T>: 重複を許さず存在確認する
const seenIds: Set<string> = new Set<string>();
seenIds.add("U01");
seenIds.add("U01"); // 重複しても 1 件のまま
console.log("Set 件数:", seenIds.size, "/ U01あり:", seenIds.has("U01"));
// 出力:
// 配列 件数: 2 / 先頭: こころ
// Map B001: 500円
// Set 件数: 1 / U01あり: true
```

---

次へ → [基礎 06：`interface`・オブジェクト・`type`・`class`](./06-objects-types.md)
