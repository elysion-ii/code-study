[← TypeScript 教科書の目次へ戻る](../README.md)

# 基礎 04：条件分岐（`if` / `switch`）とくり返し（`for...of` / `for` / `while`）

> **このページのゴール**: 分岐とくり返しの構文を、場面に応じて迷わず選べるようになること。

---

## 1. 分岐（排他な2択）とくり返し（排他な3択）

| 分類 | 構文 | 向いている場面 |
|---|---|---|
| **分岐** | `if` / `else if` / `else` | 大小比較（`>=`）や複雑な条件で分けるとき |
| **分岐** | `switch` | 1つの値が決まった候補（`"unread"` 等）のどれに一致するかで分けるとき |
| **くり返し** | `for...of` | 配列の中身を先頭から1件ずつ全部見るとき（一番よく使う） |
| **くり返し** | `for` | 「何番目か（`i`）」を使いながら決まった回数だけ回すとき |
| **くり返し** | `while` | 条件を満たしている間くり返すとき |

```ts
const price: number = 1200;
if (price >= 1000) {
  console.log("if: 高額");
} else {
  console.log("if: 標準");
}

const status: string = "reading";
switch (status) {
  case "unread":
    console.log("switch: 未読");
    break;
  case "reading":
    console.log("switch: 読書中");
    break;
  default:
    console.log("switch: 不明");
    break;
}

const titles: string[] = ["吾輩は猫である", "こころ", "三四郎"];
for (const title of titles) {
  console.log("for...of: " + title);
}

for (let i: number = 0; i < titles.length; i++) {
  console.log("for: " + (i + 1) + "冊目 = " + titles[i]);
}

let remaining: number = 2;
while (remaining > 0) {
  console.log("while: 残り " + remaining);
  remaining = remaining - 1;
}
// 出力:
// if: 高額
// switch: 読書中
// for...of: 吾輩は猫である
// for...of: こころ
// for...of: 三四郎
// for: 1冊目 = 吾輩は猫である
// for: 2冊目 = こころ
// for: 3冊目 = 三四郎
// while: 残り 2
// while: 残り 1
```

---

次へ → [基礎 05：複数のデータをまとめる（配列・`Map`・`Set`）](./05-collections.md)
