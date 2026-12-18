[← React 教科書の目次へ戻る](../README.md)

# 発展 05：表示専用コンポーネントとコールバック `props`

> **このページのゴール**: 「状態を持つ親」と「表示とイベント通知だけを担当する子」に分けて、部品を再利用しやすくできるようになること。

---

## 1. 役割分担（排他な2役）

| 部品 | 持つもの | やらないこと |
|---|---|---|
| **親コンポーネント** | `useState` と更新関数 | 1行ごとの細かい見た目タグを大量に抱える |
| **子（表示専用）コンポーネント** | `props`（データと `onDelete` などのコールバック関数） | 自分で勝手に `useState` でデータをコピーして持つ |

```tsx
import { useState } from "react";
import type { ReactElement } from "react";

interface BookRowProps {
  readonly id: number;
  readonly title: string;
  readonly onDelete: (id: number) => void;
}

function BookRow({ id, title, onDelete }: BookRowProps): ReactElement {
  return (
    <li>
      <span>{title}</span>
      <button onClick={() => onDelete(id)}>削除</button>
    </li>
  );
}

export function BookListPage(): ReactElement {
  const [books, setBooks] = useState([
    { id: 1, title: "吾輩は猫である" },
    { id: 2, title: "こころ" },
  ]);

  function handleDelete(targetId: number): void {
    setBooks((prev) => prev.filter((b) => b.id !== targetId));
  }

  return (
    <ul>
      {books.map((b) => (
        <BookRow key={b.id} id={b.id} title={b.title} onDelete={handleDelete} />
      ))}
    </ul>
  );
}
// 画面の動き: 1行目の [削除] を押すと親の handleDelete(1) が動き、「こころ」だけの1行になる
```

---

次へ → [③ 読み方編（翻訳カード辞書）](../reading.md) / [④ `dev-standards` 編](../dev-standards.md)
