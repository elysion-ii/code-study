[← React 教科書の目次へ戻る](../README.md)

# 発展 02：状態と取得ロジックを画面から切り出す（カスタムフック）

> **このページのゴール**: コンポーネントの中に `useState` と `useEffect` が溢れるのを防ぎ、`useBooks` のようなカスタムフックへ切り出せるようになること。

---

## 1. カスタムフックのルール（項目別の整理）

| ルール | 理由 |
|---|---|
| **名前を `use` で始める**（例：`useBookTitle`） | React が「これはフックだ」と認識し、呼び出し規則をチェックできるようにするため |
| **返すものを「状態と操作関数」に絞る** | 画面コンポーネントは「受け取った値をどう見せるか」だけに専念できる |

```tsx
import { useEffect, useState } from "react";
import type { ReactElement } from "react";

function useBookTitle(bookId: string): { title: string; isLoading: boolean } {
  const [title, setTitle] = useState<string>("");
  const [isLoading, setIsLoading] = useState<boolean>(true);

  useEffect(() => {
    setIsLoading(true);
    setTitle("書籍#" + bookId);
    setIsLoading(false);
  }, [bookId]);

  return { title, isLoading };
}

export function BookTitleBadge({ bookId }: { bookId: string }): ReactElement {
  const { title, isLoading } = useBookTitle(bookId);
  return <span>{isLoading ? "読込中" : title}</span>;
}
// 画面表示: bookId="1" のとき「書籍#1」が表示される
```

---

次へ → [発展 03：アンマウント・連打で壊れない非同期取得（`AbortController`）](./03-async-cleanup.md)
