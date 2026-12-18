[← React 教科書の目次へ戻る](../README.md)

# 基礎 05：外部 API から初回読み込みする（`useEffect`）

> **このページのゴール**: 画面が最初に表示されたタイミングで外部 API からデータを読み込み、「読込中」「エラー」「取得結果」を出し分けられるようになること。

---

## 1. `useEffect` の基本（項目別の整理）

| 部品 | 役割 |
|---|---|
| **`useEffect(関数, [])`** | 第2引数に空配列 `[]` を渡すと、「画面が最初に表示されたとき1回だけ」動く |
| **`isLoading` / `errorMessage`** | 通信中の表示と失敗時の案内を `if` 文で出し分ける |

```tsx
import { useEffect, useState } from "react";
import type { ReactElement } from "react";

export function BookLoader(): ReactElement {
  const loadingState = useState<boolean>(true);
  const isLoading: boolean = loadingState[0];
  const setIsLoading = loadingState[1];

  const titleState = useState<string>("");
  const title: string = titleState[0];
  const setTitle = titleState[1];

  const errorState = useState<string>("");
  const errorMessage: string = errorState[0];
  const setErrorMessage = errorState[1];

  useEffect(function () {
    async function load(): Promise<void> {
      try {
        const res: Response = await fetch("/api/book/1");
        if (!res.ok) {
          setErrorMessage("取得に失敗しました");
          return;
        }
        const data = (await res.json()) as { title: string };
        setTitle(data.title);
      } catch (_err: unknown) {
        setErrorMessage("通信エラーです");
      } finally {
        setIsLoading(false);
      }
    }
    void load();
  }, []);

  if (isLoading) {
    return <p>読み込み中...</p>;
  }
  if (errorMessage !== "") {
    return <p>{errorMessage}</p>;
  }
  return <p>書名: {title}</p>;
}
// 画面の動き:
// 初回表示: 「読み込み中...」
// API 成功後: 「書名: こころ」に変わる（失敗時はエラーメッセージに変わる）
```

---

次へ → [発展 01：矛盾しない状態設計と派生値](../advanced/01-state-union.md)
