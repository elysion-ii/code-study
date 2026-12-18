[← React 教科書の目次へ戻る](../README.md)

# 基礎 04：一覧を画面に出して増減させる（配列コピーと `key`）

> **このページのゴール**: 配列の `State` を壊さずに `.slice()` でコピーして増減させ、`for...of` と `key` で一覧を画面へ出せるようになること。

---

## 1. 一覧更新のルール（項目別の整理）

| ルール | 理由 |
|---|---|
| **`books.push(...)` で直接変えず `.slice()` でコピーしてから渡す** | 同じ配列のまま中身だけ変えると、React が「変化した」と気づけず再描画されないため |
| **各行に `key={book.id}` を付ける** | どの行が増えた・消えたかを React が正しく見分けるため |

```tsx
import { useState } from "react";
import type { ReactElement } from "react";

interface BookItem {
  id: number;
  title: string;
}

export function BookList(): ReactElement {
  const listState = useState<BookItem[]>([{ id: 1, title: "こころ" }]);
  const books: BookItem[] = listState[0];
  const setBooks = listState[1];

  function handleAdd(): void {
    const next: BookItem[] = books.slice();
    next.push({ id: books.length + 1, title: "新しい本" });
    setBooks(next);
  }

  const listItems: ReactElement[] = [];
  for (const book of books) {
    listItems.push(<li key={book.id}>{book.title}</li>);
  }

  return (
    <div>
      <button onClick={handleAdd}>1冊追加</button>
      <ul>{listItems}</ul>
    </div>
  );
}
// 画面の動き:
// 初期表示: 「こころ」の1行
// [1冊追加] を押す → 「こころ」「新しい本」の2行に増える
```

---

次へ → [基礎 05：外部 API から初回読み込みする（`useEffect`）](./05-effect-fetch.md)
