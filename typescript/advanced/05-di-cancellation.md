[← TypeScript 教科書の目次へ戻る](../README.md)

# 発展 05：テストでの部品差し替え（DI）と途中キャンセル（`AbortController`）

> **このページのゴール**: 外部通信を行う関数をテストで偽物に差し替えられるようにし、`AbortController` で時間切れや途中停止ができるようになること。

---

## 1. 差し替えとキャンセルの部品（項目別の整理）

| やりたいこと | 使う部品 | ポイント |
|---|---|---|
| **テストで通信先を偽物に差し替える** | 取得関数を**引数で受け取る** | 関数の中で直接 `fetch` を呼ぶのをやめ、`(id: string) => Promise<Book \| null>` を渡す |
| **通信や待機を途中で止める** | `AbortController` / `AbortSignal` | `controller.abort()` や `AbortSignal.timeout(ms)` で中断信号を送る |

```ts
interface Book {
  readonly id: string;
  readonly title: string;
}

type FetchBookById = (id: string, signal?: AbortSignal) => Promise<Book | null>;

async function getBookLabelAsync(
  id: string,
  fetchBook: FetchBookById,
  signal?: AbortSignal,
): Promise<string> {
  const book = await fetchBook(id, signal);
  return book === null ? "見つかりません" : `[${book.id}] ${book.title}`;
}

// テスト用ダミー関数とタイムアウト信号の組み合わせ
const fakeFetch: FetchBookById = async (id, signal) => {
  if (signal?.aborted) {
    throw new Error("aborted");
  }
  return id === "1" ? { id: "1", title: "こころ" } : null;
};

async function main(): Promise<void> {
  const controller = new AbortController();
  console.log("正常:", await getBookLabelAsync("1", fakeFetch, controller.signal));

  controller.abort();
  try {
    await getBookLabelAsync("1", fakeFetch, controller.signal);
  } catch (err: unknown) {
    console.log("中断後:", err instanceof Error ? err.message : String(err));
  }
}

void main();
// 出力:
// 正常: [1] こころ
// 中断後: aborted
```

---

次へ → [発展 06：型の再利用と変形（`<T>`・`Pick`・`Omit`・`Partial`・`Record`・`keyof`）](./06-generics-utility.md)
