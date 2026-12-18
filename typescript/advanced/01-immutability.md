[← TypeScript 教科書の目次へ戻る](../README.md)

# 発展 01：書き換えを防ぐ（`readonly`・`ReadonlyArray`・`as const`・浅いコピーの注意）

> **このページのゴール**: 「気づかないうちに配列やオブジェクトが書き換わっていた」というバグを、型チェックで防げるようになること。

---

## 1. 基礎編での困りごと → 選ぶ部品（項目別の対応表）

| 基礎編での困りごと | 選ぶ部品 | 何が防げるか |
|---|---|---|
| オブジェクトの項目をあとから書き換えられたくない | `readonly` | `book.price = 100;` を型エラーで止める |
| 渡した配列に `.push()` や `.sort()` をされたくない | `readonly T[]`（`ReadonlyArray<T>`） | 元の配列を壊すメソッドを禁止する |
| 配列やオブジェクトの中身を具体的な値のまま固定したい | `as const` | すべての項目を読み取り専用＋具体的な値型に固定する |

```ts
interface ImmutableBook {
  readonly id: string;
  readonly title: string;
  readonly tags: readonly string[];
}

const original: ImmutableBook = {
  id: "B001",
  title: "こころ",
  tags: ["名作"],
};

// スプレッドで外側の箱だけ新しくコピーした例（tags 配列は同じ箱を共有する＝浅いコピー）
const copied: ImmutableBook = { ...original, title: "こころ（改訂）" };
const roles = ["admin", "user"] as const;

console.log("元の書名:", original.title, "/ コピーの書名:", copied.title);
console.log("as const 配列:", roles[0], roles[1]);
// 出力:
// 元の書名: こころ / コピーの書名: こころ（改訂）
// as const 配列: admin user
```

- **浅いコピーの注意点**: `{ ...original }` は外側の箱だけを新しく作るため、中に入っている配列（`tags`）などは元のオブジェクトと同じ実体を指します。`readonly string[]` を付けておけば、誤って `.push()` するのを防げます。

---

次へ → [発展 02：配列の絞り込み・変換・集計（`filter`・`map`・`find`・`reduce`）](./02-array-methods.md)
