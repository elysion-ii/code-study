[← TypeScript 教科書の目次へ戻る](./README.md)

# TypeScript の教科書 ④ 読み方編（記号・構文枠・暗黙ルール・省略記法の逆引き）

> **この教科書のゴール**: 他人が書いた TypeScript のコードを見たときに、**記号の意味・宣言の枠組み・暗黙ルール・省略記法を基礎編の形へ分解して自力で読めるようになること**。
>
> - **開くタイミング**: ①基礎編や②発展編の途中でも、**目の前のコードが読めないとき**にいつでも開いて構いません（順番に読み切る必要はありません）。
> - **コードの見方**: 基礎編と同じく **宣言 → 作成 → 操作 → `console.log`（`// 出力: ...` 付き）** を1セットにしています。

---

## 目次

- [第1章 記号・演算子からの逆引き表](#第1章-記号演算子からの逆引き表)
- [第2章 宣言の「枠（スロット）」分解図](#第2章-宣言の枠スロット分解図)
- [第3章 書かないとどうなるか（暗黙ルール・デフォルト一覧）](#第3章-書かないとどうなるか暗黙ルールデフォルト一覧)
- [第4章 省略記法 → 省略しない形（基礎編の形）逆引き表](#第4章-省略記法--省略しない形基礎編の形逆引き表)
- [第5章 複合1行の段階的分解トレース例](#第5章-複合1行の段階的分解トレース例)
- [第6章 ファイル・型をまたぐ追い方（型定義 → 実装 → import/export 呼び出し元）](#第6章-ファイル型をまたぐ追い方型定義--実装--importexport-呼び出し元)

---

## 第1章 記号・演算子からの逆引き表

検索しづらい記号を見たときに引ける **見た目 → 名前 → 意味（記号別・独立した逆引き表）** です。

| 見た目 | 名前 | 何を表すか | 短い例 |
|---|---|---|---|
| `=>` | アロー関数（`function` の省略） | 左の引数を受け取り右の式・処理を実行する | `(x: number) => x * 2` |
| `?`（プロパティ・引数名） | 省略可能（オプショナル） | そのプロパティや引数を渡さなくてもよい（`undefined` になり得る） | `nickname?: string` |
| `?.` | オプショナルチェーン | 左辺が `null` / `undefined` なら後ろを呼ばず `undefined` を返す | `user?.name` |
| `??` | Null 合体演算子 | 左辺が `null` / `undefined` のときだけ右辺を使う（`0` や `""` はそのまま） | `count ?? 0` |
| `??=` | Null 合体代入 | 左辺が `null` / `undefined` のときだけ右辺を代入する | `name ??= "ゲスト";` |
| `? :` | 三項演算子 | 条件が真なら左、偽なら右を返す | `isOk ? "OK" : "NG"` |
| `\|\|` / `&&` | 論理和・論理積（短絡評価） | 左辺の真偽に応じて左または右の値をそのまま返す | `title \|\| "無題"` / `isOk && run()` |
| `!`（式の後ろ） | 非 null アサーション | 「ここは `null` / `undefined` ではない」と型検査へ強制通知する | `input!.value` |
| `as` | 型アサーション | コンパイラが推論した型を別の型として扱わせる（実行時変換はしない） | `data as Book` |
| `...` | スプレッド／残余構文 | 配列・オブジェクトの中身を展開、または残りの引数を配列で受ける | `{ ...book, price: 400 }` / `(...args: string[])` |
| `<T>` | 型引数（ジェネリクス） | 扱う型をあとから差し込める枠 | `Array<Book>` / `Promise<string>` |
| `\|` / `&` | ユニオン型／交差型 | 「A または B」／「A と B の両方の性質を合わせる」 | `string \| number` / `A & B` |
| `keyof` / `typeof` | 型演算子 | 型のキー一覧を文字列ユニオンで取る／値から型を取り出す | `keyof Book` / `typeof config` |
| `satisfies` | `satisfies` 演算子 | 指定した型に合うか検査しつつ、より具体的な推論型を保つ | `{ port: 3000 } satisfies Config` |
| `` `${}` `` | テンプレートリテラル | バッククォート内で変数や式を文字列へ埋め込む | `` `価格: ${price}円` `` |
| `import type` | 型専用インポート | 型情報だけを読み込む（実行時の JS には残らない） | `import type { Book } from "./types";` |

---

## 第2章 宣言の「枠（スロット）」分解図

TypeScript の宣言は **決まった順番の枠（スロット）** に並びます。型注釈（`: 型`）と実体の値（`= 値`）を分けて読むのがコツです。

### 2-1. 変数宣言と関数宣言の枠

```text
// 変数宣言
[① 再代入制御]   変数名   [: ② 型注釈（省略で推論）]   = 初期値;
  const          price    : number                     = 500;

// 関数宣言
[① 公開]  [② 非同期]  function  関数名  [<③ 型引数>] (引数: 型)  [: ④ 戻り値の型]
  export    async      function  fetchBook <T>         (id: string) : Promise<Book>

// アロー関数（変数に関数を入れる形）
[① 公開]  const  関数名  = [② 非同期] (引数: 型) [: ④ 戻り値の型] => 式または { 処理 }
  export  const  double  =            (x: number) : number          => x * 2;
```

| 枠 | 入るキーワード | 組み合わせルール | 意味 |
|---|---|---|---|
| **変数の再代入** | `const` / `let` | **排他（1つ必須）** | 再代入禁止（基本）／再代入あり |
| **① 公開** | `export` / `export default` | **排他（最大1つ）** | 別ファイルから `import` できる（省略でファイル内非公開） |
| **② 非同期** | `async` | `export` と組み合わせ可 | 中で `await` を使える。戻り値は自動で `Promise<T>` に包まれる |
| **④ 戻り値（同期）** | `void` / `string` / `Book` 等 | 非同期と排他 | `void` は何も返さない |
| **④ 戻り値（非同期）** | `Promise<void>` / `Promise<T>` | `async` とセットで使う | 完了後に `T` を返す約束（`await` で中身 `T` を取り出す） |

### 2-2. `interface` / `type` / `class` の枠

```text
[① 公開]  interface  型名   [extends 親型]  { [readonly] プロパティ[?]: 型; }
  export  interface  Book                   { readonly id: string; note?: string; }

[① 公開]  class  クラス名  [implements 契約] { [② 公開範囲] [readonly] 名前: 型; }
  export  class  BookRepo  implements Repo  {  private    readonly  items: Book[]; }
```

| 対象 | 枠に入るキーワード | 組み合わせルール | 意味 |
|---|---|---|---|
| **`class` の公開範囲** | `public` / `private` / `protected` | **排他（最大1つ）** | どこからでも／クラス内のみ／クラスと子クラスのみ（省略は `public`） |
| **プロパティの変更制御** | `readonly` | 公開範囲・`?` と組み合わせ可 | 初期化後の書き換えを型検査で禁止する |

---

## 第3章 書かないとどうなるか（暗黙ルール・デフォルト一覧）

コードに書かれていない部分の既定動作（項目別の独立一覧）です。

| 省略した場所 | 書かないとどうなるか | 注意点・理由 |
|---|---|---|
| 関数・型・変数の先頭の `export` | **そのファイル内だけの非公開** になる | 別ファイルから `import` できない |
| `class` 内のメソッド・プロパティの公開範囲 | **`public`** になる | C# の `private` とは逆なので注意 |
| `interface` 内のメンバーの公開範囲 | **常に `public`**（アクセス修飾子は書けない） | 外向けの型の契約だから |
| `async` 関数の戻り値の中身 | **`return` した値が自動で `Promise<T>` に包まれる** | 呼び出し元は `await` を付けて `T` を取り出す |
| `return` を書かない関数の戻り値 | **`undefined`** が返る（型は `void`） | 値を返さない関数は `void` を書く |
| 変数の `: 型` 注釈 | **右辺の初期値から型が推論される** | `const n = 500;` → `number` 型、`let s = "A";` → `string` 型 |
| 関数の引数に `= 値` がある | **呼び出し側で引数を省略できる** | 省略時または `undefined` を渡したときに既定値が使われる |
| `tsconfig` で `"strict": true` | **`null` / `undefined` を他の型へ混ぜられなくなる** | `string \| undefined` を明示しないと渡せない |

---

## 第4章 省略記法 → 省略しない形（基礎編の形）逆引き表

実務の TypeScript で出会う省略記法を、**基礎編の省略しない形** と並べて引ける逆引き表です。

| 省略した書き方 | 省略しない形（基礎編の形） | 動作上の注意点（完全に同じでない点） |
|---|---|---|
| `const n = 500;` | `const n: number = 500;` | 同じ。右辺から型を推論する |
| `(x: number) => x * 2` | `function (x: number): number { return x * 2; }` | **違い**: アロー関数は自分専用の `this` を持たず外側の `this` を引き継ぐ |
| `const { title, price } = book;` | `const title = book.title; const price = book.price;` | オブジェクト分割代入 |
| `const { name: userName, role = "一般" } = user;` | `const userName = user.name; const role = user.role !== undefined ? user.role : "一般";` | 分割代入のリネーム（`: 別名`）とデフォルト値（`= 値`） |
| `const [first, second] = list;` | `const first = list[0]; const second = list[1];` | 配列分割代入 |
| `{ ...book, price: 400 }` | `Object.assign({}, book, { price: 400 })` | 浅いコピー（ネストされた中身のオブジェクトは共有される） |
| `{ title, price }` | `{ title: title, price: price }` | 同じ（変数名とキー名が一致するときの短縮プロパティ） |
| `{ greet(name: string) { return name; } }` | `{ greet: function (name: string) { return name; } }` | オブジェクト内の短縮メソッド記法 |
| `function logAll(...tags: string[])` | 配列1つを受け取る `function logAll(tags: string[])` | 残余引数（可変個の引数を配列 `tags` にまとめる） |
| `function greet(name: string = "匿名")` | `name: string \| undefined` を受けて `if` で補う | デフォルト引数（省略または `undefined` のとき既定値） |
| `` `${title}: ${price}円` `` | `title + ": " + price + "円"` | 同じ（テンプレートリテラル） |
| `user?.name` | `user === null \|\| user === undefined ? undefined : user.name` | **違い**: `user` を1回しか評価しない |
| `name ?? "名無し"` | `name !== null && name !== undefined ? name : "名無し"` | **違い**: `0` や `""` では右辺にならず、`null`/`undefined` のときだけ右辺になる（`\|\|` と違う） |
| `name ??= "ゲスト";` | `if (name === null \|\| name === undefined) { name = "ゲスト"; }` | 同じ |
| `price >= 1000 ? "高" : "安"` | `if (price >= 1000) { ... } else { ... }` | 三項演算子（値だけを2択で選ぶ） |
| `el!.focus()` | `if (el !== null && el !== undefined) { el.focus(); }` | **危険**: 非 null アサーション `!` は実行時チェックをしない（`null` だと実行時に落ちる） |
| `raw as Book` | 実行時検証（`typeof` や Zod）で `Book` と確認して使う | **注意**: `as` は型チェックを黙らせるだけで実行時の中身は変えない |
| `const cfg = { port: 3000 } satisfies Config;` | 型チェックしつつリテラル型 `3000` を保つ | `const cfg: Config = ...` と違い、より具体的な推論型を失わない |
| `const roles = ["admin", "user"] as const;` | 各要素を変更不可・リテラル型のまま固定 | 配列やオブジェクト全体を読み取り専用＋具体的な値型に固定する |
| `type K = keyof Book;` | `"id" \| "title" \| "priceYen"` | 型のキー名をユニオン型で取り出す |
| `type Id = Book["id"];` | `string`（`Book` の `id` プロパティの型） | インデックスアクセス型（別の型のプロパティ型を再利用する） |
| `first(names)` | `first<string>(names)` | 引数 `names` から型 `T` が決まるときは `<string>` を省略可 |
| `import type { Book } from "./book";` | `import { Book } from "./book";` | 型専用の読み込み（コンパイル後の JS には残らない） |

### 4-1. よく迷う省略記法の「宣言＋使い方＋出力」確認集

#### ① `??` と `||` の違い・分割代入（リネームと既定値）

```ts
// ① ?? と || の決定的な違い（0 や "" の扱い）
const stockZero: number = 0;
console.log("0 || 99 =", stockZero || 99); // 0 は偽扱いなので 99 になる（バグのもと）
console.log("0 ?? 99 =", stockZero ?? 99); // null/undefined ではないので 0 のまま
// 出力:
// 0 || 99 = 99
// 0 ?? 99 = 0

// ② 分割代入＋リネーム＋デフォルト値＋オプショナルチェーン
interface User {
  readonly name: string;
  readonly nickname?: string;
}

const user: User = { name: "太郎" };
const { name: userName, nickname = "未設定" } = user;
console.log(`名前=${userName} / ニックネーム=${nickname} / 長さ=${user.nickname?.length ?? 0}`);
// 出力: 名前=太郎 / ニックネーム=未設定 / 長さ=0
```

#### ② 残余引数 `...args` と `satisfies`

```ts
interface ServerConfig {
  readonly port: number | string;
}

// satisfies は ServerConfig に合うか検査しつつ port を number 型として保つ
const config = { port: 3000 } satisfies ServerConfig;
const nextPort: number = config.port + 1; // number として計算できる

function joinLabels(prefix: string, ...labels: string[]): string {
  return prefix + ": " + labels.join(", ");
}

console.log("nextPort =", nextPort);
console.log(joinLabels("タグ", "TS", "基礎"));
// 出力:
// nextPort = 3001
// タグ: TS, 基礎
```

---

## 第5章 複合1行の段階的分解トレース例

### 例1：分割代入引数 ＋ デフォルト値 ＋ アロー関数 ＋ 三項演算子 ＋ テンプレートリテラル

```ts
// 元の1行
const label = ({ name, active = true }: { name: string; active?: boolean }) => active ? name : `${name}（無効）`;
```

| ステップ | 何を戻すか | 展開後の形 |
|---|---|---|
| **Step 1** | 引数の分割代入＋デフォルト値を戻す | `function label(user: { name: string; active?: boolean }): string { const name = user.name; const active = user.active !== undefined ? user.active : true; ... }` |
| **Step 2** | `=>` を `return` 付きの関数本体に戻す | `{ ... return active ? name : ...; }` |
| **Step 3** | `? :` と `` `${}` `` を `if / else` と `+` 結合に戻す | `if (active) { return name; } return name + "（無効）";` |

```ts
interface User {
  readonly name: string;
  readonly active?: boolean;
}

const label = ({ name, active = true }: User): string => (active ? name : `${name}（無効）`);

function labelExpanded(user: User): string {
  const name: string = user.name;
  const active: boolean = user.active !== undefined ? user.active : true;
  if (active) {
    return name;
  }
  return name + "（無効）";
}

console.log("省略形:", label({ name: "花子", active: false }));
console.log("展開形:", labelExpanded({ name: "花子", active: false }));
// 出力:
// 省略形: 花子（無効）
// 展開形: 花子（無効）
```

### 例2：配列高階メソッドの連鎖（`filter` → `map` → `reduce`）

```ts
interface Item {
  readonly title: string;
  readonly price: number;
  readonly inStock: boolean;
}

const items: readonly Item[] = [
  { title: "本A", price: 500, inStock: true },
  { title: "本B", price: 800, inStock: false },
  { title: "本C", price: 1200, inStock: true },
];

// 1. filter で在庫ありだけ残す → 2. map で価格の配列にする → 3. reduce で 0 から合計する
const total: number = items
  .filter((x) => x.inStock)
  .map((x) => x.price)
  .reduce((sum, price) => sum + price, 0);

console.log("在庫合計:", total);
// 出力: 在庫合計: 1700
```

---

## 第6章 ファイル・型をまたぐ追い方（型定義 → 実装 → import/export 呼び出し元）

TypeScript の複数ファイル構成を読むときは、**「① `interface` / `type` の型定義 → ② `export` された実装関数（依存の受け取り方）→ ③ `import` する呼び出し元」** の順に追います（順に実行する読み方手順）。

| 順番 | 見る場所 | 何を確かめるか |
|---|---|---|
| **1** | `types.ts`（`interface` / `type`） | データの形と、差し替える関数型（例：`(id: string) => Promise<Book>`） |
| **2** | サービス関数（`export async function ...`） | 引数で何を受け取り、戻り値が `Promise<T>` かどうか |
| **3** | 呼び出し元（`import ...`） | `await` で結果を取り出しているか、どの実装を渡しているか |

```ts
// 1. 【型定義】データの形と、差し替え可能な取得関数の型
export interface Book {
  readonly id: string;
  readonly title: string;
}

export type FetchBookById = (id: string) => Promise<Book | null>;

// 2. 【実装】取得関数を引数で受け取り、async / await で加工して返す
export async function getBookLabelAsync(id: string, fetchBook: FetchBookById): Promise<string> {
  const book: Book | null = await fetchBook(id);
  if (book === null) {
    return "見つかりません";
  }
  return `[${book.id}] ${book.title}`;
}

// 3. 【呼び出し元】テスト用ダミー関数を渡して実行する
const fakeFetch: FetchBookById = async (id: string) => {
  if (id === "1") {
    return { id: "1", title: "こころ" };
  }
  return null;
};

async function main(): Promise<void> {
  console.log(await getBookLabelAsync("1", fakeFetch));
  console.log(await getBookLabelAsync("99", fakeFetch));
}

void main();
// 出力:
// [1] こころ
// 見つかりません
```

---

## 次のステップ（4冊の使い分け）

- **明示的な最小構成で書いてみたいとき** → [① 基礎編（`01-basics.md`）](./01-basics.md)
- **動くコードを綺麗に直したいとき** → [② 発展編（`02-advanced.md`）](./02-advanced.md)
- **`elysion-ii/dev-standards` 準拠の設計を見たいとき** → [③ `dev-standards` 編（`03-dev-standards.md`）](./03-dev-standards.md)
