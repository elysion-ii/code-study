[← React 教科書の目次へ戻る](./README.md)

# React の教科書 ③ 読み方編（翻訳カード辞書）

> **このページの役割**: 他人の React / JSX コードに出てくる **特有の記号・暗黙ルール・短い書き方を 3〜5 行のカードで日本語に訳す辞書** です。
> - TypeScript 本体の文法は [TypeScript ③ 読み方編（`../typescript/reading.md`）](../typescript/reading.md) を参照してください。
> - 用語がわからないときは [ことばの辞書（`00-glossary.md`）](./00-glossary.md) を参照してください。

---

## 目次

- [第1章 JSX・React 固有の記号から引く](#第1章-jsxreact-固有の記号から引く)
- [第2章 コンポーネントとフックの枠を読む](#第2章-コンポーネントとフックの枠を読む)
- [第3章 書いてないのに勝手に決まるルール](#第3章-書いてないのに勝手に決まるルール)
- [第4章 省略記法の翻訳カード](#第4章-省略記法の翻訳カード)
- [第5章 省略が重なった1行のほどき方](#第5章-省略が重なった1行のほどき方)

---

## 第1章 JSX・React 固有の記号から引く

| 見た目 | 名前 | ひとことで言うと | 翻訳カード |
|---|---|---|---|
| `{式}`（タグ内） | JSX 式の埋め込み | 変数や計算結果を画面へ差し込む枠 | [基礎 01](./basics/01-setup.md) |
| `<>...</>` | Fragment | 余分な `<div>` を増やさず複数タグをまとめる空タグ | [4-4 Fragment](#4-4-fragment) |
| `{cond && <El />}` | 条件表示（AND） | `cond` が `true` のときだけ `<El />` を出す | [4-9 `&&` と `? :`](#4-9--と--条件付き表示と-0-の罠) |
| `{cond ? <A /> : <B />}` | 条件表示（三項） | `cond` が真なら `<A />`、偽なら `<B />` を出す | [4-9 `&&` と `? :`](#4-9--と--条件付き表示と-0-の罠) |
| `<Comp {...props} />` | props スプレッド | オブジェクトの項目をまとめて属性へ渡す | [4-5 props スプレッド](#4-5-input-fieldprops-props-スプレッド) |
| `key={b.id}` | リスト識別キー | 配列の各行を React が見分けるための背番号 | [4-8 `.map` と `key`](#4-8-booksmap一覧描画と-key) |
| `onClick={fn}` / `() => fn(id)` / `fn()` | イベント渡し3形 | そのまま渡す／クリック時に引数を渡して実行／**即実行（バグ）** | [4-10 イベントの3形](#4-10-onclickfn-vs---fnid-vs-fn) |
| `children` | 子要素 props | 開始タグと終了タグの間に挟まれた中身 | [4-6 `children`](#4-6-card中身cardchildren) |
| `use*` | フック命名 | `useState` / `useEffect` や自作フックの印 | [発展 02](./advanced/02-custom-hooks.md) |

---

## 第2章 コンポーネントとフックの枠を読む

```tsx
function コンポーネント名({ 分割代入した props }: Props型): ReactElement {
  const [現在値, 更新関数] = useState<型>(初期値); // ① State（if の中に入れない）
  useEffect(副作用関数, [依存配列]);               // ② 描画後の外部処理
  return <Tag 属性名={現在値}>{子要素}</Tag>;      // ③ 1つのルート要素で画面を返す
}
```

---

## 第3章 書いてないのに勝手に決まるルール

| 書いていないこと | どう扱われるか | ひとこと理由 |
|---|---|---|
| `<Button disabled />` の `={true}` | **`disabled={true}`** と同じになる | boolean 属性は名前だけで `true` 扱い |
| `<Card><p>本文</p></Card>` の中身 | **`props.children`** に自動で入る | 属性として `children=...` と書かなくてよい |
| `useEffect(fn)` の第2引数（依存配列） | **毎回の再描画のたびに実行される** | `[]` で初回だけ、`[id]` で `id` 変化時だけ実行 |
| コンポーネント名の先頭を小文字にする | **通常の HTML タグ扱いになり動かない** | 先頭大文字（`<BookCard />`）だけ自作部品と認識 |
| リスト描画の `key={...}` 省略 | **警告が出て、並べ替えや削除で表示がずれる** | 一意な `id` を必ず渡す |
| `onClick={handleDelete(id)}` と `()` を付ける | **クリックを待たず描画の瞬間に実行される** | クリック時に呼ぶなら `onClick={() => handleDelete(id)}` |

---

## 第4章 省略記法の翻訳カード

| 見かけた短い書き方 | ひとこと訳 | カード |
|---|---|---|
| `const [count, setCount] = useState(0);` | 値と更新関数を同時に取り出す | [4-1 `useState` 分割代入](#4-1-usestate-の分割代入と関数型初期化) |
| `function Card({ title, price }: Props)` | `props.` を書かずに中身を取り出す | [4-2 `props` 分割代入](#4-2-props-の分割代入) |
| `<Button disabled />` | `disabled={true}` の省略 | [4-3 boolean 属性省略](#4-3-button-disabled-true-省略) |
| `<><A /><B /></>` | 空の囲い（Fragment） | [4-4 `<>...</>`](#4-4-fragment) |
| `<Input {...fieldProps} />` | オブジェクトをまとめて属性に渡す | [4-5 props スプレッド](#4-5-input-fieldprops-props-スプレッド) |
| `<Card><p>内容</p></Card>` | 挟んだ中身が `children` に入る | [4-6 `children`](#4-6-card中身cardchildren) |
| `setBooks((prev) => [...prev, newBook])` | 最新の配列をコピーして1件足す | [4-7 配列更新と関数型更新](#4-7-prev--prev-newbook配列更新) |
| `{books.map((b) => <li key={b.id}>{b.title}</li>)}` | 配列をそのまま `<li>` の並びへ変換 | [4-8 `.map` と `key`](#4-8-booksmap一覧描画と-key) |
| `{isError && <p>エラー</p>}` / `{cond ? <A /> : <B />}` | 条件に応じた表示の出し分け | [4-9 `&&` と `? :`](#4-9--と--条件付き表示と-0-の罠) |
| `onClick={() => onDelete(id)}` | クリック時に引数付きで呼ぶ | [4-10 イベントの3形](#4-10-onclickfn-vs---fnid-vs-fn) |

---

### 4-1. `useState` の分割代入と関数型初期化
- **前提**: `useState(0)` は `[現在値, 更新関数]` の2個組を返す。
- **日本語で読むと**: `const [count, setCount] = useState(0);`＝「初期値 `0`（型も `number` と自動判定）で `State` を作り、現在値を `count`、更新関数を `setCount` と名付けよ」。`useState(() => loadInitial())`＝「最初の1回だけ `loadInitial()` を実行して初期値を作れ」。
- **省略しないと**: `const s = useState<number>(0); const count = s[0]; const setCount = s[1];`

### 4-2. `props` の分割代入
- **前提**: `Props` 型に `title` と `price` がある。
- **日本語で読むと**: `function Card({ title, price }: Props)`＝「受け取った `props` から `title` と `price` をすぐ変数に取り出せ」。
- **省略しないと**: `function Card(props: Props) { const title = props.title; const price = props.price; ... }`

### 4-3. `<Button disabled />`（`true` 省略）
- **前提**: `disabled` は `boolean` 型の属性。
- **日本語で読むと**: 「`disabled` を有効（`true`）にしてボタンを押せなくせよ」。
- **省略しないと**: `<Button disabled={true} />`

### 4-4. `<>...</>`（Fragment）
- **前提**: JSX は必ず1つの親タグで包んで返す決まりがある。
- **日本語で読むと**: 「画面に余計な `<div>` を出さずに、中の要素を1つの塊としてまとめよ」。
- **省略しないと**: `<React.Fragment>...</React.Fragment>`

### 4-5. `<Input {...fieldProps} />`（props スプレッド）
- **前提**: `fieldProps` は `{ value: "A", onChange: handleChange }` のようなオブジェクト。
- **日本語で読むと**: 「`fieldProps` の全項目を、そのまま `<Input>` の属性として展開して渡せ」。
- **省略しないと**: `<Input value={fieldProps.value} onChange={fieldProps.onChange} />`

### 4-6. `<Card>中身</Card>`（`children`）
- **前提**: `Card` が `children: ReactNode` を受け取る設計。
- **日本語で読むと**: 「`<Card>` と `</Card>` の間に挟んだ中身を `props.children` として渡せ」。
- **省略しないと**: `<Card children={<p>中身</p>} />`

### 4-7. `(prev) => [...prev, newBook]`（配列更新）
- **前提**: `books` は一覧の `State`。
- **日本語で読むと**: 「直前の最新の一覧 `prev` を受け取り、中身を広げた新しい配列の末尾に `newBook` を足して更新せよ」。
- **省略しないと**: `const next = books.slice(); next.push(newBook); setBooks(next);`
- **注意**: 連続して更新を呼ぶときも `(prev) => ...` なら古い状態で上書きされない。

### 4-8. `{books.map(...)}`（一覧描画と `key`）
- **前提**: `books` は `{ id, title }` の配列。
- **日本語で読むと**: 「`books` の各要素 `b` を `<li key={b.id}>{b.title}</li>` へ変換して並べよ」。
- **省略しないと**: `for...of` で `ReactElement[]` の配列に積んで `{listItems}` を表示する（→ [基礎 04](./basics/04-lists.md)）。

### 4-9. `&&` と `? :`（条件付き表示と `0` の罠）
- **前提**: エラー表示やローディング表示の切り替え。
- **日本語で読むと**: `{isError && <p>エラー</p>}`＝「`isError` が `true` なら `<p>エラー</p>` を出せ」。`{isLoading ? <p>読込中</p> : <List />}`＝「`isLoading` が `true` なら左、そうでなければ右を出せ」。
- **注意（`0` の罠）**: `{items.length && <List />}` と書くと、`items` が 0 件のときに画面へ **`0`** が表示されてしまう。必ず `{items.length > 0 && <List />}` のように `true`/`false` にしてから使う。

### 4-10. `onClick={fn}` vs `() => fn(id)` vs `fn()`
- **前提**: `onClick` には「クリックされたときに動かす関数そのもの」を渡す。
- **日本語で読むと**:
  - `onClick={handleSave}` → 「クリック時に `handleSave` を呼べ」（正解）
  - `onClick={() => onDelete(id)}` → 「クリック時に `onDelete(id)` を呼べ」（引数を渡したいときの正解）
  - `onClick={onDelete(id)}` → **画面を描いた瞬間に `onDelete(id)` を実行してしまう（バグ）**

---

## 第5章 省略が重なった1行のほどき方

```tsx
{items.length > 0 ? <ul>{items.map((item) => <li key={item.id}>{item.title}</li>)}</ul> : <p>0件</p>}
```

1. **`? :` を戻す**: `items.length > 0` なら `<ul>...</ul>`、そうでなければ `<p>0件</p>` を表示する。
2. **`.map` を戻す**: `items` を1件ずつ取り出し、`<li key={item.id}>{item.title}</li>` の並びを作る。
3. **`{item.title}`**: 各行の中身として `item.title` を埋め込む。

---

## 次のステップ

- **動かしながら自分で書きたいとき** → [基礎編（`basics/`）](./basics/01-setup.md) ／ [発展編（`advanced/`）](./advanced/01-state-union.md)
- **`elysion-ii/dev-standards`（v6.0.0）の規約を見たいとき** → [④ `dev-standards` 編（`dev-standards.md`）](./dev-standards.md)
