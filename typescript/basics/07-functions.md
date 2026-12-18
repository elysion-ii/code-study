[← TypeScript 教科書の目次へ戻る](../README.md)

# 基礎 07：関数の枠（`export`・`async`・`<T>`・戻り値）とファイル分割

> **このページのゴール**: 関数宣言に並ぶキーワードを左から読めるようになり、同期・非同期・戻り値の有無と `export` / `import` によるファイル分割ができるようになること。

---

## 1. 関数宣言の「枠（スロット）」

```text
[① 公開]  [② 非同期]  function  関数名     [<③ 型引数>]  (引数: 型)     : [④ 戻り値の型]
  export    async      function  fetchJson  <T>          (url: string)  : Promise<T>
```

### 同期・非同期 × 戻り値あり・`void` の組み合わせ（独立した2軸の 2×2 マトリクス）

- **軸1（同期か非同期か）**: `fetch` やタイマー待機など `await` を使わないなら普通の `function`、使うなら `async function`。
- **軸2（戻り値ありか `void` か）**: 結果を返すなら型名（`number`・`Promise<string>`）、返さないなら `void`（非同期は `Promise<void>`）。

| 軸1 ＼ 軸2 | **戻り値あり** | **`void`**（返さない） |
|---|---|---|
| **同期 `function`** | ① `function addTax(...): number` | ② `function printReceipt(...): void` |
| **非同期 `async function`** | ③ `async function loadTitle(...): Promise<string>` | ④ `async function saveLog(...): Promise<void>` |

- **ファイル分割と `export` / `import`**: 別ファイルから使いたい関数や型にだけ `export` を付けます（付けないとファイル内だけの非公開）。読む側は `import { addTax } from "./price";` で取り込みます。

```ts
// ① 同期 × 戻り値あり
export function addTax(price: number, rate: number): number {
  return Math.floor(price * (1 + rate));
}

// ② 同期 × void
export function printReceipt(title: string, price: number): void {
  const total: number = addTax(price, 0.1);
  console.log("② 同期×void:", title + " 税込=" + total + "円");
}

// ③ 非同期 × 戻り値あり（待機して結果を返す）
export async function loadTitleAsync(id: string): Promise<string> {
  await new Promise<void>(function (resolve) {
    setTimeout(resolve, 20);
  });
  return "書籍#" + id;
}

// ④ 非同期 × void（待機して出力するだけ）
export async function saveLogAsync(message: string): Promise<void> {
  await new Promise<void>(function (resolve) {
    setTimeout(resolve, 20);
  });
  console.log("④ 非同期×void: 保存 → " + message);
}

async function main(): Promise<void> {
  const taxed: number = addTax(500, 0.1);
  console.log("① 同期×戻り値あり:", taxed + "円");
  printReceipt("こころ", 500);

  const loaded: string = await loadTitleAsync("1");
  console.log("③ 非同期×戻り値あり:", loaded);
  await saveLogAsync(loaded);
}

void main();
// 出力:
// ① 同期×戻り値あり: 550円
// ② 同期×void: こころ 税込=550円
// ③ 非同期×戻り値あり: 書籍#1
// ④ 非同期×void: 保存 → 書籍#1
```

---

次へ → [基礎 08：非同期通信（`fetch`）・JSON・`try / catch`](./08-async-fetch.md)
