# TypeScript の教科書 ③ `dev-standards` 編

> **この教科書のゴール**: [① 基礎編（`01-basics.md`）](./01-basics.md) と [② 発展編（`02-advanced.md`）](./02-advanced.md) の TypeScript コードに、`elysion-ii/dev-standards`（**v5.0.1 時点**）の共有ルールを適用すると **具体的にどこがどう変わるのか** を、3段階比較とルール別逆引きで理解すること。
>
> - **基準バージョンと適用範囲**: 本書は **`elysion-ii/dev-standards` v5.0.1 時点**に基づいています。v5.0.1 には TypeScript 専用のスタックルールファイルは存在しないため、共有ルール（`standard.md`・`values.md`・`remote-calls.md`・`security.md`）を TypeScript へ適用した実践例として記述しています。
> - **コードの見方**: すべての題材に宣言・作成・操作・`console.log`（`// 出力: ...` 付き）を載せています。

---

## 目次

- [第1部 同じミニ機能の「基礎 → 発展 → dev-standards」3段階書き比べ](#第1部-同じミニ機能の基礎--発展--dev-standards3段階書き比べ)
  - [題材1：入力境界検証と不変データ（書籍登録）](#題材1入力境界検証と不変データ書籍登録)
  - [題材2：外部 HTTP API 呼び出し（タイムアウト・キャンセル・レスポンス検証）](#題材2外部-http-api-呼び出しタイムアウトキャンセルレスポンス検証)
  - [題材3：ビジネス判断と時刻の扱い（Functional Core と Snapshot Before Mutate）](#題材3ビジネス判断と時刻の扱いfunctional-core-と-snapshot-before-mutate)
- [第2部 `dev-standards` 共有ルール → TypeScript の書き方 逆引き表](#第2部-dev-standards-共有ルール--typescript-の書き方-逆引き表)
- [第3部 プロジェクト構成と機械チェック基盤の早見表](#第3部-プロジェクト構成と機械チェック基盤の早見表)

---

## 第1部 同じミニ機能の「基礎 → 発展 → `dev-standards`」3段階書き比べ

### 題材1：入力境界検証と不変データ（書籍登録）

**やりたいこと**: 外部から届いた「書名」と「金額（円）」を境界で検証し、正しければ不変な登録データを作る。

| 観点 | ① 基礎編 | ② 発展編 | ③ `dev-standards` 準拠 |
|---|---|---|---|
| 境界での型 | 生オブジェクトをそのまま渡す | Zod スキーマで検証 | **生入力（`unknown`）→ 境界で正規化＋検証 → 不変な検査済み型（`BookDraft`）**（`External Input`・`Enforce Invariants`） |
| 金額の精度 | 小数も `number` で混ぜがち | 整数チェック | **整数最小単位（`priceYen`）**で保持し2進小数誤差を根絶（`values.md` Money and Exact Quantities） |
| 上限値・定数 | `200` を直書き | 同左 | 所有モジュールに **`const TITLE_MAX_LENGTH = 200`** として名前付き定数化（`Named Constants`） |
| 破壊的変更の防止 | 書き換え可能なプロパティ | `readonly` | 全フィールド `readonly`・返却配列も `readonly string[]`（`Declared Mutation`） |

#### ① 基礎編（省略なしの最小構成）

```ts
interface BookBasic {
  title: string;
  price: number;
}

function checkBasic(title: string, price: number): BookBasic | null {
  const trimmed: string = title.trim();
  if (trimmed.length === 0 || trimmed.length > 200 || price < 0) {
    return null;
  }
  return { title: trimmed, price: price };
}

const b1: BookBasic | null = checkBasic("  こころ  ", 500);
console.log("基礎:", b1);
// 出力: 基礎: { title: 'こころ', price: 500 }
```

#### ② 発展編（Zod 検証を導入したが、定数直書きや生値の再検証余地が残る）

```ts
import { z } from "zod";

const schema = z.object({
  title: z.string().trim().min(1).max(200),
  price: z.number().min(0), // 小数 500.5 も通ってしまう
});

const parsed = schema.safeParse({ title: "  こころ  ", price: 500 });
console.log("発展:", parsed.success ? parsed.data : parsed.error.issues);
// 出力: 発展: { title: 'こころ', price: 500 }
```

#### ③ `dev-standards` 準拠

```ts
import { z } from "zod";

// Named Constants: 業務上の意味を持つ上限値は所有モジュールに名前付き定数で置く
const TITLE_MAX_LENGTH = 200;
const MAX_PRICE_YEN = 10_000_000;

// External Input (Canonicalize, then validate / Reject, never repair)
// values.md: 金額は整数最小単位（円）で受け取り、2進浮動小数の誤差を防ぐ
const bookDraftSchema = z
  .object({
    title: z
      .string()
      .trim()
      .min(1, "書名は1文字以上で入力してください。")
      .max(TITLE_MAX_LENGTH, `書名は${TITLE_MAX_LENGTH}文字以内で入力してください。`),
    priceYen: z
      .number()
      .int("価格は整数（円）で入力してください。")
      .min(0, "価格は0円以上で入力してください。")
      .max(MAX_PRICE_YEN, `価格は${MAX_PRICE_YEN}円以内で入力してください。`),
  })
  .readonly();

// Enforce Invariants: 検査済み型を明示し、下流の関数はこの型だけを受け取る
export type BookDraft = z.infer<typeof bookDraftSchema>;

export type ParseBookResult =
  | { readonly ok: true; readonly draft: BookDraft }
  | { readonly ok: false; readonly errors: readonly string[] };

export function parseBookInput(raw: unknown): ParseBookResult {
  const result = bookDraftSchema.safeParse(raw);
  if (!result.success) {
    return {
      ok: false,
      errors: result.error.issues.map((issue) => issue.message),
    };
  }
  return { ok: true, draft: result.data };
}

// 【使い方】小数価格の不正入力（拒否）と正常入力を比べる
const ng = parseBookInput({ title: "こころ", priceYen: 500.5 });
console.log("NG:", ng.ok ? ng.draft : ng.errors.join(" / "));
// 出力: NG: 価格は整数（円）で入力してください。

const ok = parseBookInput({ title: "  こころ  ", priceYen: 500 });
console.log("OK:", ok.ok ? `${ok.draft.title} / ${ok.draft.priceYen}円` : ok.errors);
// 出力: OK: こころ / 500円
```

---

### 題材2：外部 HTTP API 呼び出し（タイムアウト・キャンセル・レスポンス検証）

**やりたいこと**: 外部 API から書籍情報を取得する。

| 観点 | ① 基礎編 | ② 発展編 | ③ `dev-standards` 準拠（`remote-calls.md`・`security.md`） |
|---|---|---|---|
| タイムアウト・キャンセル | なし（無限待ちの危険） | `AbortSignal` だけ | **`AbortSignal.timeout(MS)` と呼び出し元 `signal` を合成**（`AbortSignal.any`） |
| 認証情報の渡し方 | URL クエリ `?apiKey=...` に書きがち | ヘッダー渡し | **必ず `Authorization` ヘッダー**で渡し、URL やログへ絶対に出さない（`security.md`） |
| レスポンスの扱い | `await res.json() as Book` | `res.ok` チェック＋型キャスト | **応答サイズ上限を確認＋外部レスポンスも信頼せず Zod で境界検証**（`remote-calls.md`） |

#### ① 基礎編（タイムアウト・レスポンス検証なし）

```ts
async function fetchBookBasic(id: string, apiKey: string): Promise<void> {
  // NG要素: クエリ文字列に apiKey、タイムアウトなし、レスポンス無検証
  const res: Response = await fetch("https://api.example.com/books/" + id + "?apiKey=" + apiKey);
  const data: unknown = await res.json();
  console.log("基礎 応答:", data);
}
```

#### ② 発展編（ヘッダー認証・`res.ok` チェック）

```ts
async function fetchBookAdvanced(id: string, token: string, signal?: AbortSignal): Promise<unknown> {
  const res = await fetch(`https://api.example.com/books/${encodeURIComponent(id)}`, {
    headers: { Authorization: `Bearer ${token}` },
    signal,
  });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return await res.json();
}
```

#### ③ `dev-standards` 準拠

```ts
import { z } from "zod";

// remote-calls.md: 明示的なタイムアウトとレスポンスサイズ上限を定数化
const REQUEST_TIMEOUT_MS = 5_000;
const MAX_RESPONSE_BYTES = 100_000;

const remoteBookSchema = z.object({
  id: z.string().min(1),
  title: z.string().min(1),
  priceYen: z.number().int().min(0),
}).readonly();

export type RemoteBook = z.infer<typeof remoteBookSchema>;

export async function fetchRemoteBook(
  id: string,
  bearerToken: string,
  fetchFn: typeof fetch = fetch,
  callerSignal?: AbortSignal,
): Promise<RemoteBook> {
  const timeoutSignal = AbortSignal.timeout(REQUEST_TIMEOUT_MS);
  const combinedSignal = callerSignal
    ? AbortSignal.any([callerSignal, timeoutSignal])
    : timeoutSignal;

  // security.md: 資格情報は URL に載せず HTTPS + Authorization ヘッダーのみで送る
  const response = await fetchFn(`https://api.example.com/books/${encodeURIComponent(id)}`, {
    headers: { Authorization: `Bearer ${bearerToken}` },
    signal: combinedSignal,
  });

  if (!response.ok) {
    // security.md / Failure Handling: トークンや生レスポンスをエラー文へ含めない
    throw new Error(`外部書籍 API の取得に失敗しました（HTTP ${response.status}）。`);
  }

  // remote-calls.md: 応答サイズ上限を守ってから JSON をパースし、境界でスキーマ検証する
  const bodyText = await response.text();
  if (new TextEncoder().encode(bodyText).byteLength > MAX_RESPONSE_BYTES) {
    throw new Error("外部書籍 API の応答サイズが上限を超えました。");
  }

  const parsed = remoteBookSchema.safeParse(JSON.parse(bodyText));
  if (!parsed.success) {
    throw new Error("外部書籍 API の応答形式が想定と一致しません。");
  }

  return parsed.data;
}

// 【使い方】テスト用フェイク fetch を渡して検証成功と不正応答拒否の両方を確認
async function demo(): Promise<void> {
  const okFetch: typeof fetch = async () =>
    new Response(JSON.stringify({ id: "B1", title: "こころ", priceYen: 500 }), { status: 200 });

  const book = await fetchRemoteBook("B1", "secret-token", okFetch);
  console.log("取得成功:", `${book.id} / ${book.title} / ${book.priceYen}円`);
  // 出力: 取得成功: B1 / こころ / 500円

  const brokenFetch: typeof fetch = async () =>
    new Response(JSON.stringify({ id: "B1", title: "", priceYen: -1 }), { status: 200 });
  try {
    await fetchRemoteBook("B1", "secret-token", brokenFetch);
  } catch (err: unknown) {
    if (err instanceof Error) console.log("不正応答を境界で遮断:", err.message);
  }
  // 出力: 不正応答を境界で遮断: 外部書籍 API の応答形式が想定と一致しません。
}

demo();
```

---

### 題材3：ビジネス判断と時刻の扱い（Functional Core と Snapshot Before Mutate）

**やりたいこと**: 「返却期限（カレンダー日付 `YYYY-MM-DD`）を過ぎた貸出だけを抽出し、元配列を壊さずに返す」。

| 観点 | ① 基礎編 | ② 発展編 | ③ `dev-standards` 準拠 |
|---|---|---|---|
| 現在日の取得 | 関数の中で `new Date()` を直呼び | 自作 `Clock` インターフェースを切る | **外殻で日付を取り、純粋関数の引数 `todayIsoDate: string` として渡す**（`Functional Core, Imperative Shell`・`values.md`） |
| 抽象の要否 | なし | 1実装しかない `Clock` を作りがち | **不要な抽象は作らない**（`Build for Current Requirements`） |
| 日付の表現 | `new Date("2026-04-01")`（時差ズレの元） | 同左 | 時刻を持たないカレンダー日付は **`YYYY-MM-DD` 文字列（ISO 8601 日付）**として独立保持（`values.md` Keep calendar dates distinct from instants） |

#### ① 基礎編（現在時刻が関数内部に埋まっている）

```ts
interface LoanBasic {
  title: string;
  dueDate: string; // "2026-04-01"
}

function findOverdueBasic(loans: LoanBasic[]): string[] {
  const today: string = new Date().toISOString().slice(0, 10); // 実行日によって結果が変わる
  const result: string[] = [];
  for (const loan of loans) {
    if (loan.dueDate < today) {
      result.push(loan.title);
    }
  }
  return result;
}

console.log("基礎:", findOverdueBasic([{ title: "坊っちゃん", dueDate: "2020-01-01" }]));
// 出力: 基礎: [ '坊っちゃん' ]
```

#### ② 発展編（1実装しかない自作 `Clock` を作ってしまう例）

```ts
interface Clock { todayIso(): string; }
const fixedClock: Clock = { todayIso: () => "2026-04-05" };

function findOverdueAdvanced(loans: readonly LoanBasic[], clock: Clock): string[] {
  const today = clock.todayIso();
  return loans.filter((l) => l.dueDate < today).map((l) => l.title);
}

console.log("発展:", findOverdueAdvanced([{ title: "坊っちゃん", dueDate: "2026-04-01" }], fixedClock));
// 出力: 発展: [ '坊っちゃん' ]
```

#### ③ `dev-standards` 準拠

```ts
export interface LoanRecord {
  readonly title: string;
  readonly dueDate: string; // カレンダー日付（YYYY-MM-DD）を UTC 瞬間値と分離して持つ
}

// Functional Core: I/O も現在時刻取得もせず、不要な Clock インターフェースも作らない
export function findOverdueLoans(
  loans: readonly LoanRecord[],
  todayIsoDate: string,
): readonly LoanRecord[] {
  return loans.filter((loan) => loan.dueDate < todayIsoDate);
}

// 【使い方】外殻側で基準日を渡し、純粋関数で判定する
const loans: readonly LoanRecord[] = [
  { title: "坊っちゃん", dueDate: "2026-04-01" },
  { title: "こころ", dueDate: "2026-04-10" },
];

const overdue = findOverdueLoans(loans, "2026-04-05");
console.log("準拠 延滞件数=" + overdue.length + " / 先頭=" + overdue[0]?.title);
// 出力: 準拠 延滞件数=1 / 先頭=坊っちゃん
```

---

## 第2部 `dev-standards` 共有ルール → TypeScript の書き方 逆引き表

| ルール（出典：v5.0.1） | 守るもの | やりがちな書き方（NG） | `dev-standards` 準拠（OK） |
|---|---|---|---|
| **Declared Mutation** (`standard.md`) | 知らないうちに値が書き換わらない | `books.sort()` で引数の配列を破壊 | `readonly`・`readonly T[]`・`toSorted()`・新オブジェクト返却 |
| **External Input / Enforce Invariants** (`standard.md`) | 未検証データが内部へ流れない | `JSON.parse(s) as Book` | 入口で `unknown` を Zod 検証し、検査済み型（`BookDraft`）だけ下流へ渡す |
| **Functional Core, Imperative Shell** (`standard.md`) | 判断ロジックを I/O なしでテスト可能にする | 判定関数の中で `new Date()` や `fetch()` | I/O・時刻取得は外殻で行い、純粋関数へ引数で渡す |
| **Build for Current Requirements** (`standard.md`) | 使わない抽象で読みにくくなるのを防ぐ | 実装が1つだけの `interface` を量産 | 差し替え要件（テスト偽物含む）がある境界だけ抽象化 |
| **Minimal Visibility** (`standard.md`) | 意図しない依存の広がりを防ぐ | 全ファイルで全関数を `export` | 他モジュールから使う公開口だけ `export` |
| **Named Constants** (`standard.md`) | マジックナンバーの散在・ズレを防ぐ | `200` や `5000` を複数箇所に直書き | 所有モジュールに `const TITLE_MAX_LENGTH = 200` で定義 |
| **Values Never Become Code** (`standard.md`) | インジェクション防止 | SQL や HTML への文字列連結 | パラメータ化クエリ・フレームワークのエスケープ |
| **Failure Handling** (`standard.md`) | 黙殺や内部情報漏えいを防ぐ | 空の `catch {}` / 生エラー詳細を画面へ表示 | 境界で1回ログ記録し、利用者へは安全な案内文と次の行動を返す |
| **Money / Time / Formatting** (`values.md`) | 小数誤差・時差ズレ・ロケール差を防ぐ | 金額に小数 `number`、日付にローカル `Date` | 金額は整数最小単位、瞬間は UTC ISO 8601、カレンダー日は `YYYY-MM-DD` |
| **Timeouts & Boundaries** (`remote-calls.md`) | 無限待ち・巨大応答による枯渇を防ぐ | タイムアウトなしの `fetch` | `AbortSignal.timeout`＋呼び出し元 `signal` 合成＋サイズ上限＋Zod 検証 |
| **Secrets & Randomness** (`security.md`) | 秘密漏えい・予測可能なトークンを防ぐ | URL に API キー、`Math.random()` でトークン生成 | ヘッダー渡し・秘密ストア保管、`crypto.randomUUID()` / `crypto.getRandomValues()` |

---

## 第3部 プロジェクト構成と機械チェック基盤の早見表

### 3-1. フォルダ構成（技術レイヤーではなく、ビジネス機能で分ける）

```text
my-ts-app/
├── package.json
├── tsconfig.json        # strict・noUncheckedIndexedAccess 等の厳格設定
├── src/
│   ├── books/           # ← 「書籍」機能でまとめる（型・検証・ロジック・保存）
│   ├── loans/           # ← 「貸出」機能でまとめる
│   └── shared/          # ← 機能横断の共通基盤（HTTPクライアント設定・ロガー等）
└── tests/
    └── books/
        └── parseBookInput.test.ts
```

### 3-2. 機械チェック設定が守ってくれること

| ツール / 設定 | 有効にする主な項目 | これがあると何が助かるか |
|---|---|---|
| `tsconfig.json` | `"strict": true`、`"noUncheckedIndexedAccess": true`、`"noUnusedLocals": true`、`"noUnusedParameters": true` | `null`/`undefined` 見落とし、配列範囲外アクセス、未使用変数・引数（`Leave No Vestiges`）をコンパイル時に検出 |
| ESLint / Biome | フォーマット検証・`no-floating-promises`・`no-explicit-any` | `await` 忘れ・`any` による型抜け・表記ゆれを自動で止める |
| `npm audit` | 依存パッケージの既知脆弱性チェック | `standard.md`（Known-vulnerable dependencies are found）を自動確認 |
| Vitest | `Method_Scenario_ExpectedResult` 相当のテスト記述 | 純粋な判断関数（Functional Core）をミリ秒単位で検証 |
