# TypeScript の教科書 ② 発展編（綺麗な書き方と省略記法）

> **この教科書のゴール**: [① 基礎編（`01-basics.md`）](./01-basics.md) で動くものを書けるようになったあとに、**型安全で壊れにくいモダン TypeScript への書き換え判断基準**と、**他人のコードに出てくる省略記法を基礎編の形に戻して読む力**を身につけること。
>
> - **引き方**: 自分のコードを綺麗に直したいとき → **第1章**／読んでいるコードの省略記法が分からないとき → **第2章**
> - **コードの見方**: 基礎編と同じく **宣言 → 作成 → 操作 → `console.log`（`// 出力: ...` 付き）** を1セットにしています。

---

## 目次

- [第1章 基礎編の書き方 → 綺麗な書き方（ステップアップ逆引き）](#第1章-基礎編の書き方--綺麗な書き方ステップアップ逆引き)
  - [1-0. ステップアップ全体早見表](#1-0-ステップアップ全体早見表)
  - [1-1. 書き換わらないデータの入れ物（readonly・ReadonlyArray・as const）](#1-1-書き換わらないデータの入れ物readonlyreadonlyarrayas-const)
  - [1-2. 絞り込み・変換・集計を短く書く（filter・map・find・reduce）](#1-2-絞り込み変換集計を短く書くfiltermapfindreduce)
  - [1-3. 失敗の伝え方を使い分ける（判別可能なユニオン Result 型 vs 例外 ＋ 型分け）](#1-3-失敗の伝え方を使い分ける判別可能なユニオン-result-型-vs-例外--型分け)
  - [1-4. 外部入力を実行時にも型安全に検証する（Zod）](#1-4-外部入力を実行時にも型安全に検証するzod)
  - [1-5. テストで外部依存を差し替える（依存の注入 vs そのまま使う関数）](#1-5-テストで外部依存を差し替える依存の注入-vs-そのまま使う関数)
  - [1-6. 非同期処理を途中で止める（AbortController・AbortSignal）](#1-6-非同期処理を途中で止めるabortcontrollerabortsignal)
  - [1-7. 型の再利用と安全な変形（ジェネリクス・Pick・Omit・Partial・Record）](#1-7-型の再利用と安全な変形ジェネリクスpickomitpartialrecord)
- [第2章 省略した書き方 → 基礎編（省略しない形）の逆引き表](#第2章-省略した書き方--基礎編省略しない形の逆引き表)

---

## 第1章 基礎編の書き方 → 綺麗な書き方（ステップアップ逆引き）

### 1-0. ステップアップ全体早見表

| 基礎編の書き方 | 困り始めるサイン | 発展編で選ぶ部品 | 節 |
|---|---|---|---|
| 普通のオブジェクトと配列 | 関数に渡した先で中身を勝手に書き換えられる | `readonly` / `ReadonlyArray<T>` / `as const` | [1-1](#1-1-書き換わらないデータの入れ物readonlyreadonlyarrayas-const) |
| `for...of` + `if` + `push` | 絞り込み・変換・集計のたびに一時配列を書くのが長い | `filter` / `map` / `find` / `reduce` | [1-2](#1-2-絞り込み変換集計を短く書くfiltermapfindreduce) |
| `{ isValid, errors }` や `try / catch` 一括 | 成功時と失敗時で別プロパティに触れてバグが出る | 判別可能なユニオン型（Result 型）＋ 例外使い分け ＋ 型分け | [1-3](#1-3-失敗の伝え方を使い分ける判別可能なユニオン-result-型-vs-例外--型分け) |
| `JSON.parse(...) as Book` | 外部から不正 JSON が来ても実行時にすり抜ける | Zod（`z.object`・`safeParse`・`z.infer`） | [1-4](#1-4-外部入力を実行時にも型安全に検証するzod) |
| 関数の中で直接 `fetch` を呼ぶ | テストのたびに本物の外部 API へ通信してしまう | 引数で依存を受け取る（DI） | [1-5](#1-5-テストで外部依存を差し替える依存の注入-vs-そのまま使う関数) |
| `fetch(url)` だけ | 応答が返らないときに永遠に待ち続けてしまう | `AbortController` / `AbortSignal` | [1-6](#1-6-非同期処理を途中で止めるabortcontrollerabortsignal) |
| 似た `interface` を何個も手書き | 項目追加のたびに複数ファイルの型がズレる | ジェネリクス `<T>`・`Pick` / `Omit` / `Partial` / `Record` | [1-7](#1-7-型の再利用と安全な変形ジェネリクスpickomitpartialrecord) |

---

### 1-1. 書き換わらないデータの入れ物（`readonly`・`ReadonlyArray`・`as const`）

排他ではなく、対象ごとに選びます。

| 守りたい対象 | 選ぶ部品 |
|---|---|
| オブジェクトのプロパティを書き換え禁止にする | `readonly`（例：`readonly price: number`） |
| 配列への `push` / `splice` を禁止する | `readonly T[]`（または `ReadonlyArray<T>`） |
| 定数リストの値そのものをリテラル型として固定する | `as const` |

```ts
// 【宣言】不変なオブジェクト型・不変な配列・定数リスト
interface Book {
  readonly title: string;
  readonly price: number;
}

const GENRES = ["novel", "tech", "comic"] as const;
type Genre = (typeof GENRES)[number]; // "novel" | "tech" | "comic" が自動で作られる

function countExpensive(books: readonly Book[]): number {
  // books.push({ title: "x", price: 1 }); // ← コンパイルエラー！（readonly 配列は変更不可）
  return books.filter((b) => b.price >= 500).length;
}

// 【使い方】元のオブジェクトは書き換えず、新しいオブジェクトを作って返す
const original: Book = { title: "こころ", price: 500 };
// original.price = 400; // ← コンパイルエラー！（readonly プロパティは変更不可）
const discounted: Book = { ...original, price: 400 };

const genre: Genre = "novel";
console.log("元の本:", original, "/ 値引後:", discounted, "/ ジャンル:", genre);
console.log("500円以上の件数:", countExpensive([original, discounted]));
// 出力:
// 元の本: { title: 'こころ', price: 500 } / 値引後: { title: 'こころ', price: 400 } / ジャンル: novel
// 500円以上の件数: 1
```

---

### 1-2. 絞り込み・変換・集計を短く書く（`filter`・`map`・`find`・`reduce`）

| やりたいこと | 基礎編 | 発展編（配列メソッド） |
|---|---|---|
| 条件に合う要素だけ残す | `for...of` + `if` + `push` | `.filter((x) => 条件)` |
| 各要素を別の形へ変換する | `for...of` + `push` | `.map((x) => 変換式)` |
| 最初に一致した1件を取る（なければ `undefined`） | `for...of` + `if` + `break` | `.find((x) => 条件)` |
| 1件でも条件に合うか調べる | `for...of` + フラグ変数 | `.some((x) => 条件)` |
| 合計など1つの値へ集約する | 合計変数 + `for...of` | `.reduce((sum, x) => sum + x.price, 0)` |

```ts
interface Book {
  readonly title: string;
  readonly price: number;
}

const books: readonly Book[] = [
  { title: "坊っちゃん", price: 400 },
  { title: "こころ", price: 500 },
  { title: "吾輩は猫である", price: 800 },
];

// 【使い方】絞り込み → 変換、検索、存在チェック、合計
const expensiveTitles: string[] = books
  .filter((b) => b.price >= 500)
  .map((b) => b.title);

const found: Book | undefined = books.find((b) => b.title === "こころ");
const hasOver1000: boolean = books.some((b) => b.price >= 1000);
const total: number = books.reduce((sum, b) => sum + b.price, 0);

console.log("500円以上:", expensiveTitles.join(", "));
console.log(`検索=${found?.price}円 / 1000円以上あり=${hasOver1000} / 合計=${total}円`);
// 出力:
// 500円以上: こころ, 吾輩は猫である
// 検索=500円 / 1000円以上あり=false / 合計=1700円
```

- **つまずきやすい点**: `.sort()` は元の配列を直接書き換えます。元を壊さず並べ替えたいときは `.toSorted(...)`（または `[...books].sort(...)`）を使います。

---

### 1-3. 失敗の伝え方を使い分ける（判別可能なユニオン Result 型 vs 例外 ＋ 型分け）

**軸1（排他・2択）：失敗をどう伝えるか**

| 失敗の種類 | 選ぶ方法 | 理由 |
|---|---|---|
| 入力ミスなど「普通に起きる失敗」 | **① 判別可能なユニオン Result 型**（`ok: true` / `ok: false`） | `if (result.ok)` の分岐でコンパイラが成功値とエラーを自動で絞り込める |
| 処理の奥で起きた異常（通信障害・契約違反） | **② 例外（`throw new Error(...)`）** | 途中の処理を一気に中断して境界の `catch` まで戻せる |

**組み合わせて使う工夫**：検査前の生入力（`BookInput`）と検査済み（`BookDraft`）を別型にし、保存関数は `BookDraft` しか受け取らないようにする。

```ts
// 【宣言】型分け＋判別可能なユニオン Result 型＋独自例外
interface BookInput {
  readonly title: string;
  readonly priceText: string;
}

interface BookDraft {
  readonly title: string;
  readonly priceYen: number;
}

type ValidateResult =
  | { readonly ok: true; readonly draft: BookDraft }
  | { readonly ok: false; readonly errors: readonly string[] };

class DuplicateBookError extends Error {
  constructor(title: string) {
    super(`同じ書名がすでに登録されています: ${title}`);
    this.name = "DuplicateBookError";
  }
}

// ① 入力ミスは Result 型で返す
function validateBook(input: BookInput): ValidateResult {
  const errors: string[] = [];
  const title = input.title.trim();
  const price = Number(input.priceText.trim());

  if (title.length === 0) errors.push("書名が空です。");
  if (!Number.isInteger(price) || price < 0) errors.push("価格は0以上の整数にしてください。");

  if (errors.length > 0) {
    return { ok: false, errors };
  }
  return { ok: true, draft: { title, priceYen: price } };
}

// ② 保存は BookDraft しか受け取らない。処理の奥の異常は例外を投げる
function saveBook(draft: BookDraft, alreadyExists: boolean): void {
  if (alreadyExists) {
    throw new DuplicateBookError(draft.title);
  }
  console.log(`保存成功: ${draft.title} (${draft.priceYen}円)`);
}

// 【使い方①】Result 型（NG）
const badResult = validateBook({ title: "  ", priceText: "abc" });
if (!badResult.ok) {
  console.log("①Result(NG):", badResult.errors.join(" / "));
}
// 出力: ①Result(NG): 書名が空です。 / 価格は0以上の整数にしてください。

// 【使い方②】検査通過した BookDraft で保存 → 例外を捕まえる
const okResult = validateBook({ title: " こころ ", priceText: "500" });
if (okResult.ok) {
  try {
    saveBook(okResult.draft, true);
  } catch (err: unknown) {
    if (err instanceof DuplicateBookError) {
      console.log("②独自例外:", err.message);
    }
  }
}
// 出力: ②独自例外: 同じ書名がすでに登録されています: こころ
```

---

### 1-4. 外部入力を実行時にも型安全に検証する（Zod）

TypeScript の型は実行時に消えます。API リクエストや `JSON.parse` のように外から来るデータは **Zod** で実行時に検証し、検証済みの型を `z.infer` で自動生成します。

| やりたいこと | 使う部品 |
|---|---|
| 外部入力の形・文字数・範囲を定義する | `z.object({ ... })` |
| 例外を投げずに検査結果（`success: true / false`）を得る | `schema.safeParse(raw)` |
| スキーマから TypeScript の型を自動で作る（二重定義を防ぐ） | `type BookDraft = z.infer<typeof bookSchema>` |

```ts
import { z } from "zod";

// 【宣言】スキーマが「実行時検査」と「TypeScript の型」の唯一の定義元になる
const bookSchema = z.object({
  title: z.string().trim().min(1, "書名は必須です").max(200, "200文字以内にしてください"),
  priceYen: z.number().int("整数にしてください").min(0, "0円以上にしてください"),
});

type BookDraft = z.infer<typeof bookSchema>;

// 【使い方】不正データと正常データを safeParse に通す
const ng = bookSchema.safeParse({ title: "   ", priceYen: -10 });
if (!ng.success) {
  console.log("NG:", ng.error.issues.map((i) => i.message).join(" / "));
}
// 出力: NG: 書名は必須です / 0円以上にしてください

const ok = bookSchema.safeParse({ title: "  こころ  ", priceYen: 500 });
if (ok.success) {
  const draft: BookDraft = ok.data; // ここでは確実に検証済み BookDraft 型
  console.log(`OK: ${draft.title} (${draft.priceYen}円)`);
}
// 出力: OK: こころ (500円)
```

---

### 1-5. テストで外部依存を差し替える（依存の注入 vs そのまま使う関数）

排他的な2択です。

| 依存する相手 | 設計の選び方 |
|---|---|
| テストのときに本物（DB・外部 API）を偽物に差し替えたい | `interface`（または関数型）を引数で受け取る |
| テストでも本物をそのまま使う純粋計算 | インターフェースを作らず直接呼ぶ |

```ts
interface Book {
  readonly title: string;
  readonly priceYen: number;
}

// 【宣言①：差し替えたい保存先だけ interface を切る】
interface BookStore {
  add(book: Book): void;
  getAll(): readonly Book[];
}

function createInMemoryStore(initial: readonly Book[] = []): BookStore {
  const items: Book[] = [...initial];
  return {
    add: (book) => { items.push(book); },
    getAll: () => [...items],
  };
}

// 【宣言②：純粋計算は interface 不要でそのまま呼ぶ】
function calcTaxIncluded(priceYen: number): number {
  return Math.floor((priceYen * 110) / 100);
}

// 【宣言③：保存先だけ引数で受け取る】
function registerAndTotal(store: BookStore, book: Book): number {
  store.add(book);
  return store.getAll().reduce((sum, b) => sum + calcTaxIncluded(b.priceYen), 0);
}

// 【使い方】同じ関数へ空の保存先・初期データ入り保存先を差し替えて確認
const storeA = createInMemoryStore();
console.log("保存先A(空から):", registerAndTotal(storeA, { title: "こころ", priceYen: 500 }) + "円");
// 出力: 保存先A(空から): 550円

const storeB = createInMemoryStore([{ title: "坊っちゃん", priceYen: 400 }]);
console.log("保存先B(初期1冊あり):", registerAndTotal(storeB, { title: "こころ", priceYen: 500 }) + "円");
// 出力: 保存先B(初期1冊あり): 990円
```

---

### 1-6. 非同期処理を途中で止める（`AbortController`・`AbortSignal`）

| 役割 | 使う部品 |
|---|---|
| キャンセルを受け取る側（非同期関数・`fetch`） | 引数で `signal?: AbortSignal` を受け取り、`fetch(url, { signal })` 等へ渡す |
| キャンセルを発動する側（呼び出し元） | `new AbortController()` の `controller.abort()` または `AbortSignal.timeout(ms)` |

```ts
// 【宣言】キャンセル信号を受け取れる非同期処理
async function waitStep(ms: number, signal?: AbortSignal): Promise<void> {
  await new Promise<void>((resolve, reject) => {
    if (signal?.aborted) {
      reject(signal.reason);
      return;
    }
    const timer = setTimeout(resolve, ms);
    signal?.addEventListener("abort", () => {
      clearTimeout(timer);
      reject(signal.reason);
    }, { once: true });
  });
}

// 【使い方】150ms で自動タイムアウトする信号を渡して止まることを確認
async function run(): Promise<void> {
  const signal = AbortSignal.timeout(150);
  try {
    console.log("待機開始...");
    await waitStep(1000, signal);
    console.log("完了");
  } catch (err: unknown) {
    if (err instanceof Error) {
      console.log("キャンセルされました:", err.name);
    }
  }
}

run();
// 出力:
// 待機開始...
// キャンセルされました: TimeoutError
```

---

### 1-7. 型の再利用と安全な変形（ジェネリクス・`Pick`・`Omit`・`Partial`・`Record`）

| やりたいこと | 使う部品 |
|---|---|
| 使うときに中身の型を決める共通の型・関数を作る | ジェネリクス `<T>` |
| 既存の型から一部プロパティだけ抜き出す | `Pick<Book, "title" \| "priceYen">` |
| 既存の型から特定プロパティ（`id` 等）を除く | `Omit<Book, "id">` |
| すべてのプロパティを省略可能（更新用など）にする | `Partial<Book>` |
| 決まったキー集合に対応する辞書型を作る | `Record<Genre, string>` |

```ts
type Genre = "novel" | "tech";

interface Book {
  readonly id: number;
  readonly title: string;
  readonly priceYen: number;
  readonly genre: Genre;
}

// 【宣言】ユーティリティ型とジェネリクス
type NewBook = Omit<Book, "id">;
type BookLabel = Pick<Book, "title" | "priceYen">;
type BookPatch = Partial<NewBook>;

const GENRE_LABELS: Record<Genre, string> = {
  novel: "小説",
  tech: "技術書",
};

function firstItem<T>(items: readonly T[]): T | undefined {
  return items[0];
}

// 【使い方】
const draft: NewBook = { title: "こころ", priceYen: 500, genre: "novel" };
const label: BookLabel = { title: draft.title, priceYen: draft.priceYen };
const patch: BookPatch = { priceYen: 450 };
const updated: NewBook = { ...draft, ...patch };

console.log("ラベル:", label, "/ ジャンル名:", GENRE_LABELS[updated.genre]);
console.log("更新後:", updated, "/ 先頭:", firstItem([draft, updated])?.priceYen);
// 出力:
// ラベル: { title: 'こころ', priceYen: 500 } / ジャンル名: 小説
// 更新後: { title: 'こころ', priceYen: 450, genre: 'novel' } / 先頭: 500
```

---

## 第2章 省略した書き方 → 基礎編（省略しない形）の逆引き表

### 2-1. 省略記法・一覧早見表

| 省略した書き方 | 省略しない形（基礎編の形） | 動作上の注意点（完全に同じでない点） |
|---|---|---|
| `const n = 500;` | `const n: number = 500;` | 同じ。右辺から型を推論する |
| `(x: number) => x * 2` | `function (x: number) { return x * 2; }` | **違い**: アロー関数は自分専用の `this` を持たず外側の `this` を引き継ぐ |
| `const { title, price } = book;` | `const title = book.title; const price = book.price;` | オブジェクト分割代入 |
| `const [first, second] = list;` | `const first = list[0]; const second = list[1];` | 配列分割代入 |
| `{ ...book, price: 400 }` | `Object.assign({}, book, { price: 400 })` | 浅いコピー（ネストされた中身のオブジェクトは共有される） |
| `{ title, price }` | `{ title: title, price: price }` | 同じ（変数名とキー名が一致するときの短縮プロパティ） |
| `` `${title}: ${price}円` `` | `title + ": " + price + "円"` | 同じ（テンプレートリテラル） |
| `user?.name` | `user === null \|\| user === undefined ? undefined : user.name` | **違い**: `user` を1回しか評価しない |
| `name ?? "名無し"` | `name !== null && name !== undefined ? name : "名無し"` | **違い**: `0` や `""` では右辺にならず、`null`/`undefined` のときだけ右辺になる（`\|\|` と違う） |
| `name ??= "ゲスト";` | `if (name === null \|\| name === undefined) { name = "ゲスト"; }` | 同じ |
| `price >= 1000 ? "高" : "安"` | `if (price >= 1000) { ... } else { ... }` | 三項演算子（値だけを2択で選ぶ） |
| `const cfg = { port: 3000 } satisfies Config;` | 型チェックしつつリテラル型 `3000` を保つ | `const cfg: Config = ...` と違い、より具体的な推論型を失わない |
| `type K = keyof Book;` | `"id" \| "title" \| "priceYen"` | 型のキー名をユニオン型で取り出す |

### 2-2. よく迷う省略記法の「使い方＋出力」確認（`??` と `||` の違い・分割代入）

```ts
// ① ?? と || の決定的な違い（0 や "" の扱い）
const stockZero: number = 0;
console.log("0 || 99 =", stockZero || 99); // 0 は偽扱いなので 99 になる（バグのもと！）
console.log("0 ?? 99 =", stockZero ?? 99); // null/undefined ではないので 0 のまま
// 出力:
// 0 || 99 = 99
// 0 ?? 99 = 0

// ② 分割代入＋デフォルト値＋オプショナルチェーン
interface User {
  readonly name: string;
  readonly nickname?: string;
}

const user: User = { name: "太郎" };
const { name, nickname = "未設定" } = user;
console.log(`名前=${name} / ニックネーム=${nickname} / 長さ=${user.nickname?.length ?? 0}`);
// 出力: 名前=太郎 / ニックネーム=未設定 / 長さ=0
```

---

## 次のステップ

`elysion-ii/dev-standards`（v5.0.1 時点）の共有ルールを TypeScript に適用した比較を見るには、**[③ `dev-standards` 編（`03-dev-standards.md`）](./03-dev-standards.md)** に進んでください。
