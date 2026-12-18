[← React 教科書の目次へ戻る](../README.md)

# 基礎 01：React・JSX・Vite の仕組みと最小コンポーネント

> **このページのゴール**: Vite で React + TypeScript プロジェクトを作り、1つの画面部品（コンポーネント）を動かせるようになること。

---

## 1. セットアップと起動（順に実行）

| 順番 | やること | コマンド |
|---|---|---|
| **1** | プロジェクト作成 | `npm create vite@latest my-react -- --template react-ts` |
| **2** | 移動して依存を入れる | `cd my-react && npm install` |
| **3** | 開発サーバー起動 | `npm run dev` |

```tsx
import type { ReactElement } from "react";

export function App(): ReactElement {
  const title: string = "読書メモ";
  return (
    <main>
      <h1>{title}</h1>
      <p>最初の React 画面です。</p>
    </main>
  );
}
// 画面表示: 見出し「読書メモ」とその下に「最初の React 画面です。」が表示される
```

- **つまずきやすい点**: コンポーネント名の先頭は必ず大文字（`App`）にします。小文字（`app`）にすると通常の HTML タグ扱いになって動きません。

---

次へ → [基礎 02：部品を作る・`props` を渡す・`if` で出し分ける](./02-components-props.md)
