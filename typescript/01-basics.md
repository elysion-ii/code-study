# TypeScript の教科書 ① 基礎編（省略なしの最小構成）

> **この教科書のゴール**: 最初から綺麗に書けなくても、**1人で動く TypeScript プログラム（データ処理・ファイルや通信・エラー対処）を白紙から作れるようになる**こと。
>
> - **書き方をそろえています**: 省略記法（アロー関数 `=>`・`map`/`filter` 連鎖・分割代入・スプレッド `...`・`?.`・`??`・三項演算子 `? :`・`satisfies`）は使いません。まずは「省略なしの素直な形」だけで書けるようにします。
> - **コードの見方**: すべての例は **宣言 → 作成 → 操作 → `console.log` で操作前後の値を確認（`// 出力: ...` 付き）** までを1セットにしています。

---

## 目次（やりたいことから引く）

- [第0章 最初の1歩（TypeScript・Node.js・tsconfig の仕組みと実行手順）](#第0章-最初の1歩typescriptnodejstsconfig-の仕組みと実行手順)
- [第1章 値を入れる・分ける・くり返す](#第1章-値を入れる分けるくり返す)
- [第2章 データをまとめる・溜める・探す（入れ物逆引き）](#第2章-データをまとめる溜める探す入れ物逆引き)
- [第3章 処理を部品に分ける（関数・ファイル分割・export）](#第3章-処理を部品に分ける関数ファイル分割export)
- [第4章 外とやり取りする（JSON・非同期 fetch・最低限の try / catch）](#第4章-外とやり取りするjson非同期-fetch最低限の-try--catch)
- [第5章 白紙から作るときの4ステップ・チェックリスト](#第5章-白紙から作るときの4ステップチェックリスト)

---

## 第0章 最初の1歩（TypeScript・Node.js・`tsconfig` の仕組みと実行手順）

### 0-1. TypeScript と周辺の登場人物

| 名前 | 正体（ひとことで） | 役割 |
|---|---|---|
| **TypeScript（`.ts`）** | 型チェック付きの言語 | 実行前に型の間違い（数値に文字列を足す等）をエラーで止める |
| **JavaScript（`.js`）** | 実際に動く言語 | TypeScript は実行前に JavaScript へ変換（または `tsx` 等で直接実行）されて動く |
| **Node.js** | サーバー・手元 PC で JS/TS を動かす土台 | コンソール実行・ファイル操作・`fetch` 通信などを提供 |
| **`package.json`** | プロジェクトの設計書 | 使う外部ライブラリ（`dependencies`）と実行コマンド（`scripts`）を管理 |
| **`tsconfig.json`** | TypeScript の検査設定書 | 型チェックの厳しさ（`strict: true` 等）や変換先を決める |

### 0-2. プロジェクトを作って1ファイル動かす最小手順

| やりたいこと | 実行するコマンド |
|---|---|
| プロジェクト初期化と最小ツール導入 | `npm init -y` → `npm install -D typescript tsx @types/node` |
| `tsconfig.json` を作る | `npx tsc --init` |
| `.ts` ファイルをそのまま実行する | `npx tsx src/index.ts` |
| 型の間違いがないか全体検査する | `npx tsc --noEmit` |

```ts
// src/index.ts（一番小さい動くプログラム）
const message: string = "アプリを起動しました。";
console.log(message);
// 出力: アプリを起動しました。
```

- **ファイルの増やし方**: `src/` フォルダの下に新しい `.ts` ファイルを置くだけで同じプロジェクトの一部になります。別ファイルの関数や型を使うときは `export`（出す側）と `import`（使う側）でつなぎます（第3章 3-3）。

---

## 第1章 値を入れる・分ける・くり返す

### 1-1. 変数の宣言（`const` と `let`）と型の選び方

**軸1（排他・2択）：後から再代入するか**

| 状況 | 使う宣言 |
|---|---|
| 一度入れたら別の値を入れ直さない（基本はこちら） | `const` |
| カウンタや合計のように後から値を入れ直す | `let` |

**軸2（排他）：どんな種類の値を入れるか**

| 入れたい値 | 使う型 | 例 |
|---|---|---|
| 数値（整数も小数も） | `number` | `500`、`0.1` |
| 文字・文章 | `string` | `"こころ"`、`""` |
| はい / いいえ（真偽） | `boolean` | `true`、`false` |
| 日付・時刻 | `Date` | `new Date("2026-04-01T00:00:00Z")` |

```ts
// 【宣言と使い方】表の4型＋const/let すべてを作って操作し、前後を見る
const title: string = "こころ";
let count: number = 1;
const price: number = 500;
let isSoldOut: boolean = false;
const purchasedAt: Date = new Date("2026-04-01T00:00:00Z");

console.log("最初:", title, count + "冊", price + "円", "売切=" + isSoldOut, "購入日=" + purchasedAt.toISOString());
// 出力: 最初: こころ 1冊 500円 売切=false 購入日=2026-04-01T00:00:00.000Z

count = count + 2;
const total: number = price * count;
isSoldOut = true;

console.log("操作後:", count + "冊", "合計=" + total + "円", "売切=" + isSoldOut);
// 出力: 操作後: 3冊 合計=1500円 売切=true
```

- **つまずきやすい点**: JavaScript / TypeScript の `number` は2進数の浮動小数点です。金額を小数で扱うと `0.1 + 0.2 === 0.30000000000000004` のように誤差が出るため、日本円のように整数単位（円・セント）で持つのが安全です。

---

### 1-2. 「値がないかもしれない」を扱う（`null` / `undefined` チェック）

次の2つを**セットで使います**（①型に `| null` または `| undefined` を付ける → ②使う前に `!== null` / `!== undefined` で確認する）。

| 手順 | 書き方 |
|---|---|
| ① 値がない可能性がある型を宣言する | `string \| null`（意図的に空）または `number \| undefined`（未設定） |
| ② 使う前に中身があるか確認する | `if (x !== null)` / `if (x !== undefined)` を通してから使う |

```ts
// 【使い方1】string | null
let memo: string | null = null;

if (memo !== null) {
  console.log("メモあり:", memo);
} else {
  console.log("メモなし");
}
// 出力: メモなし

memo = "あとで読む";
if (memo !== null) {
  console.log("メモあり:", memo, "文字数=" + memo.length);
}
// 出力: メモあり: あとで読む 文字数=5

// 【使い方2】number | undefined
let pages: number | undefined = undefined;
if (pages !== undefined) {
  console.log("ページ数:", pages);
} else {
  console.log("ページ数は未入力");
}
// 出力: ページ数は未入力

pages = 320;
if (pages !== undefined) {
  console.log("ページ数:", pages, "(+10すると " + (pages + 10) + ")");
}
// 出力: ページ数: 320 (+10すると 330)
```

- **つまずきやすい点**: 比較は必ず `===` / `!==`（イコール3つ）を使います。`==` は `"0" == 0` が `true` になるなど意図しない型変換を起こします。

---

### 1-3. 条件で処理を分ける（`if` / `switch`）

排他的な2択です。

| やりたいこと | 使う部品 |
|---|---|
| 大小比較・複数条件（`&&` かつ、`\|\|` または）で分ける | `if` / `else if` / `else` |
| 1つの変数が「どの決まった値か」で3通り以上に分ける | `switch` 文 |

```ts
// 【if の例1】大小比較
const price: number = 1200;
let rank: string = "";

if (price >= 2000) {
  rank = "高価格";
} else if (price >= 1000) {
  rank = "標準";
} else {
  rank = "手頃";
}
console.log("価格=" + price + " → ランク=" + rank);
// 出力: 価格=1200 → ランク=標準

// 【if の例2】複数条件（&& かつ、|| または）
const isMember: boolean = true;
const hasCoupon: boolean = false;

if (price >= 1000 && (isMember || hasCoupon)) {
  console.log("割引対象です");
} else {
  console.log("割引対象外です");
}
// 出力: 割引対象です

// 【switch の例】固定値で分岐
const command: string = "2";
let action: string = "";

switch (command) {
  case "1":
    action = "一覧を表示";
    break;
  case "2":
    action = "新規登録";
    break;
  default:
    action = "不明な番号";
    break;
}
console.log("入力=" + command + " → 動作=" + action);
// 出力: 入力=2 → 動作=新規登録
```

---

### 1-4. 処理をくり返す（`for...of` / `for` / `while`）

排他的な3択です。

| くり返したい場面 | 使う部品 |
|---|---|
| 配列の中身を先頭から最後まで全部処理したい（何番目かは不要） | `for (const item of list)` |
| 何番目か（`0, 1, 2...`）を使いたい・決まった回数だけ回したい | `for (let i = 0; i < list.length; i++)` |
| 終わる回数が前もって分からず、条件を満たす間ずっと回したい | `while (条件)` |

```ts
const titles: string[] = ["坊っちゃん", "こころ", "三四郎"];

// 【for...of】全部を順番に表示する
console.log("--- for...of ---");
for (const title of titles) {
  console.log(title);
}
// 出力:
// --- for...of ---
// 坊っちゃん
// こころ
// 三四郎

// 【for】番号付きで表示する
console.log("--- for ---");
for (let i: number = 0; i < titles.length; i = i + 1) {
  console.log((i + 1) + "冊目: " + titles[i]);
}
// 出力:
// --- for ---
// 1冊目: 坊っちゃん
// 2冊目: こころ
// 3冊目: 三四郎

// 【while】合計が 1000 を超えるまで足し続ける
console.log("--- while ---");
let sum: number = 0;
let step: number = 0;
while (sum < 1000) {
  sum = sum + 350;
  step = step + 1;
  console.log(step + "回目: 合計=" + sum);
}
// 出力:
// --- while ---
// 1回目: 合計=350
// 2回目: 合計=700
// 3回目: 合計=1050
```

---

## 第2章 データをまとめる・溜める・探す（入れ物逆引き）

### 2-0. 入れ物選択フロー表（上から順に答えると1つに決まる）

| 問い | 答え | 選ぶ部品 |
|---|---|---|
| **1件のデータ**に複数の項目（書名と価格など）があるか？ | はい | `interface` ＋オブジェクト（2-1） |
| 決まった数個の**選択肢**（状態やジャンルなど）を表したいか？ | はい | リテラルユニオン型 `type`（2-2） |
| **複数件**を順番に並べて、追加・絞り込み・集計をするか？ | はい | 配列 `T[]`（2-3） |
| **複数件**を「キー（ID やコード）→ 値」ですぐ引きたいか？ | はい | `Map<K, V>`（2-4） |
| **複数件**の中に「すでに入っているか」だけを調べたいか？ | はい | `Set<T>`（2-5） |

---

### 2-1. 1件のデータをまとめる（`interface` ＋オブジェクト）

| やりたいこと | 使う部品 |
|---|---|
| 関連する項目（書名・価格など）を1件のまとまりとして形を決める | `interface` と `{ ... }` オブジェクト |

```ts
// 【宣言】1件のデータの形を決める
interface Book {
  title: string;
  price: number;
}

// 【使い方】作る → 確認 → 書き換える → 確認
const book: Book = {
  title: "こころ",
  price: 500,
};

console.log("最初:", book.title, book.price + "円");
// 出力: 最初: こころ 500円

book.price = book.price - 100;
book.title = "こころ（改訂版）";

console.log("変更後:", book.title, book.price + "円");
// 出力: 変更後: こころ（改訂版） 400円
```

- **つまずきやすい点**: `const book` は「`book` 変数に別のオブジェクトを代入し直すこと」を防ぎますが、`book.price = 400` のような中身のプロパティ書き換えは通ります（中身も不変にしたい場合は発展編の `readonly` を使います）。

---

### 2-2. 決まった選択肢を表す（リテラルユニオン型 `type`）

| やりたいこと | 使う部品 |
|---|---|
| 状態やジャンルなど、決まった文字列以外が入らないようにしたい | `type Status = "unread" \| "reading" \| "finished";` |

```ts
// 【宣言】許される文字列の選択肢を固定する
type BookStatus = "unread" | "reading" | "finished";

// 【使い方】値を入れる → 変更する → switch で日本語名に変える
let status: BookStatus = "unread";
console.log("最初:", status);
// 出力: 最初: unread

status = "finished";
// status = "done"; // ← コンパイルエラー！（許されていない文字列は入らない）

let label: string = "";
switch (status) {
  case "unread":
    label = "未読";
    break;
  case "reading":
    label = "読書中";
    break;
  case "finished":
    label = "読了";
    break;
}
console.log("変更後:", status, "表示名=" + label);
// 出力: 変更後: finished 表示名=読了
```

---

### 2-3. 複数件を並べて増減・絞り込み・合計する（配列 `T[]`）

| やりたいこと | 使う部品 |
|---|---|
| 複数件を順番に並べ、追加・絞り込み・合計・削除を行う | 配列 `T[]`（`push`・`for...of`・`splice`） |

```ts
interface Book {
  title: string;
  price: number;
}

// 【宣言と作成】Book の配列を作って追加する
const books: Book[] = [];
books.push({ title: "坊っちゃん", price: 400 });
books.push({ title: "こころ", price: 500 });
books.push({ title: "吾輩は猫である", price: 800 });

console.log("登録件数:", books.length);
// 出力: 登録件数: 3

// 【操作1】先頭（0番目）の価格を変更する
books[0].price = 450;
console.log("変更後 0番目:", books[0].title, books[0].price + "円");
// 出力: 変更後 0番目: 坊っちゃん 450円

// 【操作2】500円以上の本だけ集め、合計を出す
const filtered: Book[] = [];
let totalPrice: number = 0;
for (const book of books) {
  if (book.price >= 500) {
    filtered.push(book);
    totalPrice = totalPrice + book.price;
  }
}

console.log("500円以上の件数:", filtered.length, "合計=" + totalPrice + "円");
for (const book of filtered) {
  console.log(" - " + book.title + " (" + book.price + "円)");
}
// 出力:
// 500円以上の件数: 2 合計=1300円
//  - こころ (500円)
//  - 吾輩は猫である (800円)

// 【操作3】先頭1件を削除する
books.splice(0, 1);
console.log("削除後の件数:", books.length, "先頭=" + books[0].title);
// 出力: 削除後の件数: 2 先頭=こころ
```

---

### 2-4. キーで1件をすぐ引く（`Map<K, V>`）

| やりたいこと | 使う部品 |
|---|---|
| コードや ID（キー）を渡して、対応する値（価格・データ）を1発で引きたい | `Map<K, V>` |

```ts
// 【宣言と作成】キーが string、値が number の Map を作る
const pricesByCode: Map<string, number> = new Map<string, number>();
pricesByCode.set("B001", 400);
pricesByCode.set("B002", 500);

console.log("件数:", pricesByCode.size);
// 出力: 件数: 2

// 【操作1】同じキーで set すると上書きされる
pricesByCode.set("B002", 550);
console.log("B002の更新後:", pricesByCode.get("B002") + "円");
// 出力: B002の更新後: 550円

// 【操作2】get の戻り値は number | undefined なので確認してから使う
const found: number | undefined = pricesByCode.get("B001");
if (found !== undefined) {
  console.log("B001が見つかった:", found + "円");
}
// 出力: B001が見つかった: 400円

const missing: number | undefined = pricesByCode.get("B999");
if (missing !== undefined) {
  console.log("B999が見つかった:", missing + "円");
} else {
  console.log("B999は登録されていない");
}
// 出力: B999は登録されていない
```

---

### 2-5. 重複チェック・存在確認だけをする（`Set<T>`）

| やりたいこと | 使う部品 |
|---|---|
| 「もう入っているか」だけを調べ、重複を自動で防ぎたい | `Set<T>` |

```ts
// 【宣言と作成】重複を許さない集合を作る
const seenTitles: Set<string> = new Set<string>();
seenTitles.add("こころ");
seenTitles.add("坊っちゃん");
seenTitles.add("こころ"); // 重複は無視される

console.log("登録件数:", seenTitles.size);
console.log("こころは入っているか:", seenTitles.has("こころ"));
console.log("三四郎は入っているか:", seenTitles.has("三四郎"));
// 出力:
// 登録件数: 2
// こころは入っているか: true
// 三四郎は入っているか: false

// 【操作】1件削除して確認
seenTitles.delete("坊っちゃん");
console.log("削除後の件数:", seenTitles.size);
// 出力: 削除後の件数: 1
```

---

## 第3章 処理を部品に分ける（関数・ファイル分割・`export`）

### 3-1. 関数を作る（同期か非同期か × 戻り値ありか `void` か）

関数を作るときは、**独立した2つの軸を組み合わせて決めます**（排他な4択ではなく、**2×2＝4パターン**の組み合わせです）。

- **軸1（同期か非同期か）**: `fetch` やファイル待機など `await` を使わないなら普通の `function`、使うなら `async function`
- **軸2（戻り値ありか `void` か）**: 計算結果を返すなら型名（`number` や `Promise<string>`）、表示や更新だけで返さないなら `void`（非同期は `Promise<void>`）

| 軸1 ＼ 軸2 | **戻り値あり**（結果を返す） | **`void`**（結果を返さない） |
|---|---|---|
| **同期 `function`**（`await` を使わない） | **① 同期 × 戻り値あり**<br>例: `function addTax(...): number` | **② 同期 × `void`**<br>例: `function printReceipt(...): void` |
| **非同期 `async function`**（中で `await` を使う） | **③ 非同期 × 戻り値あり**<br>例: `async function fetchTitle(...): Promise<string>` | **④ 非同期 × `void`**<br>例: `async function saveLog(...): Promise<void>` |

```ts
// ① 同期 × 戻り値あり
function addTax(price: number, taxRatePercent: number): number {
  return Math.floor((price * (100 + taxRatePercent)) / 100);
}

// ② 同期 × void（表示するだけで何も返さない）
function printReceipt(title: string, price: number): void {
  const total: number = addTax(price, 10);
  console.log(title + ": 税抜 " + price + "円 / 税込 " + total + "円");
}

// ③ 非同期 × 戻り値あり（待機して結果を返す）
async function loadTitleAsync(id: number): Promise<string> {
  await new Promise<void>(function (resolve) {
    setTimeout(resolve, 10);
  });
  return "書籍#" + id;
}

// ④ 非同期 × void（待機して出力するだけ）
async function logLoadedTitleAsync(id: number): Promise<void> {
  const title: string = await loadTitleAsync(id);
  console.log("④ 非同期×void: 読込完了 → " + title);
}

// 【使い方】4パターンすべてを動かして結果を見る
async function main(): Promise<void> {
  const taxed: number = addTax(500, 10);
  console.log("① 同期×戻り値あり:", taxed + "円");
  // 出力: ① 同期×戻り値あり: 550円

  printReceipt("こころ", 500);
  // 出力: こころ: 税抜 500円 / 税込 550円

  const loaded: string = await loadTitleAsync(1);
  console.log("③ 非同期×戻り値あり:", loaded);
  // 出力: ③ 非同期×戻り値あり: 書籍#1

  await logLoadedTitleAsync(2);
  // 出力: ④ 非同期×void: 読込完了 → 書籍#2
}

main();
```

---

### 3-2. 2つ以上の結果を返したいとき（結果オブジェクトの `interface` を作る）

| やりたいこと | 使う部品 |
|---|---|
| 「成功したか」と「エラー一覧」など複数項目をまとめて返したい | 結果用 `interface` を定義してオブジェクトを返す |

```ts
// 【宣言】検査結果の形と検査関数
interface ValidationResult {
  isValid: boolean;
  errors: string[];
}

function checkBook(title: string, price: number): ValidationResult {
  const errors: string[] = [];

  if (title.trim().length === 0) {
    errors.push("書名を入力してください。");
  }
  if (price < 0) {
    errors.push("価格は0円以上にしてください。");
  }

  return {
    isValid: errors.length === 0,
    errors: errors,
  };
}

// 【使い方】NGデータとOKデータの両方を渡して結果を見る
const ng: ValidationResult = checkBook("", -100);
console.log("NG結果: isValid=" + ng.isValid + " / エラー数=" + ng.errors.length);
for (const err of ng.errors) {
  console.log(" - " + err);
}
// 出力:
// NG結果: isValid=false / エラー数=2
//  - 書名を入力してください。
//  - 価格は0円以上にしてください。

const ok: ValidationResult = checkBook("こころ", 500);
console.log("OK結果: isValid=" + ok.isValid + " / エラー数=" + ok.errors.length);
// 出力: OK結果: isValid=true / エラー数=0
```

---

### 3-3. ファイルを分ける・公開範囲（`export` あり / なし）の動作

TypeScript では **ファイル＝モジュール** です。`export` を付けたものだけ別ファイルから `import` でき、付けないものはそのファイル内だけの非公開になります。

| どこから使うか | 書き方 |
|---|---|
| 他の `.ts` ファイルから使う | 宣言の先頭に `export` を付ける |
| このファイルの中だけで使う下請け関数・定数 | `export` を付けない（他ファイルから参照するとエラー） |

```ts
// --- src/price.ts ---
const DEFAULT_TAX_PERCENT: number = 10; // export なし → このファイル内だけ

export function calcWithTax(price: number): number {
  return Math.floor((price * (100 + DEFAULT_TAX_PERCENT)) / 100);
}

// --- src/index.ts ---
import { calcWithTax } from "./price";

const total: number = calcWithTax(500);
console.log("別ファイルから呼んだ税込価格:", total + "円");
// 出力: 別ファイルから呼んだ税込価格: 550円

// import { DEFAULT_TAX_PERCENT } from "./price"; // ← コンパイルエラー！（export していない）
```

---

## 第4章 外とやり取りする（JSON・非同期 `fetch`・最低限の `try / catch`）

### 4-1. JSON 文字列との変換と `try / catch`

| やりたいこと | 使う部品 |
|---|---|
| オブジェクトや配列を JSON 文字列にする | `JSON.stringify(data, null, 2)` |
| JSON 文字列をオブジェクトへ戻す | `JSON.parse(jsonText)` |
| 壊れた JSON や通信エラーで落ちないように受け止める | `try { ... } catch (err) { ... }` |

```ts
interface SavedBook {
  title: string;
  price: number;
}

// 【使い方1】配列を JSON 文字列へ変換し、元へ戻して確認する
const original: SavedBook[] = [
  { title: "坊っちゃん", price: 400 },
  { title: "こころ", price: 500 },
];

const jsonText: string = JSON.stringify(original, null, 2);
console.log("JSON文字列:\n" + jsonText);

const restored: SavedBook[] = JSON.parse(jsonText) as SavedBook[];
console.log("復元件数:", restored.length, "先頭=" + restored[0].title);
// 出力: 復元件数: 2 先頭=坊っちゃん

// 【使い方2】壊れた JSON を try / catch で安全に受け止める
const brokenJson: string = "{ 壊れたJSON";
try {
  JSON.parse(brokenJson);
  console.log("パース成功");
} catch (err: unknown) {
  if (err instanceof Error) {
    console.log("JSONの読み込みに失敗しました:", err.message);
  } else {
    console.log("不明なエラーが発生しました");
  }
}
// 出力: JSONの読み込みに失敗しました: ...
```

- **つまずきやすい点**: `JSON.parse` の戻り値は実行時に何が返るか保証されないため、`as SavedBook[]` はあくまで「仮の型付け」です。外部から来る JSON を確実に検証する方法は発展編の Zod で扱います。

---

### 4-2. HTTP 通信でデータを取得する（`fetch`）

| やりたいこと | 使う部品 |
|---|---|
| 指定 URL へ HTTP リクエストを送る | `await fetch(url)` |
| 通信が成功（200番台）したか確認する | `if (!response.ok)` |
| レスポンス本文を JSON として読む | `await response.json()` |

```ts
interface TodoItem {
  id: number;
  title: string;
  completed: boolean;
}

async function fetchTodo(id: number): Promise<void> {
  try {
    const url: string = "https://jsonplaceholder.typicode.com/todos/" + id;
    const response: Response = await fetch(url);

    if (!response.ok) {
      console.log("HTTPエラー:", response.status);
      return;
    }

    const todo: TodoItem = (await response.json()) as TodoItem;
    console.log("取得成功: id=" + todo.id + " / title=" + todo.title + " / completed=" + todo.completed);
  } catch (err: unknown) {
    if (err instanceof Error) {
      console.log("通信に失敗しました:", err.message);
    }
  }
}

// 【使い方】
fetchTodo(1);
// 出力例: 取得成功: id=1 / title=delectus aut autem / completed=false
```

- **つまずきやすい点**: `fetch` は 404 や 500 の HTTP エラーでは例外を投げません。必ず `if (!response.ok)` を確認します。

---

## 第5章 白紙から作るときの4ステップ・チェックリスト

| ステップ | 自分に問いかけること | 最初に書く部品 |
|---|---|---|
| **① データの形を決める** | 1件にどんな項目があり、固定の選択肢はあるか？ | `interface`（2-1）とリテラルユニオン `type`（2-2） |
| **② 入れ物を決める** | 順番に並べるのか、キーで引くのか、重複チェックか？ | 配列 `T[]` / `Map` / `Set`（2-0 のフロー表） |
| **③ 処理を関数に分ける** | 同期か非同期か、値を返すか返さないか？ | `function` / `async function`（3-1 の 2×2 表）・結果 `interface`（3-2） |
| **④ 外部とつなぐ** | `console.log` で動きを確かめてから、API（Hono）や画面（React）へつなぐ | `JSON` / `fetch` / `try / catch`（第4章）→ [`../hono/`](../hono/README.md) / [`../react/`](../react/README.md) |

---

## 次のステップ

基礎編で素直に書けるようになったら、モダンな型設計を扱う **[② 発展編（`02-advanced.md`）](./02-advanced.md)** へ、他人のコードの記号や省略記法を読みたいときは **[④ 読み方編（`04-reading.md`）](./04-reading.md)** へ進んでください。
