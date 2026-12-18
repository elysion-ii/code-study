[← React 教科書の目次へ戻る](./README.md)

# React の教科書 ④ 読み方編（JSX 記号・宣言枠・暗黙ルール・省略記法の逆引き）

> **この教科書のゴール**: 他人が書いた React（TypeScript）のコードを見たときに、**JSX の記号・コンポーネントの枠組み・React 特有の暗黙ルール・省略記法を基礎編の形へ分解して自力で読めるようになること**。
>
> - **TypeScript 本体の文法**（`=>`・分割代入・`??`・`?.` 等）は [TypeScript ④ 読み方編（`../typescript/04-reading.md`）](../typescript/04-reading.md) を参照してください。本書は **React / JSX 特有の読み方** に絞って解説します。
> - **確認方法**: すべての例に「操作前後の画面表示（DOM / テキスト）の変化」を明記しています。

---

## 目次

- [第1章 JSX・React 固有記号からの逆引き表](#第1章-jsxreact-固有記号からの逆引き表)
- [第2章 宣言の「枠（スロット）」分解図](#第2章-宣言の枠スロット分解図)
- [第3章 書かないとどうなるか（暗黙ルール・デフォルト一覧）](#第3章-書かないとどうなるか暗黙ルールデフォルト一覧)
- [第4章 省略記法 → 省略しない形（基礎編の形）逆引き表](#第4章-省略記法--省略しない形基礎編の形逆引き表)
- [第5章 複合1行の段階的分解トレース例](#第5章-複合1行の段階的分解トレース例)
- [第6章 親子コンポーネント・フックをまたぐ追い方（データとイベントの流れ）](#第6章-親子コンポーネントフックをまたぐ追い方データとイベントの流れ)

---

## 第1章 JSX・React 固有記号からの逆引き表

JSX（HTML のような見た目の中に TypeScript を混ぜる記法）を読むための **見た目 → 名前 → 意味（項目別の逆引き表）** です。

| 見た目 | 名前 | 何を表すか | 短い例 |
|---|---|---|---|
| `{式}`（JSX 内） | JSX 式の埋め込み | 変数・計算結果・`.map(...)` などを画面へ埋め込む枠 | `<p>{book.title}</p>` |
| `<>...</>` | Fragment（フラグメント） | 余分な `<div>` を増やさず複数要素を1つにまとめる空タグ | `<><Header /><List /></>` |
| `{cond && <El />}` | 条件付き描画（AND） | `cond` が `true` のときだけ `<El />` を表示する | `{isError && <p>失敗</p>}` |
| `{cond ? <A /> : <B />}` | 条件付き描画（三項） | `cond` に応じて `<A />` か `<B />` を出し分ける | `{isLoading ? <p>読込中</p> : <List />}` |
| `<Comp {...props} />` | props スプレッド | オブジェクトの中身をまとめて属性として渡す | `<Input {...fieldProps} />` |
| `key={item.id}` | リスト要素の識別キー | 配列描画で「どの行が追加・削除されたか」を React が見分ける目印 | `<li key={b.id}>{b.title}</li>` |
| `onClick={fn}` vs `() => fn(id)` vs `fn()` | イベントハンドラの3形 | `fn`＝そのまま渡す／`() => fn(id)`＝引数を渡してクリック時に実行／`fn()`＝**即実行（バグのもと）** | `onClick={() => onDelete(b.id)}` |
| `children` | 子要素 props | 開始タグと終了タグの間に挟まれた中身を受け取る特別な props | `<Card><p>中身</p></Card>` |
| `use*` | フック（Hook）命名 | `useState` / `useEffect` やカスタムフック（コンポーネント最上位でのみ呼ぶ） | `useBooks()` |

---

## 第2章 宣言の「枠（スロット）」分解図

### 2-1. コンポーネントと JSX タグの枠

```text
// コンポーネント関数（先頭は大文字必須）
function コンポーネント名({ 分割代入した props }: Props型): ReactElement {
  // ① State・フック呼び出し（if の中に入れない）
  const [値, 更新関数] = useState<型>(初期値);
  // ② イベント処理関数や派生値の計算
  // ③ 画面の返却（1つのルート要素または <>...</>）
  return <Tag 属性名={値} bool属性>{子要素}</Tag>;
}
```

### 2-2. `useState` と `useEffect` の枠

| フック | 枠の構造 | 役割 |
|---|---|---|
| **`useState`** | `const [現在値, 更新関数] = useState<型>(初期値);` | 画面が覚える値と、その値を書き換えて再描画を起こす関数のペアを作る |
| **`useEffect`** | `useEffect(副作用関数, [依存配列]);` | 画面描画のあとに通信やタイマー等の外部処理を実行し、必要ならクリーンアップ関数を返す |

---

## 第3章 書かないとどうなるか（暗黙ルール・デフォルト一覧）

React / JSX で記述を省略したときの既定動作（項目別の独立一覧）です。

| 省略した場所 | 書かないとどうなるか | 注意点・理由 |
|---|---|---|
| `<Button disabled />` の値（`={true}` を省略） | **`disabled={true}`** と同じになる | boolean 属性は名前だけ書くと `true` 扱いになる |
| `<Card><p>本文</p></Card>` の中身 | **`props.children` に自動で入る** | `children="A"` のように属性として書かなくても受け取れる |
| `useEffect(fn)` の第2引数（依存配列）を省略 | **毎回の再描画のたびに実行される** | `[]` を書くと「初回表示時だけ」、`[id]` を書くと「`id` が変わったときだけ」実行される |
| コンポーネント名の先頭を小文字にする | **通常の HTML タグ扱いになり動かない** | React は先頭大文字（`<BookCard />`）を自作コンポーネントと見なす |
| リスト描画の `key={...}` を省略 | **警告が出て、並べ替えや削除で表示がずれる** | 配列の添字 `index` ではなく一意な `id` を渡す |
| `onClick={handleDelete(id)}` と `()` を付ける | **クリックを待たず、画面描画の瞬間に実行される** | クリック時に動かしたいなら `onClick={() => handleDelete(id)}` にする |

---

## 第4章 省略記法 → 省略しない形（基礎編の形）逆引き表

現場の React コードで出会う省略記法を、**基礎編の省略しない形** に戻して読むための逆引き表です。

| 省略した書き方 | 省略しない形（基礎編の形） | 動作上の注意点 |
|---|---|---|
| `const [count, setCount] = useState(0);` | `const s = useState<number>(0); const count = s[0]; const setCount = s[1];` | 配列分割代入。初期値 `0` から型 `<number>` も推論される |
| `function Card({ title, price }: Props)` | `function Card(props: Props) { const title = props.title; ... }` | props のオブジェクト分割代入 |
| `<Button disabled />` | `<Button disabled={true} />` | boolean props の `={true}` 省略 |
| `<><A /><B /></>` | `<React.Fragment><A /><B /></React.Fragment>` | 余分な DOM 要素を作らない短縮 Fragment |
| `<Input {...fieldProps} />` | `<Input value={fieldProps.value} onChange={fieldProps.onChange} />` | オブジェクトの各キーをそのまま props に展開する |
| `<Card><p>内容</p></Card>` | `<Card children={<p>内容</p>} />` | タグで囲んだ中身が `props.children` になる |
| `setBooks([...books, newBook])` | `const next = books.slice(); next.push(newBook); setBooks(next);` | スプレッドで新しい配列を作って渡す |
| `setBooks((prev) => [...prev, newBook])` | 直前の最新 State `prev` を受け取って次を返す関数型更新 | **違い**: 連続更新しても古い State を上書きしない |
| `useState(() => loadInitial())` | 初回描画時だけ関数を実行して初期値を作る遅延初期化 | `useState(loadInitial())` と違い、再描画のたびに計算し直さない |
| `{books.map((b) => <li key={b.id}>{b.title}</li>)}` | `for...of` で `ReactElement[]` に積んで `{listItems}` | 配列をそのまま JSX 要素の配列へ変換する |
| `{isError && <p>エラー</p>}` | `let el = null; if (isError) { el = <p>エラー</p>; }` | **注意**: 左辺が数値 `0` だと画面に `0` が表示される。必ず `count > 0 && ...` のように `boolean` にする |
| `{isLoading ? <p>読込中</p> : <List />}` | `if (isLoading) { ... } else { ... }` | 三項演算子による2択描画 |
| `onClick={() => onDelete(id)}` | `function handleClick() { onDelete(id); }` を渡す | 引数付きコールバックを呼ぶためのインラインアロー関数 |

### 4-1. よく迷う省略記法の確認（`&&` の罠・イベントの渡し方・`children`）

```tsx
import { useState, type ReactElement } from "react";

interface CardProps {
  readonly title: string;
  readonly children: React.ReactNode;
}

// タグの中身は props.children に自動で入る
function Card({ title, children }: CardProps): ReactElement {
  return (
    <section>
      <h2>{title}</h2>
      {children}
    </section>
  );
}

export function ReadingExample(): ReactElement {
  const [items, setItems] = useState<string[]>(["こころ"]);
  const [isSaving, setIsSaving] = useState<boolean>(false);

  function handleRemove(targetIndex: number): void {
    setItems((prev) => prev.filter((_, index) => index !== targetIndex));
  }

  return (
    <>
      <Card title="蔵書一覧">
        {/* items.length && ... だと 0 件時に画面へ "0" が出るため > 0 で boolean にする */}
        {items.length > 0 && (
          <ul>
            {items.map((title, index) => (
              <li key={title}>
                {title}
                <button disabled={isSaving} onClick={() => handleRemove(index)}>
                  削除
                </button>
              </li>
            ))}
          </ul>
        )}
      </Card>
    </>
  );
}
// 画面の動き:
// 初期表示: 見出し「蔵書一覧」の下に「こころ [削除]」が表示される
// 「削除」ボタン押下後: items が [] になり、items.length > 0 が false のためリストごと消える（"0" は出ない）
```

---

## 第5章 複合1行の段階的分解トレース例

### 例1：三項演算子 ＋ `.map(...)` ＋ `key` ＋ JSX 埋め込み

```tsx
// 元のコード
{items.length > 0 ? <ul>{items.map((item) => <li key={item.id}>{item.title}</li>)}</ul> : <p>0件</p>}
```

| ステップ | 何を戻すか | 展開後の考え方 |
|---|---|---|
| **Step 1** | `? :` を `if / else` に戻す | `items.length > 0` なら `<ul>...</ul>`、そうでなければ `<p>0件</p>` |
| **Step 2** | `.map(...)` を `for...of` に戻す | `items` を1件ずつ取り出し、`<li key={item.id}>{item.title}</li>` の配列を作る |
| **Step 3** | `{item.title}` を埋める | 各 `<li>` の中身として `item.title` の文字列を描画する |

### 例2：boolean 属性 ＋ インラインアローイベント

```tsx
// 元の1行
<button disabled={isSaving} onClick={() => onDelete(item.id)}>削除</button>
```

| ステップ | 何を戻すか | 意味 |
|---|---|---|
| **Step 1** | `disabled={isSaving}` | `isSaving` が `true` の間だけボタンを押せなくする |
| **Step 2** | `onClick={() => onDelete(item.id)}` | 描画時には呼ばず、クリックされた瞬間に `onDelete(item.id)` を実行する |

---

## 第6章 親子コンポーネント・フックをまたぐ追い方（データとイベントの流れ）

React アプリを読むときは、**「① 状態を持つ親（またはカスタムフック）→ ② 値とコールバックを受け取る子 → ③ イベント発火で親の状態が更新され再描画」** の循環を追います（順に実行する読み方手順）。

| 順番 | 見る場所 | 何を確かめるか |
|---|---|---|
| **1** | 親コンポーネント／カスタムフック | どこに `useState` があり、どんな状態を持っているか |
| **2** | 親から子への JSX（`<Child ... />`） | **データ**（`books` 等）と **操作関数**（`onDelete` 等）をどれに渡しているか |
| **3** | 子コンポーネント（`function Child({ ... })`） | 受け取ったデータを表示し、ボタン操作時に親から貰った関数をいつ呼ぶか |

```tsx
import { useState, type ReactElement } from "react";

interface Book {
  readonly id: number;
  readonly title: string;
}

interface BookRowProps {
  readonly book: Book;
  readonly onDelete: (id: number) => void;
}

// 2. 【子コンポーネント】表示と「親の関数を呼ぶ」ことだけを担当する
function BookRow({ book, onDelete }: BookRowProps): ReactElement {
  return (
    <li>
      <span>{book.title}</span>
      <button onClick={() => onDelete(book.id)}>削除</button>
    </li>
  );
}

// 1. 【親コンポーネント】State を持ち、子へデータと操作関数を渡す
export function BookListPage(): ReactElement {
  const [books, setBooks] = useState<Book[]>([
    { id: 1, title: "吾輩は猫である" },
    { id: 2, title: "こころ" },
  ]);

  function handleDelete(targetId: number): void {
    setBooks((prev) => prev.filter((b) => b.id !== targetId));
  }

  return (
    <ul>
      {books.map((book) => (
        <BookRow key={book.id} book={book} onDelete={handleDelete} />
      ))}
    </ul>
  );
}
// 画面の動き:
// 初期表示: 「吾輩は猫である [削除]」「こころ [削除]」の2行
// 1行目の [削除] 押下: BookRow が onDelete(1) を呼ぶ → 親の handleDelete(1) が setBooks を実行 → 「こころ [削除]」の1行に再描画される
```

---

## 次のステップ（4冊の使い分け）

- **明示的な最小構成で書いてみたいとき** → [① 基礎編（`01-basics.md`）](./01-basics.md)
- **画面を綺麗に整理したいとき** → [② 発展編（`02-advanced.md`）](./02-advanced.md)
- **`elysion-ii/dev-standards` 準拠の設計を見たいとき** → [③ `dev-standards` 編（`03-dev-standards.md`）](./03-dev-standards.md)
