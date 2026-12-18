[← 言語一覧へ戻る](../README.md)

# Hono の教科書（やりたいこと逆引き 4冊セット）

**「いつ・どういうときに・どの Hono 部品を・どう使えばいいか」** をやりたいことから逆引きし、一人称で Web API を読んで書けるようになるための4冊セットです。

---

## 4冊の使い分け

| 冊子 | ファイル | 開くタイミング | 扱う書き方 |
|---|---|---|---|
| **① 基礎編** | [`01-basics.md`](./01-basics.md) | **まず1人で動く Web API を作りたいとき** | 省略なしの最小構成だけ（`new Hono()`・`app.get`/`post`/`put`/`delete`・`c.req.param`/`query`/`json`・`c.json`・`app.route`・`app.onError`） |
| **② 発展編** | [`02-advanced.md`](./02-advanced.md) | **API を型安全・綺麗に整えたいとき** | `zValidator`・ミドルウェア・`Bindings`/`Variables`・`HTTPException`・パラメータ化 SQL・Hono RPC |
| **③ `dev-standards` 編** | [`03-dev-standards.md`](./03-dev-standards.md) | **`elysion-ii/dev-standards`（v5.0.1 時点）の `web-api.md` 等に沿った書き方を見たいとき** | RFC 9457 Problem Details・上限付きページネーション・`bodyLimit`・認可境界の3段階書き比べ ＋ ルール別逆引き表 |
| **④ 読み方編** | [`04-reading.md`](./04-reading.md) | **他人の Hono コードが読めないとき（学習のどの段階でも）** | `(c, next)`・パス`:id`・宣言枠・暗黙ステータス `200`・チェーン/省略記法・ミドルウェア横断の追い方 |

---

## 学習の進め方（おすすめ）

1. TypeScript 自体の文法が不安なときは先に [`../typescript/01-basics.md`](../typescript/01-basics.md) を引く。
2. **`01-basics.md`** のコードを `app.request(...)` 付きでそのまま実行し、HTTP ステータスと JSON 応答の動きを体感する。
3. **`02-advanced.md`** で Zod 検証・ミドルウェア・DB 接続へ引き上げる。
4. **`03-dev-standards.md`** で、本番公開 API に求められる規律（`web-api.md`・`security.md` 等）との差分を見比べる。
5. **`04-reading.md`** は学習のどの段階でも開ける辞書として使い、Hono 特有の記法・暗黙ルール・ミドルウェア横断の流れを読む。
