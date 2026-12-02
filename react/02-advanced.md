# React の教科書 ② 発展編（綺麗な書き方と省略記法）

> **この教科書のゴール**: [① 基礎編（`01-basics.md`）](./01-basics.md) で動かせるようになった React 画面を、**矛盾しない状態設計・カスタムフック・クリーンアップ付き非同期取得・Zod フォーム**へ引き上げ、現場の JSX / React 省略記法も基礎編の形に戻して読めるようになること。

---

## 目次

- [第1章 基礎編の書き方 → 綺麗な書き方（ステップアップ逆引き）](#第1章-基礎編の書き方--綺麗な書き方ステップアップ逆引き)
  - [1-0. ステップアップ全体早見表](#1-0-ステップアップ全体早見表)
  - [1-1. 矛盾する画面状態を型で防ぐ（判別可能なユニオン State）](#1-1-矛盾する画面状態を型で防ぐ判別可能なユニオン-state)
  - [1-2. 計算で出せる値は useState に入れない（派生値）](#1-2-計算で出せる値は-usestate-に入れない派生値)
  - [1-3. 状態と取得ロジックを画面から切り出す（カスタムフック）](#1-3-状態と取得ロジックを画面から切り出すカスタムフック)
  - [1-4. アンマウント・連打で壊れない非同期取得（AbortController クリーンアップ）](#1-4-アンマウント連打で壊れない非同期取得abortcontroller-クリーンアップ)
  - [1-5. フォーム送信と Zod 入力検証（onSubmit ＋ preventDefault）](#1-5-フォーム送信と-zod-入力検証onsubmit--preventdefault)
  - [1-6. 表示専用コンポーネントとコールバック props](#1-6-表示専用コンポーネントとコールバック-props)
- [第2章 React でよく出会う省略記法 → 基礎編（省略しない形）の逆引き表](#第2章-react-でよく出会う省略記法--基礎編省略しない形の逆引き表)

---

## 第1章 基礎編の書き方 → 綺麗な書き方（ステップアップ逆引き）

### 1-0. ステップアップ全体早見表

| 基礎編の書き方 | 困り始めるサイン | 発展編で選ぶ部品 | 節 |
|---|---|---|---|
| `isLoading`・`error`・`data` を別々の `useState` | 「読込中なのにエラーも出ている」矛盾状態が起きる | 判別可能なユニオン型1つの `useState` | [1-1](#1-1-矛盾する画面状態を型で防ぐ判別可能なユニオン-state) |
| `totalPrice` や `count` まで `useState` に保存 | 追加や削除のたびに合計の更新を忘れてズレる | レンダリング中に計算する**派生値** | [1-2](#1-2-計算で出せる値は-usestate-に入れない派生値) |
| 1つのコンポーネントに `useState` と `useEffect` が大量 | 画面タグ（JSX）が読めず再利用もできない | カスタムフック（`useBooks` 等） | [1-3](#1-3-状態と取得ロジックを画面から切り出すカスタムフック) |
| `useEffect` で `fetch` しっぱなし | 検索語を素早く変えると古い応答が新しい結果を上書きする | クリーンアップ関数 ＋ `AbortController` | [1-4](#1-4-アンマウント連打で壊れない非同期取得abortcontroller-クリーンアップ) |
| ボタン `onClick` で手書き `if` チェック | Enter キーで送信できず、検証ルールも散らばる | `<form onSubmit>` ＋ `preventDefault()` ＋ Zod | [1-5](#1-5-フォーム送信と-zod-入力検証onsubmit--preventdefault) |
| 1コンポーネントに全画面ベタ書き | 見た目変更と状態変更が絡み合う | 表示専用コンポーネント ＋ コールバック `props` | [1-6](#1-6-表示専用コンポーネントとコールバック-props) |

---

### 1-1. 矛盾する画面状態を型で防ぐ（判別可能なユニオン State）

| 状態 | 持つデータ |
|---|---|
| `loading` | なし |
| `error` | `message: string` のみ |
| `success` | `items: readonly Book[]` のみ |

```tsx
import { useState } from "react";
import type { ReactElement } from "react";

interface Book {
  readonly id: number;
  readonly title: string;
}

// 【宣言】同時に2つ以上になり得ない状態を1つの型へまとめる
type LoadState =
  | { readonly status: "loading" }
  | { readonly status: "error"; readonly message: string }
  | { readonly status: "success"; readonly items: readonly Book[] };

export function BookPanel(): ReactElement {
  const [state, setState] = useState<LoadState>({ status: "loading" });

  function showSample(): void {
    setState({ status: "success", items: [{ id: 1, title: "こころ" }] });
  }

  function showError(): void {
    setState({ status: "error", message: "読み込みに失敗しました。" });
  }

  return (
    <div>
      <button type="button" onClick={showSample}>成功にする</button>
      <button type="button" onClick={showError}>エラーにする</button>

      {state.status === "loading" && <p>読み込み中...</p>}
      {state.status === "error" && <p>エラー: {state.message}</p>}
      {state.status === "success" && (
        <ul>
          {state.items.map((book) => (
            <li key={book.id}>{book.title}</li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

- **画面の変化**: 「成功にする」を押すと一覧だけ、「エラーにする」を押すとエラー文だけに排他的に切り替わり、両方が同時表示されるバグが型レベルで起きなくなります。

---

### 1-2. 計算で出せる値は `useState` に入れない（派生値）

| 値の種類 | 置き場所 |
|---|---|
| 元のデータ（書籍一覧・検索キーワード） | `useState` |
| 元データから計算できる値（合計金額・絞り込み結果・件数） | 関数本体で普通に計算する（`useState` にしない） |

```tsx
import { useState } from "react";
import type { ReactElement } from "react";

interface Book {
  readonly id: number;
  readonly title: string;
  readonly priceYen: number;
}

export function BookSummary(): ReactElement {
  const [books, setBooks] = useState<readonly Book[]>([
    { id: 1, title: "坊っちゃん", priceYen: 400 },
  ]);

  // 派生値：books が変わるたびに自動で最新値になる（更新忘れゼロ）
  const totalYen = books.reduce((sum, b) => sum + b.priceYen, 0);

  return (
    <div>
      <button
        type="button"
        onClick={() => setBooks([...books, { id: books.length + 1, title: "こころ", priceYen: 500 }])}
      >
        500円の本を追加
      </button>
      <p>件数: {books.length}件 / 合計: {totalYen}円</p>
    </div>
  );
}
```

- **操作前後の画面変化**: 初期は `件数: 1件 / 合計: 400円` → ボタンを1回押すと自動で `件数: 2件 / 合計: 900円` に変わる。

---

### 1-3. 状態と取得ロジックを画面から切り出す（カスタムフック）

`use` で始まる関数（例：`useBookList`）へ `useState` と操作関数を切り出すと、画面コンポーネントは「表示とイベントの接続」だけに集中できます。

```tsx
import { useState } from "react";
import type { ReactElement } from "react";

interface Book {
  readonly id: number;
  readonly title: string;
}

// 【宣言】カスタムフック（状態と操作だけを持つ）
function useBookList(initial: readonly Book[]) {
  const [books, setBooks] = useState<readonly Book[]>(initial);

  const addBook = (title: string): void => {
    const trimmed = title.trim();
    if (trimmed.length === 0) return;
    setBooks((prev) => [...prev, { id: prev.length + 1, title: trimmed }]);
  };

  return { books, addBook };
}

// 【使い方】画面コンポーネントは見た目だけを書く
export function BookScreen(): ReactElement {
  const { books, addBook } = useBookList([{ id: 1, title: "坊っちゃん" }]);

  return (
    <div>
      <button type="button" onClick={() => addBook("こころ")}>追加</button>
      <p>登録数: {books.length}件</p>
    </div>
  );
}
```

---

### 1-4. アンマウント・連打で壊れない非同期取得（`AbortController` クリーンアップ）

`useEffect` から返す関数（クリーンアップ関数）は、**次の検索が始まる直前や画面を閉じた直後**に呼ばれます。ここで `controller.abort()` すると古い通信を確実に止められます。

```tsx
import { useEffect, useState } from "react";
import type { ReactElement } from "react";

export function SearchResults({ keyword }: { readonly keyword: string }): ReactElement {
  const [items, setItems] = useState<readonly string[]>([]);

  useEffect(() => {
    const controller = new AbortController();

    async function search(): Promise<void> {
      try {
        const res = await fetch(`/api/books?keyword=${encodeURIComponent(keyword)}`, {
          signal: controller.signal,
        });
        if (!res.ok) return;
        const data = (await res.json()) as { titles: string[] };
        setItems(data.titles);
      } catch (err: unknown) {
        // キャンセルによる中断は正常動作なので無視する
        if (err instanceof DOMException && err.name === "AbortError") return;
      }
    }

    search();
    return () => controller.abort(); // keyword が変わる・画面が閉じると前回通信を中断
  }, [keyword]);

  return <ul>{items.map((t) => <li key={t}>{t}</li>)}</ul>;
}
```

---

### 1-5. フォーム送信と Zod 入力検証（`onSubmit` ＋ `preventDefault`）

```tsx
import { useState } from "react";
import type { FormEvent, ReactElement } from "react";
import { z } from "zod";

const formSchema = z.object({
  title: z.string().trim().min(1, "書名を入力してください。"),
  priceYen: z.coerce.number().int("整数で入力してください。").min(0, "0円以上にしてください。"),
});

export function BookForm({ onAdd }: { readonly onAdd: (title: string, priceYen: number) => void }): ReactElement {
  const [title, setTitle] = useState("");
  const [priceText, setPriceText] = useState("");
  const [errors, setErrors] = useState<readonly string[]>([]);

  const handleSubmit = (event: FormEvent<HTMLFormElement>): void => {
    event.preventDefault(); // ブラウザのページ再読み込みを止める
    const parsed = formSchema.safeParse({ title, priceYen: priceText });
    if (!parsed.success) {
      setErrors(parsed.error.issues.map((i) => i.message));
      return;
    }

    onAdd(parsed.data.title, parsed.data.priceYen);
    setTitle("");
    setPriceText("");
    setErrors([]);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input value={title} onChange={(e) => setTitle(e.target.value)} placeholder="書名" />
      <input value={priceText} onChange={(e) => setPriceText(e.target.value)} placeholder="価格" />
      <button type="submit">登録</button>
      {errors.length > 0 && <p>{errors.join(" / ")}</p>}
    </form>
  );
}
```

- **操作前後の画面変化**: 空のまま Enter または「登録」を押すとエラー文が表示され、正常値を入れると親の `onAdd` が呼ばれて入力欄とエラーが消えます。

---

### 1-6. 表示専用コンポーネントとコールバック `props`

| コンポーネントの役割 | 特徴 |
|---|---|
| 親（状態を持つ側） | `useState` を管理し、値と「押されたときに呼ぶ関数」を子へ渡す |
| 子（表示専用） | 受け取った `props` を描画し、操作されたらコールバックを呼ぶだけ |

```tsx
import type { ReactElement } from "react";

interface BookRowProps {
  readonly id: number;
  readonly title: string;
  readonly onDelete: (id: number) => void;
}

// 表示とイベント通知だけを担当する子コンポーネント
export function BookRow({ id, title, onDelete }: BookRowProps): ReactElement {
  return (
    <li>
      <span>{title}</span>
      <button type="button" onClick={() => onDelete(id)}>削除</button>
    </li>
  );
}
```

---

## 第2章 React でよく出会う省略記法 → 基礎編（省略しない形）の逆引き表

| 省略した書き方 | 省略しない形（基礎編の形） | 動作上の注意点 |
|---|---|---|
| `const [count, setCount] = useState(0);` | `const s = useState<number>(0); const count = s[0]; const setCount = s[1];` | 配列分割代入。初期値 `0` から型 `<number>` も推論される |
| `function Card({ title, price }: Props)` | `function Card(props: Props) { const title = props.title; ... }` | props のオブジェクト分割代入 |
| `setBooks([...books, newBook])` | `const next = books.slice(); next.push(newBook); setBooks(next);` | スプレッドで新しい配列を作って渡す |
| `setBooks((prev) => [...prev, newBook])` | 直前の最新 State `prev` を受け取って次を返す関数型更新 | **違い**: 連続更新しても古い State を上書きしない |
| `{books.map((b) => <li key={b.id}>{b.title}</li>)}` | `for...of` で `ReactElement[]` に積んで `{listItems}` | 配列をそのまま JSX 要素の配列へ変換する |
| `{isError && <p>エラー</p>}` | `let el = null; if (isError) { el = <p>エラー</p>; }` | **注意**: 左辺が数値 `0` だと画面に `0` が表示される。必ず `count > 0 && ...` のように `boolean` にする |
| `{isLoading ? <p>読込中</p> : <List />}` | `if (isLoading) { ... } else { ... }` | 三項演算子による2択描画 |
| `onClick={() => onDelete(id)}` | `function handleClick() { onDelete(id); }` を渡す | 引数付きコールバックを呼ぶためのインラインアロー関数 |

---

## 次のステップ

`elysion-ii/dev-standards`（v5.0.1 時点）の共有ルールを React へ適用した3段階比較は、**[③ `dev-standards` 編（`03-dev-standards.md`）](./03-dev-standards.md)** に進んでください。
