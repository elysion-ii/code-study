[← TypeScript 教科書の目次へ戻る](./README.md)

# TypeScript の教科書 ④ `dev-standards` 編（`v6.0.0` 準拠）

> **この教科書のゴール**: [基礎編（`basics/`）](./basics/01-setup.md) と [発展編（`advanced/`）](./advanced/01-immutability.md) のコードに、`elysion-ii/dev-standards`（**v6.0.0**）の共有ルール（`standard.md`・`values.md`・`remote-calls.md`・`security.md`）を当てると **どこがどう変わるか** を理解すること。
>
> - **適用範囲の注意**: `elysion-ii/dev-standards` v6.0.0 には TypeScript 専用のスタックルールファイルは存在しないため、共有ルールを TypeScript へ適用した実践例としてまとめています。

---

## 第1部 同じ題材の3段階比較（基礎 → 発展 → `v6.0.0` 準拠）

題材：**「外部入力の検証・整数単位の金額・日付の受け渡し」**

| 観点 | 基礎編 | 発展編 | `v6.0.0` 準拠 |
|---|---|---|---|
| **外部入力** | 生オブジェクトをそのまま受け取る | Zod で検証 | 入口で `unknown` を受け、正規化＋検証後に不変型 `BookDraft` へ確定（`External Input`） |
| **金額・定数** | `number` に小数も混ぜがち・`200` 直書き | 整数チェック | 整数最小単位 `priceYen` を使い、上限は `TITLE_MAX_LENGTH = 200` で定数化（`values.md`・`Named Constants`） |
| **現在日付** | 関数の中で `new Date()` を直呼び | 自作時計を切りがち | 外殻で日付を取り、純粋関数へ `todayIsoDate: string`（`YYYY-MM-DD`）として渡す（`Functional Core, Imperative Shell`・`values.md`） |

```ts
import { z } from "zod";

const TITLE_MAX_LENGTH = 200;

const BookInputSchema = z.object({
  title: z.string().trim().min(1).max(TITLE_MAX_LENGTH),
  priceYen: z.number().int().nonnegative(),
});

export interface BookDraft {
  readonly title: string;
  readonly priceYen: number;
  readonly registeredDate: string; // カレンダー日付は時刻なしの YYYY-MM-DD
}

// 外殻（呼び出し元）から todayIsoDate を受け取る純粋関数
export function registerBook(raw: unknown, todayIsoDate: string): BookDraft {
  const parsed = BookInputSchema.safeParse(raw);
  if (!parsed.success) {
    throw new Error("入力が不正です");
  }
  return {
    title: parsed.data.title,
    priceYen: parsed.data.priceYen,
    registeredDate: todayIsoDate,
  };
}

const created: BookDraft = registerBook({ title: "  こころ ", priceYen: 500 }, "2026-04-01");
console.log("登録:", created.title, created.priceYen + "円", created.registeredDate);
// 出力: 登録: こころ 500円 2026-04-01
```

---

## 第2部 `dev-standards` v6.0.0 共有ルール逆引き表

| ルール（出典：v6.0.0） | 守るもの | やりがちな書き方（NG） | `dev-standards` 準拠（OK） |
|---|---|---|---|
| **Declared Mutation** (`standard.md`) | 意図しない書き換え防止 | `books.sort()` で元の配列を壊す | `readonly`・`readonly T[]`・`toSorted()` で新配列を返す |
| **External Input** (`standard.md`) | 未検証データの侵入防止 | `JSON.parse(s) as Book` | 境界で Zod 検証し、合格した型だけを内部へ渡す |
| **Functional Core, Imperative Shell** (`standard.md`) | テスト容易性 | 計算関数の中で `new Date()` や `fetch` | 現在日や通信結果は外殻で取り、引数として渡す |
| **Money & Dates** (`values.md`) | 小数誤差と時差ずれ防止 | `0.1 + 0.2` のような小数金額やローカル時刻の混在 | 整数最小単位（`priceYen`）・UTC（`Z`）・日付のみ（`YYYY-MM-DD`） |
| **Remote Calls & Security** (`remote-calls.md` / `security.md`) | 無限待ちと鍵漏えい防止 | タイムアウトなし `fetch`／URL `?apiKey=...` | `AbortSignal.any([AbortSignal.timeout(ms), signal])`・`Authorization` ヘッダー |

---

## 第3部 `tsconfig.json` / Lint / テスト基盤の早見表

| ツール / 設定 | 有効にする主な項目 | 助かること |
|---|---|---|
| `tsconfig.json` | `"strict": true`、`"noUncheckedIndexedAccess": true`、`"noUnusedLocals": true` | `null`/`undefined` 漏れ・配列範囲外アクセス・未使用変数を実行前に検出 |
| ESLint / Biome | `no-floating-promises`・`no-explicit-any` | `await` 忘れや `any` による型抜けを自動で止める |
| Vitest | 純粋関数に対する境界値テスト | `fetch` や DOM なしでミリ秒単位で検証できる |

---

## 次のステップ

- **基礎から書き直したいとき** → [基礎編（`basics/`）](./basics/01-setup.md)
- **設計を引き締めたいとき** → [発展編（`advanced/`）](./advanced/01-immutability.md)
- **目の前の1行を読みたいとき** → [③ 読み方編（`reading.md`）](./reading.md)
