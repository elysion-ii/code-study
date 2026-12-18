[← TypeScript 教科書の目次へ戻る](../README.md)

# 基礎 06：`interface`・オブジェクト・`type`・`class`

> **このページのゴール**: 1件のデータをまとめる `interface` とオブジェクト、決まった選択肢を表すリテラルユニオン型（`type`）、そしてデータと処理をまとめる `class` の使い分けがわかるようになること。

---

## 1. データの形の作り方（排他な3択）

| やりたいこと | 使う部品 | 例 |
|---|---|---|
| **1件のデータの項目（型）を決める** | `interface`＋オブジェクト | `interface Book { id: string; price: number; }` |
| **決まった文字列などの選択肢を並べる** | リテラルユニオン型 `type` | `type Status = "unread" \| "reading" \| "done";` |
| **内部に状態を隠し、操作メソッドと一緒にまとめる** | `class` | `class Counter { private count: number = 0; ... }` |

```ts
// 1. リテラルユニオン型（この3つ以外の文字を入れると型エラーになる）
type ReadStatus = "unread" | "reading" | "done";

// 2. interface（1件分のデータの形）
interface Book {
  id: string;
  title: string;
  price: number;
  status: ReadStatus;
}

const book: Book = {
  id: "B001",
  title: "こころ",
  price: 500,
  status: "reading",
};
book.status = "done";
console.log("書籍:", book.title, "/ 状態:", book.status);

// 3. class（中に値を隠して操作メソッドを提供する）
class PriceBox {
  private total: number = 0;

  public add(yen: number): void {
    this.total = this.total + yen;
  }

  public getTotal(): number {
    return this.total;
  }
}

const box: PriceBox = new PriceBox();
box.add(500);
box.add(300);
console.log("合計:", box.getTotal() + "円");
// 出力:
// 書籍: こころ / 状態: done
// 合計: 800円
```

---

次へ → [基礎 07：関数の枠とファイル分割（`export`）](./07-functions.md)
