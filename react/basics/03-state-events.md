[← React 教科書の目次へ戻る](../README.md)

# 基礎 03：`useState`・入力欄（`onChange`）・ボタン（`onClick`）

> **このページのゴール**: 画面が覚える値（`State`）を `useState` で作り、入力やクリックに応じて画面を書き換えられるようになること。

---

## 1. `useState` とイベントの基本（項目別の整理）

| やりたいこと | 使う部品 | 意味 |
|---|---|---|
| **画面が覚える値を作る** | `const state = useState<string>("");` | `state[0]` が現在の値、`state[1]` が書き換え用の関数 |
| **入力欄の文字を覚える** | `onChange={handleChange}` | 入力のたびに `e.target.value` で文字を取り出して更新関数へ渡す |
| **ボタン押下で処理する** | `onClick={handleClick}` | クリック時に動く関数を渡す（`handleClick()` と `()` を付けない） |

```tsx
import { useState } from "react";
import type { ChangeEvent, ReactElement } from "react";

export function NameForm(): ReactElement {
  const nameState = useState<string>("");
  const name: string = nameState[0];
  const setName = nameState[1];

  const greetingState = useState<string>("未入力");
  const greeting: string = greetingState[0];
  const setGreeting = greetingState[1];

  function handleChange(e: ChangeEvent<HTMLInputElement>): void {
    setName(e.target.value);
  }

  function handleClick(): void {
    setGreeting("こんにちは、" + name + "さん");
  }

  return (
    <div>
      <input value={name} onChange={handleChange} />
      <button onClick={handleClick}>あいさつ</button>
      <p>{greeting}</p>
    </div>
  );
}
// 画面の動き:
// 初期表示: 入力欄は空、下に「未入力」
// 「たろう」と入力して [あいさつ] を押す → 「こんにちは、たろうさん」に変わる
```

---

次へ → [基礎 04：一覧を画面に出して増減させる](./04-lists.md)
