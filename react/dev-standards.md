[← React 教科書の目次へ戻る](./README.md)

# React の教科書 ④ `dev-standards` 編（`v6.0.0` 準拠）

> **この教科書のゴール**: [基礎編（`basics/`）](./basics/01-setup.md) と [発展編（`advanced/`）](./advanced/01-state-union.md) の React コードに、`elysion-ii/dev-standards`（**v6.0.0**）の共有ルール（`standard.md`・`remote-calls.md`・`security.md`・`values.md`）を当てると **どこがどう変わるか** を理解すること。
>
> - **適用範囲の注意**: `elysion-ii/dev-standards` v6.0.0 には React 専用のスタックルールファイルは存在しないため、共有ルールを React へ適用した実践例としてまとめています。

---

## 第1部 同じ題材の3段階比較（基礎 → 発展 → `v6.0.0` 準拠）

題材：**「表示判断を React から切り離し、画面を描画せずに単体テストできるようにする」**

| 観点 | 基礎編 | 発展編 | `v6.0.0` 準拠 |
|---|---|---|---|
| **判断の置き場所** | JSX や `onClick` に直書き | カスタムフックへ移動 | **React に依存しない純粋関数（`presentation.ts`）へ分離**（`Separation of Concerns`） |
| **現在日の扱い** | コンポーネント内で `new Date()` 直呼び | 同左 | **引数 `todayIsoDate: string`（`YYYY-MM-DD`）で外から渡す**（`Functional Core, Imperative Shell`・`values.md`） |
| **XSS・HTML 埋め込み** | JSX 文字列補間 | 同左 | `dangerouslySetInnerHTML` を使わず、`javascript:` スキームを拒否（`security.md`） |

```tsx
import type { ReactElement } from "react";

// 1. React に依存しない純粋な判断関数（Vitest 等で DOM なし・ミリ秒でテストできる）
export function getOverdueLabel(dueIsoDate: string, todayIsoDate: string): string {
  return dueIsoDate < todayIsoDate ? "期限切れ" : "貸出中";
}

// 2. React コンポーネントは受け取った結果をそのまま表示するだけ（UI 委譲）
export function LoanStatusBadge({
  dueIsoDate,
  todayIsoDate,
}: {
  readonly dueIsoDate: string;
  readonly todayIsoDate: string;
}): ReactElement {
  const label = getOverdueLabel(dueIsoDate, todayIsoDate);
  return <span>{label}</span>;
}
// 画面表示: dueIsoDate="2026-03-01", todayIsoDate="2026-04-01" → 「期限切れ」
```

---

## 第2部 `dev-standards` v6.0.0 共有ルール逆引き表

| ルール（出典：v6.0.0） | 守るもの | やりがちな書き方（NG） | `dev-standards` 準拠（OK） |
|---|---|---|---|
| **Separation of Concerns** (`standard.md`) | 表示判断のテスト容易性 | JSX 内に業務ルールを直書き | 純粋 TS 関数へ分離し、コンポーネントは表示と委譲だけ行う |
| **Lifetime & Cleanup** (`standard.md`・`remote-calls.md`) | 連打や画面離脱時の破壊防止 | `useEffect` にクリーンアップなし | `AbortController` で前リクエストを中断する |
| **Authorization & XSS** (`security.md`) | 他人データ操作とスクリプト実行防止 | 画面側でボタンを隠すだけ／`dangerouslySetInnerHTML` | 認可は必ずサーバー API 側で検証・JSX の標準エスケープに任せる |
| **Dates & Quantities** (`values.md`) | 日付ずれと計算誤差防止 | `new Date()` 直呼び・小数金額 | `YYYY-MM-DD` 文字列を引数渡し・整数最小単位（円）で扱う |

---

## 次のステップ

- **基礎から書き直したいとき** → [基礎編（`basics/`）](./basics/01-setup.md)
- **設計を引き締めたいとき** → [発展編（`advanced/`）](./advanced/01-state-union.md)
- **目の前の1行を読みたいとき** → [③ 読み方編（`reading.md`）](./reading.md)
