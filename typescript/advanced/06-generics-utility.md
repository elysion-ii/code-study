[← TypeScript 教科書の目次へ戻る](../README.md)

# 発展 06：型の再利用と安全な変形（ジェネリクス・`Pick`・`Omit`・`Partial`・`Record`）

> **このページのゴール**: 既存の `interface` をコピーして増やす代わりに、型を組み合わせて安全に再利用できるようになること。

---

## 1. よく使う型変換部品（項目別の整理）

| やりたいこと | 使う部品 | 例 |
|---|---|---|
| **扱う型をあとから差し込める関数を作る** | ジェネリクス `<T>` | `function firstItem<T>(items: readonly T[]): T \| undefined` |
| **必要な項目だけ抜き出す／除外する** | `Pick<T, K>` / `Omit<T, K>` | `Omit<Book, "id">`（ID だけ除いた登録用型） |
| **全項目を省略可能にする（部分更新用）** | `Partial<T>` | `Partial<Book>` |
| **キーと値の型をそろえた辞書型を作る** | `Record<K, V>` | `Record<string, number>` |
| **キー名の一覧／特定項目の型を取り出す** | `keyof T` / `T["id"]` | `keyof Book`／`Book["id"]` |

```ts
interface Book {
  readonly id: string;
  readonly title: string;
  readonly priceYen: number;
}

type NewBookInput = Omit<Book, "id">;
type BookPatch = Partial<NewBookInput>;
type BookId = Book["id"]; // string 型

function firstItem<T>(items: readonly T[]): T | undefined {
  return items[0];
}

const draft: NewBookInput = { title: "こころ", priceYen: 500 };
const patch: BookPatch = { priceYen: 450 };
const firstId: BookId | undefined = firstItem<BookId>(["B001", "B002"]);

console.log("新規:", draft.title, "/ 更新案:", patch.priceYen, "/ 先頭ID:", firstId);
// 出力: 新規: こころ / 更新案: 450 / 先頭ID: B001
```

---

次へ → [③ 読み方編（翻訳カード辞書）](../reading.md) / [④ `dev-standards` 編](../dev-standards.md)
