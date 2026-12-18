[← TypeScript 教科書の目次へ戻る](../README.md)

# 基礎 03：「値がない（`null` / `undefined`）」の安全な扱い方

> **このページのゴール**: `null` と `undefined` の違いがわかり、`if` で安全に確認してから使えるようになること。

---

## 1. `null` と `undefined` の違い（排他な2択）

| 値 | 意味 | いつ出てくるか |
|---|---|---|
| **`undefined`** | まだ値が入っていない／引数が省略された | 配列・`Map` から見つからなかったときなど |
| **`null`** | 「空っぽ」であることをわざと表したいとき | 「まだ未選択」「データなし」を明示するとき |

```ts
const nickname: string | null = null;
const note: string | undefined = undefined;

if (nickname === null) {
  console.log("あだ名: 未設定");
} else {
  console.log("あだ名: " + nickname.trim());
}

if (note !== undefined) {
  console.log("メモ: " + note);
} else {
  console.log("メモ: なし");
}
// 出力:
// あだ名: 未設定
// メモ: なし
```

- **つまずきやすい点**: `== null` ではなく **`=== null`** / **`=== undefined`**（`=` が3つ）を使うと、数値 `0` や空文字 `""` と混同せずに済みます。

---

次へ → [基礎 04：条件分岐とくり返し](./04-branch-loop.md)
