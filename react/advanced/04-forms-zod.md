[← React 教科書の目次へ戻る](../README.md)

# 発展 04：フォーム送信と Zod 入力検証（`onSubmit` ＋ `preventDefault`）

> **このページのゴール**: `<form>` の送信時にページ全体が再読み込みされるのを止め（`e.preventDefault()`）、Zod で入力エラーを画面へ表示できるようになること。

---

## 1. フォーム送信の基本（項目別の整理）

| 部品 | 役割 |
|---|---|
| **`e.preventDefault()`** | ブラウザ既定の「ページ再読み込み送信」を止める |
| **`safeParse`** | Zod で検証し、失敗したらエラーメッセージを `State` にセットして画面へ出す |

```tsx
import { useState } from "react";
import type { FormEvent, ReactElement } from "react";
import { z } from "zod";

const FormSchema = z.object({
  title: z.string().trim().min(1, "書名を入力してください"),
});

export function AddBookForm({ onCreated }: { onCreated: (title: string) => void }): ReactElement {
  const [title, setTitle] = useState<string>("");
  const [error, setError] = useState<string>("");

  function handleSubmit(e: FormEvent<HTMLFormElement>): void {
    e.preventDefault();
    const parsed = FormSchema.safeParse({ title });
    if (!parsed.success) {
      setError(parsed.error.issues[0]?.message ?? "入力エラー");
      return;
    }
    setError("");
    onCreated(parsed.data.title);
    setTitle("");
  }

  return (
    <form onSubmit={handleSubmit}>
      <input value={title} onChange={(e) => setTitle(e.target.value)} />
      <button type="submit">登録</button>
      {error !== "" && <p>{error}</p>}
    </form>
  );
}
// 画面の動き: 空のまま [登録] を押すと「書名を入力してください」が表示される
```

---

次へ → [発展 05：表示専用コンポーネントとコールバック `props`](./05-presentational.md)
