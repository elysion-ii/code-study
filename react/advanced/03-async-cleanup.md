[← React 教科書の目次へ戻る](../README.md)

# 発展 03：アンマウント・連打で壊れない非同期取得（`AbortController`）

> **このページのゴール**: 通信の途中で別画面へ移ったときや連続クリック時に、古い通信の結果で画面が上書きされるのを `useEffect` のクリーンアップで防げるようになること。

---

## 1. クリーンアップ関数の動き（項目別の整理）

| タイミング | 動く処理 |
|---|---|
| **依存値が変わる／画面から消える直前** | `useEffect` が `return` したクリーンアップ関数（`controller.abort()`）が自動で呼ばれる |
| **中断エラー（`AbortError`）が起きたとき** | 正常なキャンセルなので画面にエラーを出さず無視する |

```tsx
import { useEffect, useState } from "react";
import type { ReactElement } from "react";

export function SearchResult({ query }: { query: string }): ReactElement {
  const [result, setResult] = useState<string>("待機中");

  useEffect(() => {
    const controller = new AbortController();

    async function run(): Promise<void> {
      try {
        const res = await fetch("/api/search?q=" + encodeURIComponent(query), {
          signal: controller.signal,
        });
        if (res.ok) {
          setResult(await res.text());
        }
      } catch (err: unknown) {
        if (err instanceof DOMException && err.name === "AbortError") {
          return; // キャンセル時は何もしない
        }
        setResult("取得失敗");
      }
    }

    void run();
    return () => controller.abort(); // 次回実行前・画面離脱時に前の通信を止める
  }, [query]);

  return <p>{result}</p>;
}
// 画面の動き: query が連続で変わっても、前の通信は abort され最新の結果だけが表示される
```

---

次へ → [発展 04：フォーム送信と Zod 入力検証（`onSubmit`）](./04-forms-zod.md)
