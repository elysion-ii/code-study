[← TypeScript 教科書の目次へ戻る](../README.md)

# 基礎 08：非同期通信（`fetch`）・JSON・`try / catch`

> **このページのゴール**: JSON 文字列とオブジェクトの変換、`fetch` を使った HTTP 通信、`try / catch` によるエラーの受け止め方を素直な形で書けるようになること。

---

## 1. 外とのやり取りで使う部品（項目別の整理）

| やりたいこと | 使う部品 | 注意点 |
|---|---|---|
| **オブジェクト ↔ JSON 文字列の変換** | `JSON.stringify` / `JSON.parse` | 壊れた JSON を渡すと例外が出るため `try / catch` で囲む |
| **外部 API からデータを取得する** | `await fetch(url)` | `fetch` は HTTP 404/500 でも例外にならないため `res.ok` を必ず確認する |

```ts
interface BookData {
  id: number;
  title: string;
}

// 1. JSON 変換と try / catch
const rawJson: string = '{"id":1,"title":"こころ"}';
try {
  const parsed: BookData = JSON.parse(rawJson) as BookData;
  console.log("JSON復元:", parsed.title);
  const backToText: string = JSON.stringify(parsed);
  console.log("JSON文字列化:", backToText);
} catch (err: unknown) {
  console.log("JSON 変換失敗:", err);
}

// 2. fetch で外部 API から取得する関数の最小形
async function fetchBookAsync(url: string): Promise<BookData | null> {
  try {
    const res: Response = await fetch(url);
    if (!res.ok) {
      console.log("HTTPエラー:", res.status);
      return null;
    }
    const data: BookData = (await res.json()) as BookData;
    return data;
  } catch (err: unknown) {
    console.log("通信エラー:", err);
    return null;
  }
}

console.log("fetchBookAsync 定義完了:", typeof fetchBookAsync);
// 出力:
// JSON復元: こころ
// JSON文字列化: {"id":1,"title":"こころ"}
// fetchBookAsync 定義完了: function
```

---

次へ → [発展 01：書き換えを防ぐ（不変設計）](../advanced/01-immutability.md)
