[← TypeScript 教科書の目次へ戻る](../README.md)

# 発展 03：失敗の伝え方を使い分ける（判別可能なユニオン `Result` 型 vs 例外）

> **このページのゴール**: 「入力ミス」のような想定内の失敗を戻り値の型（`Result`）で表し、呼び出し元に失敗時の処理を強制できるようになること。

---

## 1. 失敗の伝え方（排他な2択）

| 失敗の種類 | 選び方 | 理由 |
|---|---|---|
| **想定内の失敗**（入力値エラー・未登録） | **判別可能なユニオン `Result` 型で返す** | `ok: true` / `ok: false` の分岐を書かないと中身を取り出せず、処理漏れを防げる |
| **想定外の異常**（通信断・設定破損） | **例外（`throw new Error(...)`）** | 通常の処理を止めて上位の `try / catch` へ渡す |

```ts
type ParseResult<T> =
  | { readonly ok: true; readonly value: T }
  | { readonly ok: false; readonly message: string };

function parsePositiveInt(raw: string): ParseResult<number> {
  const n: number = Number(raw);
  if (!Number.isInteger(n) || n <= 0) {
    return { ok: false, message: "1以上の整数を入力してください" };
  }
  return { ok: true, value: n };
}

const r1 = parsePositiveInt("500");
const r2 = parsePositiveInt("-1");

if (r1.ok) {
  console.log("成功:", r1.value);
}
if (!r2.ok) {
  console.log("失敗:", r2.message);
}
// 出力:
// 成功: 500
// 失敗: 1以上の整数を入力してください
```

---

次へ → [発展 04：外部入力を実行時にも型安全に検証する（Zod）](./04-validation-zod.md)
