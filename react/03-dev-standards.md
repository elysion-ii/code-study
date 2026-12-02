# React の教科書 ③ `dev-standards` 編

> **この教科書のゴール**: [① 基礎編（`01-basics.md`）](./01-basics.md) と [② 発展編（`02-advanced.md`）](./02-advanced.md) の React コードに、`elysion-ii/dev-standards`（**v5.0.1 時点**）の共有ルールを適用すると **具体的にどこがどう変わるのか** を、3段階比較とルール別逆引きで理解すること。
>
> - **基準バージョンと適用範囲**: 本書は **`elysion-ii/dev-standards` v5.0.1 時点**に基づいています。v5.0.1 には React 専用のスタックルールファイルは存在しないため、共有ルール（`standard.md`・`remote-calls.md`・`security.md`・`values.md`）を React へ適用した実践例として記述しています。

---

## 目次

- [第1部 同じミニ機能の「基礎 → 発展 → dev-standards」3段階書き比べ](#第1部-同じミニ機能の基礎--発展--dev-standards3段階書き比べ)
  - [題材1：UI ハンドラからの委譲と表示判断のテスト容易化](#題材1ui-ハンドラからの委譲と表示判断のテスト容易化)
  - [題材2：非同期 API 取得のライフタイム管理・境界検証・安全なエラー案内](#題材2非同期-api-取得のライフタイム管理境界検証安全なエラー案内)
  - [題材3：クライアント UI 制御と認可境界・XSS 防止](#題材3クライアント-ui-制御と認可境界xss-防止)
- [第2部 `dev-standards` 共有ルール → React の書き方 逆引き表](#第2部-dev-standards-共有ルール--react-の書き方-逆引き表)
- [第3部 プロジェクト構成とテスト戦略の早見表](#第3部-プロジェクト構成とテスト戦略の早見表)

---

## 第1部 同じミニ機能の「基礎 → 発展 → `dev-standards`」3段階書き比べ

### 題材1：UI ハンドラからの委譲と表示判断のテスト容易化

**やりたいこと**: 「本の貸出状態と返却期限に応じて、画面に出すバッジ文言・色・返却ボタンの有効/無効を決める」。

| 観点 | ① 基礎編 | ② 発展編 | ③ `dev-standards` 準拠（`standard.md` Separation of Concerns） |
|---|---|---|---|
| 判断の置き場所 | コンポーネントの JSX や `onClick` に直書き | カスタムフック内へ移動 | **React に依存しない純粋関数（`presentation.ts`）へ分離**し、画面を描画せず単体テスト可能にする（`Keep presentation decisions testable`） |
| 現在日の扱い | コンポーネント内で `new Date()` 直呼び | 同左 | **引数 `todayIsoDate: string` で渡す**（`Functional Core, Imperative Shell`） |
| UI イベントハンドラ | 業務判断・更新をハンドラ内に書く | コールバックへ渡す | ハンドラは入力転送と呼び出しだけ（`Delegate from UI handlers`） |

#### ① 基礎編（JSX の中に表示判断と現在時刻が混ざっている）

```tsx
import type { ReactElement } from "react";

interface LoanProps {
  title: string;
  dueDate: string | null; // 貸出中なら "2026-04-01"、在庫中なら null
}

export function LoanRowBasic(props: LoanProps): ReactElement {
  const today: string = new Date().toISOString().slice(0, 10);
  let label: string = "貸出可";
  if (props.dueDate !== null) {
    if (props.dueDate < today) {
      label = "延滞中";
    } else {
      label = "貸出中";
    }
  }
  return <li>{props.title} [{label}]</li>;
}
```

#### ② 発展編（コンポーネント内に三項演算子で短縮したが、画面を描画しないとテストできない）

```tsx
import type { ReactElement } from "react";

export function LoanRowAdvanced({ title, dueDate }: { title: string; dueDate: string | null }): ReactElement {
  const today = new Date().toISOString().slice(0, 10);
  const isOverdue = dueDate !== null && dueDate < today;
  const label = dueDate === null ? "貸出可" : isOverdue ? "延滞中" : "貸出中";
  return (
    <li>
      <span>{title}</span>
      <span style={{ color: isOverdue ? "red" : "black" }}>[{label}]</span>
      <button type="button" disabled={dueDate === null}>返却</button>
    </li>
  );
}
```

#### ③ `dev-standards` 準拠（表示判断を純粋関数へ分離し、JSX は結果を描くだけ）

```ts
// --- src/loans/loanPresentation.ts（React を一切 import しない純粋判断モジュール） ---
export interface LoanBadgeView {
  readonly label: string;
  readonly tone: "neutral" | "info" | "danger";
  readonly canReturn: boolean;
}

// Keep presentation decisions testable + Functional Core:
// 現在日も引数で受け取るため、DOM を描画せず即テストできる
export function decideLoanBadge(dueDateIso: string | null, todayIsoDate: string): LoanBadgeView {
  if (dueDateIso === null) {
    return { label: "貸出可", tone: "neutral", canReturn: false };
  }
  if (dueDateIso < todayIsoDate) {
    return { label: "延滞中", tone: "danger", canReturn: true };
  }
  return { label: "貸出中", tone: "info", canReturn: true };
}

// 【テスト / コンソールでの即確認】React なしで3パターンすべて検証できる
console.log("在庫:", decideLoanBadge(null, "2026-04-05"));
console.log("貸出中:", decideLoanBadge("2026-04-10", "2026-04-05"));
console.log("延滞:", decideLoanBadge("2026-04-01", "2026-04-05"));
// 出力:
// 在庫: { label: '貸出可', tone: 'neutral', canReturn: false }
// 貸出中: { label: '貸出中', tone: 'info', canReturn: true }
// 延滞: { label: '延滞中', tone: 'danger', canReturn: true }
```

```tsx
// --- src/loans/LoanRow.tsx（画面は純粋関数の結果を描画し、操作を委譲するだけ） ---
import type { ReactElement } from "react";
import { decideLoanBadge } from "./loanPresentation";

interface LoanRowProps {
  readonly id: number;
  readonly title: string;
  readonly dueDateIso: string | null;
  readonly todayIsoDate: string;
  readonly onReturn: (id: number) => void;
}

export function LoanRow({ id, title, dueDateIso, todayIsoDate, onReturn }: LoanRowProps): ReactElement {
  const badge = decideLoanBadge(dueDateIso, todayIsoDate);

  return (
    <li>
      <span>{title}</span>
      <span data-tone={badge.tone}>[{badge.label}]</span>
      <button type="button" disabled={!badge.canReturn} onClick={() => onReturn(id)}>
        返却
      </button>
    </li>
  );
}
```

---

### 題材2：非同期 API 取得のライフタイム管理・境界検証・安全なエラー案内

**やりたいこと**: API から書籍一覧を読み込む（タイムアウト・アンマウント時キャンセル・応答の Zod 検証・安全な利用者向け案内）。

| 観点 | ① 基礎編 | ② 発展編 | ③ `dev-standards` 準拠（`remote-calls.md`・`standard.md`） |
|---|---|---|---|
| キャンセル・タイムアウト | なし | `AbortController` のみ | **`AbortController`（アンマウント中断）＋ `AbortSignal.timeout`（上限待ち）を合成** |
| 応答の信頼境界 | `await res.json() as ...` | 同左 | **API 応答も外部入力として Zod で検証**（`Treat remote responses as untrusted input`） |
| エラー表示 | `err.message` をそのまま画面表示しがち | 固定文 | **生例外や内部情報を出さず、「何が失敗し、次に何ができるか」を案内**（`Attended failures guide the user`） |

- **① 基礎編のコード**: [`01-basics.md` 第4章](./01-basics.md#第4章-外部-api-からデータを読み込んで表示するuseeffect)
- **② 発展編のコード**: [`02-advanced.md` 1-4](./02-advanced.md#1-4-アンマウント連打で壊れない非同期取得abortcontroller-クリーンアップ)

#### ③ `dev-standards` 準拠

```tsx
import { useEffect, useState } from "react";
import type { ReactElement } from "react";
import { z } from "zod";

const FETCH_TIMEOUT_MS = 5_000;

const booksResponseSchema = z.object({
  items: z.array(
    z.object({
      id: z.number().int(),
      title: z.string().min(1),
    }).readonly(),
  ),
}).readonly();

type BookItem = z.infer<typeof booksResponseSchema>["items"][number];

type BooksViewState =
  | { readonly status: "loading" }
  | { readonly status: "error"; readonly userMessage: string }
  | { readonly status: "ready"; readonly items: readonly BookItem[] };

export function BookListSection(): ReactElement {
  const [state, setState] = useState<BooksViewState>({ status: "loading" });
  const [reloadCount, setReloadCount] = useState(0);

  useEffect(() => {
    const unmountController = new AbortController();
    const signal = AbortSignal.any([
      unmountController.signal,
      AbortSignal.timeout(FETCH_TIMEOUT_MS),
    ]);

    async function load(): Promise<void> {
      setState({ status: "loading" });
      try {
        const response = await fetch("/api/books", { signal });
        if (!response.ok) {
          setState({
            status: "error",
            userMessage: "一覧を取得できませんでした。時間をおいて「再読み込み」を押してください。",
          });
          return;
        }

        // remote-calls.md / External Input: 応答ペイロードも境界で検証する
        const parsed = booksResponseSchema.safeParse(await response.json());
        if (!parsed.success) {
          setState({
            status: "error",
            userMessage: "サーバーからの応答形式が正しくありません。管理者に連絡してください。",
          });
          return;
        }

        setState({ status: "ready", items: parsed.data.items });
      } catch (err: unknown) {
        if (unmountController.signal.aborted) return; // アンマウントによる正常中断
        console.error("[BookListSection] load failed", err); // 境界で1回ログ記録
        setState({
          status: "error",
          userMessage: "通信がタイムアウトまたは中断されました。接続を確認して「再読み込み」を押してください。",
        });
      }
    }

    load();
    return () => unmountController.abort(); // Resource and Lifetime Discipline
  }, [reloadCount]);

  if (state.status === "loading") return <p>読み込み中...</p>;
  if (state.status === "error") {
    return (
      <div>
        <p>{state.userMessage}</p>
        <button type="button" onClick={() => setReloadCount((c) => c + 1)}>再読み込み</button>
      </div>
    );
  }
  return <ul>{state.items.map((b) => <li key={b.id}>{b.title}</li>)}</ul>;
}
```

---

### 題材3：クライアント UI 制御と認可境界・XSS 防止

| 観点 | やりがちな誤解（NG） | `dev-standards` 準拠（OK） |
|---|---|---|
| **認可**（`security.md` Authorization on Every Access） | `{isAdmin && <button>削除</button>}` でボタンを隠したから安全だと思う | UI の非表示は**使い勝手のためだけ**。本当の認可は必ずサーバー側（Hono 等）で毎回検証する |
| **XSS 防止**（`standard.md` Values Never Become Code） | 外部入力文字列を `dangerouslySetInnerHTML={{ __html: userInput }}` へ流す | 通常の JSX テキスト `{userInput}`（React の自動エスケープ）で描画し、生 HTML 埋め込みを避ける |

```tsx
import type { ReactElement } from "react";

// OK: JSX の {noteText} は React が自動で文字列としてエスケープするためスクリプト実行されない
export function SafeNote({ noteText }: { readonly noteText: string }): ReactElement {
  return <p>{noteText}</p>;
}
// 例: noteText = "<script>alert(1)</script>" を渡しても、ただの文字 "<script>alert(1)</script>" が表示されるだけ
```

---

## 第2部 `dev-standards` 共有ルール → React の書き方 逆引き表

| ルール（出典：v5.0.1） | 守るもの | やりがちな書き方（NG） | `dev-standards` 準拠（OK） |
|---|---|---|---|
| **Delegate from UI handlers** (`standard.md`) | UI と業務ロジックの癒着を防ぐ | `onClick` 内に複雑な計算・検証を直書き | ハンドラは入力転送と呼び出しだけにし、判断は純粋関数へ委譲 |
| **Keep presentation decisions testable** (`standard.md`) | 画面を描画せず表示ロジックを検証できる | JSX 内の三項演算子で色・文言・有効状態を計算 | `decideXxx(...)` のような純粋関数へ切り出し単体テストする |
| **Resource and Lifetime Discipline** (`standard.md`) | アンマウント後のリーク・古い更新を防ぐ | `useEffect` でイベント購読や `fetch` の後片付けなし | クリーンアップ関数で `removeEventListener`・`controller.abort()` を確実に実行 |
| **Attended failures guide the user** (`standard.md`) | ユーザーが次に何をすべきか分かる | 失敗しても無反応、または生の英語例外を表示 | 何が失敗したか＋次の行動（再試行ボタン等）を安全な日本語で表示 |
| **Values Never Become Code** (`standard.md`) | XSS 防止 | 外部文字列を `dangerouslySetInnerHTML` に渡す | JSX の自動エスケープ `{text}` を利用 |
| **Authorization on Every Access** (`security.md`) | 認可バイパス防止 | クライアントでボタンを隠すだけで終了 | UI 非表示は補助とし、必ず API サーバー側で認可検証 |

---

## 第3部 プロジェクト構成とテスト戦略の早見表

```text
my-react-app/
├── package.json
├── tsconfig.json        # strict: true / noUncheckedIndexedAccess: true
├── src/
│   ├── main.tsx
│   ├── books/           # ← 機能単位（BookListSection.tsx・useBooks.ts・bookPresentation.ts）
│   ├── loans/           # ← 機能単位（LoanRow.tsx・loanPresentation.ts）
│   └── shared/          # ← 横断基盤（apiClient.ts・エラー表示部品等）
└── tests/
    └── loans/
        └── loanPresentation.test.ts  # DOM なしで高速に回る純粋判断テスト
```

- **テストの分け方**: 表示判断や入力検証は純粋関数（`loanPresentation.ts` 等）にして Vitest で高速に全分岐を網羅し、React コンポーネントのテストは「入力 → クリック → 画面表示が変わる」主要な振る舞いに絞ります。
