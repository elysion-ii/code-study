[← TypeScript 教科書の目次へ戻る](../README.md)

# 発展 04：外部入力を実行時にも型安全に検証する（Zod）

> **このページのゴール**: `as Book` による思い込みの型付けをやめ、API や JSON などの外部入力を動かしながら検証する（Zod）方法がわかるようになること。

---

## 1. 外部入力の受け止め方（排他な2択）

| やり方 | 特徴 | 使う場面 |
|---|---|---|
| **`as Book`（型アサーション）** | 実行時には何も検査しない | **外部入力には使わない**（項目が欠けていても素通りする） |
| **`z.object(...)`＋`safeParse`** | 実行時に中身を検査し、正しい型も自動で作る | フォーム入力、JSON 読込、外部 API 応答の入口 |

```ts
import { z } from "zod";

const BookInputSchema = z.object({
  title: z.string().trim().min(1),
  priceYen: z.number().int().nonnegative(),
});

type BookInput = z.infer<typeof BookInputSchema>;

const valid = BookInputSchema.safeParse({ title: "  こころ ", priceYen: 500 });
const invalid = BookInputSchema.safeParse({ title: "", priceYen: -10 });

if (valid.success) {
  const book: BookInput = valid.data;
  console.log("検証OK:", book.title, book.priceYen + "円");
}
console.log("不正入力の成否:", invalid.success);
// 出力:
// 検証OK: こころ 500円
// 不正入力の成否: false
```

---

次へ → [発展 05：テストでの差し替えと非同期の途中キャンセル（DI・`AbortSignal`）](./05-di-cancellation.md)
