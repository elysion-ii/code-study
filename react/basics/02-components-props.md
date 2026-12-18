[← React 教科書の目次へ戻る](../README.md)

# 基礎 02：部品を作る・`props` を渡す・`if` で出し分ける

> **このページのゴール**: 親コンポーネントから子コンポーネントへ `props` でデータを渡し、`if` 文で表示を出し分けられるようになること。

---

## 1. 親から子へデータを渡す仕組み（項目別の整理）

| やりたいこと | 書き方 | 説明 |
|---|---|---|
| **渡すデータの形を決める** | `interface BookCardProps { ... }` | 子部品が受け取る項目と型を定義する |
| **親から子へ渡す** | `<BookCard title="こころ" isSoldOut={false} />` | 文字列以外は `{ }` で囲む |
| **条件で表示を変える** | 関数の上で `if` 文を使って文字列やタグを変える | 基礎編では三項演算子 `? :` を使わず素直に `if` で書く |

```tsx
import type { ReactElement } from "react";

interface BookCardProps {
  title: string;
  price: number;
  isSoldOut: boolean;
}

function BookCard(props: BookCardProps): ReactElement {
  let badgeText: string = "在庫あり";
  if (props.isSoldOut) {
    badgeText = "売切";
  }

  return (
    <div>
      <strong>{props.title}</strong>（{props.price}円） - {badgeText}
    </div>
  );
}

export function App(): ReactElement {
  return (
    <div>
      <BookCard title="こころ" price={500} isSoldOut={false} />
      <BookCard title="三四郎" price={600} isSoldOut={true} />
    </div>
  );
}
// 画面表示:
// こころ（500円） - 在庫あり
// 三四郎（600円） - 売切
```

---

次へ → [基礎 03：`useState`・入力欄・ボタン](./03-state-events.md)
