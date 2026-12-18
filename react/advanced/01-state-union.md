[← React 教科書の目次へ戻る](../README.md)

# 発展 01：矛盾しない状態設計（ユニオン `State`）と派生値

> **このページのゴール**: 「読込中なのにエラー文字も出ている」ような矛盾した状態を型で防ぎ、計算で出せる値を `useState` に入れずに済むようになること。

---

## 1. 状態設計の改善（項目別の整理）

| 基礎編での困りごと | 発展編で選ぶ設計 | 理由 |
|---|---|---|
| `isLoading` と `error` と `data` を別々の `useState` にすると矛盾が起きる | **判別可能なユニオン型 `LoadState`** にまとめる | `status` が `"loading"` / `"error"` / `"ready"` のどれか1つに決まる |
| 「件数」や「税込合計」まで `useState` に入れて更新漏れが起きる | **派生値（`const count = items.length;`）** として描画時に計算する | 二重管理をなくし、常に最新の値と一致する |

```tsx
import { useState } from "react";
import type { ReactElement } from "react";

type LoadState =
  | { readonly status: "loading" }
  | { readonly status: "error"; readonly message: string }
  | { readonly status: "ready"; readonly items: readonly string[] };

export function BooksView(): ReactElement {
  const [state] = useState<LoadState>({ status: "ready", items: ["こころ", "三四郎"] });

  if (state.status === "loading") {
    return <p>読み込み中...</p>;
  }
  if (state.status === "error") {
    return <p>エラー: {state.message}</p>;
  }

  // 派生値：useState に入れず state.items から毎回計算する
  const totalCount = state.items.length;

  return (
    <div>
      <p>合計: {totalCount}冊</p>
      <ul>
        {state.items.map((title) => (
          <li key={title}>{title}</li>
        ))}
      </ul>
    </div>
  );
}
// 画面表示: 「合計: 2冊」の下に「こころ」「三四郎」の2行
```

---

次へ → [発展 02：状態と取得ロジックをカスタムフックへ切り出す](./02-custom-hooks.md)
