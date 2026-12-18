# React の教科書 ① 基礎編（省略なしの最小構成）

> **この教科書のゴール**: 最初から綺麗に書けなくても、**1人で動く React 画面（入力欄・ボタン・一覧の追加と削除・API からの読み込み）を白紙から作れるようになる**こと。
>
> - **書き方をそろえています**: アロー関数 `=>`・配列高階メソッド（`map` / `filter`）・分割代入・スプレッド `...`・`?.`・`??`・三項演算子 `? :` を使わず、`function`・`for...of`・`if`・`.slice()` の素直な形だけで書きます（実務でよく見る `const [x, setX] = useState(...)` や `.map(...)` との対応は [④ 読み方編](./04-reading.md) にまとめています）。
> - **確認方法**: 各コード例の下に、操作前後の画面変化を明記しています。

---

## 目次（やりたいことから引く）

- [第0章 最初の1歩（React・JSX・Vite の仕組みと最小起動）](#第0章-最初の1歩reactjsxvite-の仕組みと最小起動)
- [第1章 画面の部品を作る・データを渡す・条件で出し分ける](#第1章-画面の部品を作るデータを渡す条件で出し分ける)
- [第2章 画面の値を覚えて書き換える（`useState`・入力欄・ボタン）](#第2章-画面の値を覚えて書き換えるusestate入力欄ボタン)
- [第3章 一覧を画面に出して増減させる（配列コピーと `key`）](#第3章-一覧を画面に出して増減させる配列コピーと-key)
- [第4章 外部 API からデータを読み込んで表示する（`useEffect`）](#第4章-外部-api-からデータを読み込んで表示するuseeffect)
- [第5章 白紙から画面を作るときの4ステップ・チェックリスト](#第5章-白紙から画面を作るときの4ステップチェックリスト)

---

## 第0章 最初の1歩（React・JSX・Vite の仕組みと最小起動）

### 0-1. 登場人物と起動コマンド

| 名前 | 正体（ひとことで） | 役割 |
|---|---|---|
| **React** | 画面を作るライブラリ | 「今のデータ（State）に合わせて画面（HTML）を自動で描き直す」仕組み |
| **TSX（`.tsx`）** | TypeScript の中に HTML 風のタグ（JSX）を書けるファイル | 画面部品（コンポーネント）を書くファイル形式 |
| **Vite** | 開発サーバーとビルド道具 | ファイルを保存したらブラウザへ即反映する |

| やりたいこと | 実行するコマンド |
|---|---|
| React + TypeScript プロジェクトを作る | `npm create vite@latest my-react-app -- --template react-ts` |
| 依存導入して開発サーバーを起動する | `cd my-react-app` → `npm install` → `npm run dev` |

```tsx
// src/App.tsx（一番小さい動く画面）
import type { ReactElement } from "react";

export default function App(): ReactElement {
  return (
    <div>
      <h1>ミニ蔵書メモ</h1>
      <p>画面が表示されました。</p>
    </div>
  );
}
```

- **画面の表示**: 見出し「ミニ蔵書メモ」と「画面が表示されました。」が出る。

---

## 第1章 画面の部品を作る・データを渡す・条件で出し分ける

| やりたいこと | 使う部品 |
|---|---|
| 画面の一部を部品として切り出す | 大文字始まりの `function`（例：`BookCard`） |
| 親から子部品へデータを渡す | 引数 `props`（型は `interface` で決める） |
| 条件によって表示を切り替える | `return` の前に `if` で表示要素を変数へ入れる |

```tsx
import type { ReactElement } from "react";

// 【宣言】子部品が受け取るデータの形とコンポーネント
interface BookCardProps {
  title: string;
  priceYen: number;
  isSoldOut: boolean;
}

function BookCard(props: BookCardProps): ReactElement {
  let badgeElement: ReactElement;
  if (props.isSoldOut) {
    badgeElement = <span>【売切】</span>;
  } else {
    badgeElement = <span>【在庫あり】</span>;
  }

  return (
    <div>
      <strong>{props.title}</strong>
      <span> / {props.priceYen}円 </span>
      {badgeElement}
    </div>
  );
}

// 【使い方】親から props を渡して2件並べる
export default function App(): ReactElement {
  return (
    <div>
      <BookCard title="坊っちゃん" priceYen={400} isSoldOut={false} />
      <BookCard title="こころ" priceYen={500} isSoldOut={true} />
    </div>
  );
}
```

- **画面の表示**:
  - 1行目: `坊っちゃん / 400円 【在庫あり】`
  - 2行目: `こころ / 500円 【売切】`

---

## 第2章 画面の値を覚えて書き換える（`useState`・入力欄・ボタン）

React では普通の変数（`let count = 0`）を書き換えても画面は描き直されません。**画面に反映したい値は必ず `useState` に入れます**。

| やりたいこと | 使う部品 |
|---|---|
| 画面が覚えておく値を作る | `useState<型>(初期値)`（`[現在の値, 書き換える関数]` の2要素配列が返る） |
| 入力欄の文字変化を受け取る | `<input value={値} onChange={ハンドラ} />` |
| ボタンが押されたときの処理を動かす | `<button onClick={ハンドラ}>` |

```tsx
import { useState } from "react";
import type { ChangeEvent, ReactElement } from "react";

export default function App(): ReactElement {
  // useState は「[0]=現在の値、[1]=値を更新する関数」の配列を返す
  const countState = useState<number>(0);
  const count: number = countState[0];
  const setCount = countState[1];

  const nameState = useState<string>("");
  const name: string = nameState[0];
  const setName = nameState[1];

  function handleIncrement(): void {
    setCount(count + 1);
  }

  function handleNameChange(event: ChangeEvent<HTMLInputElement>): void {
    setName(event.target.value);
  }

  return (
    <div>
      <p>クリック回数: {count}回</p>
      <button type="button" onClick={handleIncrement}>
        +1 増やす
      </button>

      <hr />

      <input type="text" value={name} onChange={handleNameChange} placeholder="名前を入力" />
      <p>入力中の名前: {name}</p>
    </div>
  );
}
```

- **操作前後の画面変化**:
  1. 初期表示: `クリック回数: 0回`、入力欄は空、`入力中の名前: `。
  2. 「+1 増やす」ボタンを2回押す → `クリック回数: 2回` に自動で変わる。
  3. 入力欄に「太郎」と打つ → リアルタイムで `入力中の名前: 太郎` に変わる。

---

## 第3章 一覧を画面に出して増減させる（配列コピーと `key`）

| やりたいこと | 使う部品・ルール |
|---|---|
| 配列 State に要素を追加・削除する | `books.push(...)` で直接変えず、**`books.slice()` で新しい配列コピーを作ってから `setBooks(next)` を呼ぶ** |
| 配列から画面の `<li>` 一覧を作る | `for...of` で `ReactElement[]` に積み、各要素に一意な `key={book.id}` を付ける |

```tsx
import { useState } from "react";
import type { ChangeEvent, ReactElement } from "react";

interface Book {
  id: number;
  title: string;
  priceYen: number;
}

export default function App(): ReactElement {
  const booksState = useState<Book[]>([
    { id: 1, title: "坊っちゃん", priceYen: 400 },
  ]);
  const books: Book[] = booksState[0];
  const setBooks = booksState[1];

  const nextIdState = useState<number>(2);
  const nextId: number = nextIdState[0];
  const setNextId = nextIdState[1];

  const titleState = useState<string>("");
  const titleInput: string = titleState[0];
  const setTitleInput = titleState[1];

  const statusState = useState<string>("件数: 1件");
  const status: string = statusState[0];
  const setStatus = statusState[1];

  function handleTitleChange(event: ChangeEvent<HTMLInputElement>): void {
    setTitleInput(event.target.value);
  }

  function handleAdd(): void {
    const trimmed: string = titleInput.trim();
    if (trimmed.length === 0) {
      setStatus("書名を入力してください。");
      return;
    }

    // 元の配列を直接変更せず、slice() でコピーを作ってから追加する
    const nextBooks: Book[] = books.slice();
    nextBooks.push({ id: nextId, title: trimmed, priceYen: 500 });

    setBooks(nextBooks);
    setNextId(nextId + 1);
    setTitleInput("");
    setStatus("追加しました（合計: " + nextBooks.length + "件）");
  }

  function handleRemoveFirst(): void {
    if (books.length === 0) {
      return;
    }
    const nextBooks: Book[] = books.slice(1);
    setBooks(nextBooks);
    setStatus("先頭を削除しました（合計: " + nextBooks.length + "件）");
  }

  const listItems: ReactElement[] = [];
  for (const book of books) {
    listItems.push(
      <li key={book.id}>
        {book.title} / {book.priceYen}円
      </li>,
    );
  }

  return (
    <div>
      <input type="text" value={titleInput} onChange={handleTitleChange} placeholder="書名" />
      <button type="button" onClick={handleAdd}>
        追加
      </button>
      <button type="button" onClick={handleRemoveFirst}>
        先頭を削除
      </button>

      <p>{status}</p>
      <ul>{listItems}</ul>
    </div>
  );
}
```

- **操作前後の画面変化**:
  1. 初期表示: `件数: 1件`、一覧に `坊っちゃん / 400円`。
  2. 入力欄に「こころ」と入れて「追加」を押す → 入力欄が空になり、`追加しました（合計: 2件）`、一覧に `こころ / 500円` が増える。
  3. 「先頭を削除」を押す → `坊っちゃん` が消えて `先頭を削除しました（合計: 1件）` に変わる。

- **つまずきやすい点**: `books.push(...)` のあとに `setBooks(books)` を呼んでも、配列の参照が同じため React が変化に気づかず画面が更新されません。必ず新しい配列を作って渡します。

---

## 第4章 外部 API からデータを読み込んで表示する（`useEffect`）

| やりたいこと | 使う部品 |
|---|---|
| 画面が最初に表示されたタイミングで1回だけ API を呼ぶ | `useEffect(function () { ... }, [])`（第2引数に空配列 `[]`） |
| 読込中・エラー・取得完了の3状態を画面へ出す | `isLoading` と `errorMessage` の State を持ち、`if` で出し分ける |

```tsx
import { useEffect, useState } from "react";
import type { ReactElement } from "react";

interface BookItem {
  id: number;
  title: string;
}

export default function BookListPage(): ReactElement {
  const booksState = useState<BookItem[]>([]);
  const books: BookItem[] = booksState[0];
  const setBooks = booksState[1];

  const loadingState = useState<boolean>(true);
  const isLoading: boolean = loadingState[0];
  const setIsLoading = loadingState[1];

  const errorState = useState<string | null>(null);
  const errorMessage: string | null = errorState[0];
  const setErrorMessage = errorState[1];

  useEffect(function (): void {
    async function loadBooks(): Promise<void> {
      try {
        const res: Response = await fetch("/api/books");
        if (!res.ok) {
          setErrorMessage("一覧の取得に失敗しました（ステータス: " + res.status + "）");
          return;
        }
        const data: { items: BookItem[] } = (await res.json()) as { items: BookItem[] };
        setBooks(data.items);
      } catch (_err: unknown) {
        setErrorMessage("通信エラーが発生しました。");
      } finally {
        setIsLoading(false);
      }
    }

    loadBooks();
  }, []);

  if (isLoading) {
    return <p>読み込み中...</p>;
  }
  if (errorMessage !== null) {
    return <p>エラー: {errorMessage}</p>;
  }

  const rows: ReactElement[] = [];
  for (const book of books) {
    rows.push(<li key={book.id}>{book.title}</li>);
  }
  return <ul>{rows}</ul>;
}
```

- **操作前後の画面変化**:
  1. 画面を開いた直後: `読み込み中...` が表示される。
  2. API 成功時: `<ul>` に取得した書名一覧が表示される。
  3. API 失敗時: `エラー: 一覧の取得に失敗しました（ステータス: 500）` のように案内が出る。

---

## 第5章 白紙から画面を作るときの4ステップ・チェックリスト

| ステップ | 自分に問いかけること | 最初に書く部品 |
|---|---|---|
| **① データの形を決める** | 画面で扱う1件のデータに何の項目があるか？ | `interface`（第1章・第3章） |
| **② 画面が覚える値（State）を決める** | ユーザー操作や通信で変化する値はどれか？ | `useState`（第2章・第3章） |
| **③ イベント処理を書く** | 入力・クリック時に State をどう新しく作り直すか？ | `onChange`・`onClick`・`.slice()` コピー更新（第2〜3章） |
| **④ 外部 API とつなぐ** | 初期表示で通信が必要か？ 読込中とエラーをどう見せるか？ | `useEffect(..., [])`＋`isLoading` / `errorMessage`（第4章） |

---

## 次のステップ

カスタムフック・状態ユニオン型を扱う **[② 発展編（`02-advanced.md`）](./02-advanced.md)** へ、他人の React / JSX コードの記号や省略記法を読みたいときは **[④ 読み方編（`04-reading.md`）](./04-reading.md)** へ進んでください。
