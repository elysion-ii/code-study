# Hono の教科書 ③ `dev-standards` 編

> **この教科書のゴール**: [① 基礎編（`01-basics.md`）](./01-basics.md) と [② 発展編（`02-advanced.md`）](./02-advanced.md) の Hono API に、`elysion-ii/dev-standards`（**v5.0.1 時点**）の共有ルールを適用すると **具体的にどこがどう変わるのか** を、3段階比較とルール別逆引きで理解すること。
>
> - **基準バージョンと適用範囲**: 本書は **`elysion-ii/dev-standards` v5.0.1 時点**に基づいています。v5.0.1 には Hono 専用のスタックルールファイルは存在しないため、共有ルール（`web-api.md`・`standard.md`・`security.md`・`db.md`・`values.md`）を Hono へ適用した実践例として記述しています。
> - **確認方法**: すべて `await app.request(...)` ＋ `console.log`（`// 出力: ...` 付き）で確認できます。

---

## 目次

- [第1部 同じミニ機能の「基礎 → 発展 → dev-standards」3段階書き比べ](#第1部-同じミニ機能の基礎--発展--dev-standards3段階書き比べ)
  - [題材1：統一エラー形式（RFC 9457 Problem Details）と HTTP ステータス](#題材1統一エラー形式rfc-9457-problem-detailsと-http-ステータス)
  - [題材2：上限付きページネーションと決定的ソート（一覧 API）](#題材2上限付きページネーションと決定的ソート一覧-api)
  - [題材3：リクエストサイズ上限・ヘッダー認証・オブジェクト単位認可](#題材3リクエストサイズ上限ヘッダー認証オブジェクト単位認可)
- [第2部 `dev-standards` 共有ルール → Hono の書き方 逆引き表](#第2部-dev-standards-共有ルール--hono-の書き方-逆引き表)
- [第3部 プロジェクト構成と運用チェック基盤の早見表](#第3部-プロジェクト構成と運用チェック基盤の早見表)

---

## 第1部 同じミニ機能の「基礎 → 発展 → `dev-standards`」3段階書き比べ

### 題材1：統一エラー形式（RFC 9457 Problem Details）と HTTP ステータス

**やりたいこと**: 入力不正（400）・未存在（404）・想定外障害（500）のすべてを、一貫した構造かつ内部情報を漏らさない応答で返す。

| 観点 | ① 基礎編 | ② 発展編 | ③ `dev-standards` 準拠（`web-api.md`・`standard.md`） |
|---|---|---|---|
| エラー構造 | ルートごとに `{ error: "..." }` や `{ message: "..." }` がバラバラ | `HTTPException` を使うが応答形が混在しがち | 全エンドポイントで **RFC 9457 Problem Details（`type`, `title`, `status`, `detail` + `Content-Type: application/problem+json`）** に統一 |
| HTTP ステータス | エラーを `200 OK` に包んでしまう事故が起きやすい | 400 / 404 / 500 を使い分け | `200 OK` にエラーを包むことを厳禁。結果クラスに一致する `4xx` / `5xx` を返す |
| 内部詳細の保護 | `err.message` やスタックトレースを返してしまいがち | 一部隠蔽 | **生の例外・内部パス・接続文字列は絶対に応答へ出さず**、境界で1回だけログ記録（`Failure Handling`） |

#### ① 基礎編（エラー形がバラバラ・生例外を返してしまう例）

```ts
import { Hono } from "hono";
import type { Context } from "hono";

const app: Hono = new Hono();
app.get("/books/:id", function (c: Context): Response {
  // NG要素: 失敗なのに 200 で返す／エラー形式が場当たり的
  return c.json({ ok: false, msg: "not found" }, 200);
});

async function demo(): Promise<void> {
  const res: Response = await app.request("/books/99");
  console.log("基礎:", res.status, await res.text());
  // 出力: 基礎: 200 {"ok":false,"msg":"not found"}
}
demo();
```

#### ② 発展編（正しいステータスコードだが、バリデーションと想定外で応答形式がズレる）

```ts
import { Hono } from "hono";
import { HTTPException } from "hono/http-exception";

const app = new Hono();
app.get("/books/:id", () => {
  throw new HTTPException(404, { message: "見つかりません" });
});
app.onError((err, c) => {
  if (err instanceof HTTPException) return c.json({ error: err.message }, err.status);
  return c.json({ message: err.message }, 500); // キー名も統一されておらず、内部メッセージを露出
});

async function demo(): Promise<void> {
  const res = await app.request("/books/99");
  console.log("発展:", res.status, await res.text());
  // 出力: 発展: 404 {"error":"見つかりません"}
}
demo();
```

#### ③ `dev-standards` 準拠

```ts
import { Hono } from "hono";
import type { Context } from "hono";
import type { ContentfulStatusCode } from "hono/utils/http-status";

// web-api.md (Uniform Error Format): 全エラー応答を RFC 9457 Problem Details で統一する1か所のヘルパー
interface ProblemDetails {
  readonly type: string;
  readonly title: string;
  readonly status: ContentfulStatusCode;
  readonly detail: string;
}

function problemResponse(c: Context, problem: ProblemDetails): Response {
  return c.json(problem, problem.status, {
    "Content-Type": "application/problem+json",
  });
}

class BookNotFoundError extends Error {
  constructor(readonly bookId: string) {
    super(`Book not found: ${bookId}`);
  }
}

const app = new Hono();

app.get("/books/:id", (c) => {
  const id = c.req.param("id");
  if (id === "boom") {
    throw new Error("SQLITE_BUSY: /var/private/db/prod.sqlite"); // 内部詳細を含む想定外障害
  }
  if (id !== "1") {
    throw new BookNotFoundError(id);
  }
  return c.json({ id: "1", title: "こころ", priceYen: 500 }, 200);
});

app.notFound((c) =>
  problemResponse(c, {
    type: "about:blank",
    title: "Not Found",
    status: 404,
    detail: "指定されたリソースは存在しません。",
  }),
);

// Failure Handling: 境界で1回だけログ記録し、クライアントへは安全な Problem Details のみ返す
app.onError((err, c) => {
  if (err instanceof BookNotFoundError) {
    return problemResponse(c, {
      type: "https://example.com/problems/book-not-found",
      title: "Book Not Found",
      status: 404,
      detail: "指定された書籍は見つかりませんでした。",
    });
  }

  console.error("[UNHANDLED]", err); // 運用ログへ1回だけ記録
  return problemResponse(c, {
    type: "about:blank",
    title: "Internal Server Error",
    status: 500,
    detail: "処理中に予期しないエラーが発生しました。時間をおいて再試行してください。",
  });
});

// 【使い方】404 と 500（内部パスが漏れないこと）を確認
async function demo(): Promise<void> {
  const r404 = await app.request("/books/999");
  console.log("準拠404:", r404.status, r404.headers.get("content-type"), await r404.text());
  // 出力: 準拠404: 404 application/problem+json {"type":"https://example.com/problems/book-not-found","title":"Book Not Found","status":404,"detail":"指定された書籍は見つかりませんでした。"}

  const r500 = await app.request("/books/boom");
  console.log("準拠500:", r500.status, await r500.text());
  // 出力: 準拠500: 500 {"type":"about:blank","title":"Internal Server Error","status":500,"detail":"処理中に予期しないエラーが発生しました。時間をおいて再試行してください。"}
}

demo();
```

---

### 題材2：上限付きページネーションと決定的ソート（一覧 API）

**やりたいこと**: データが増えてもメモリ枯渇せず、ページ跨ぎで漏れ・重複が起きない一覧 API を提供する。

| 観点 | ① 基礎編 | ② 発展編 | ③ `dev-standards` 準拠（`web-api.md`・`standard.md`） |
|---|---|---|---|
| 件数制限 | 全件返す（10万件で落ちる） | `limit` を受け取るが上限なし（`limit=999999` で枯渇） | **サーバー側で `MAX_PAGE_SIZE` を強制し、上限超過は `400` で拒否**（`Bounded and Paginated Collections`・`Reject, never repair`） |
| 並び順 | 指定なし | `createdAt` のみ（同時刻で順番が揺れる） | **決定的全順序（例：`createdAt DESC, id DESC`）** でページ間の漏れ・重複を防ぐ |

#### ① 基礎編（全件そのまま返す）

```ts
import { Hono } from "hono";
import type { Context } from "hono";

const allBooks: { id: number; title: string }[] = [
  { id: 1, title: "坊っちゃん" },
  { id: 2, title: "こころ" },
  { id: 3, title: "三四郎" },
];
const app: Hono = new Hono();
app.get("/books", function (c: Context): Response {
  return c.json({ items: allBooks }, 200);
});

async function demo(): Promise<void> {
  const res: Response = await app.request("/books");
  console.log("基礎:", res.status, await res.text());
  // 出力: 基礎: 200 {"items":[{"id":1,"title":"坊っちゃん"},{"id":2,"title":"こころ"},{"id":3,"title":"三四郎"}]}
}
demo();
```

#### ② 発展編（`limit` を受け取るが上限チェックや決定的ソートが甘い）

```ts
import { Hono } from "hono";

const allBooks = [
  { id: 1, title: "坊っちゃん" },
  { id: 2, title: "こころ" },
  { id: 3, title: "三四郎" },
];
const app = new Hono();
app.get("/books", (c) => {
  const limit = Number(c.req.query("limit") ?? "20"); // 999999 や NaN がそのまま通る
  return c.json({ items: allBooks.slice(0, limit) });
});

async function demo(): Promise<void> {
  const res = await app.request("/books?limit=2");
  console.log("発展:", res.status, await res.text());
  // 出力: 発展: 200 {"items":[{"id":1,"title":"坊っちゃん"},{"id":2,"title":"こころ"}]}
}
demo();
```

#### ③ `dev-standards` 準拠

```ts
import { Hono } from "hono";
import { z } from "zod";

// Named Constants: ページ上限は名前付き定数で管理
const DEFAULT_PAGE_SIZE = 20;
const MAX_PAGE_SIZE = 100;

const pageQuerySchema = z.object({
  page: z.coerce.number().int().min(1).default(1),
  pageSize: z.coerce
    .number()
    .int()
    .min(1)
    .max(MAX_PAGE_SIZE, `pageSize は ${MAX_PAGE_SIZE} 以下で指定してください。`)
    .default(DEFAULT_PAGE_SIZE),
});

interface BookRow {
  readonly id: number;
  readonly title: string;
  readonly createdAt: string;
}

const stored: readonly BookRow[] = [
  { id: 1, title: "坊っちゃん", createdAt: "2026-04-01T00:00:00Z" },
  { id: 2, title: "こころ", createdAt: "2026-04-01T00:00:00Z" }, // 同時刻でも id で一意に決まる
  { id: 3, title: "三四郎", createdAt: "2026-04-02T00:00:00Z" },
];

const app = new Hono();

app.get("/books", (c) => {
  const parsed = pageQuerySchema.safeParse({
    page: c.req.query("page"),
    pageSize: c.req.query("pageSize"),
  });

  // External Input (Reject, never repair): 上限超過を黙って丸めず 400 で拒否する
  if (!parsed.success) {
    return c.json(
      {
        type: "about:blank",
        title: "Bad Request",
        status: 400,
        detail: parsed.error.issues.map((i) => i.message).join(" / "),
      },
      400,
      { "Content-Type": "application/problem+json" },
    );
  }

  const { page, pageSize } = parsed.data;
  // Bounded and Paginated Collections: 決定的全順序（createdAt DESC, id DESC）
  const sorted = stored.toSorted((a, b) =>
    b.createdAt.localeCompare(a.createdAt) || b.id - a.id,
  );
  const offset = (page - 1) * pageSize;
  const items = sorted.slice(offset, offset + pageSize);

  return c.json({ items, page, pageSize, totalCount: sorted.length }, 200);
});

// 【使い方】正常ページ取得と上限超過拒否を確認
async function demo(): Promise<void> {
  const ok = await app.request("/books?page=1&pageSize=2");
  console.log("準拠OK:", ok.status, await ok.text());
  // 出力: 準拠OK: 200 {"items":[{"id":3,"title":"三四郎","createdAt":"2026-04-02T00:00:00Z"},{"id":2,"title":"こころ","createdAt":"2026-04-01T00:00:00Z"}],"page":1,"pageSize":2,"totalCount":3}

  const tooBig = await app.request("/books?pageSize=500");
  console.log("準拠NG(上限超過):", tooBig.status, await tooBig.text());
  // 出力: 準拠NG(上限超過): 400 {"type":"about:blank","title":"Bad Request","status":400,"detail":"pageSize は 100 以下で指定してください。"}
}

demo();
```

---

### 題材3：リクエストサイズ上限・ヘッダー認証・オブジェクト単位認可

**やりたいこと**: ユーザーごとのメモを安全に取得する（巨大ボディ拒否・URL トークン拒否・他人のメモへのアクセス拒否）。

| 観点 | ① 基礎編 | ② 発展編 | ③ `dev-standards` 準拠（`web-api.md`・`security.md`） |
|---|---|---|---|
| ボディ上限 | なし | なし | **`bodyLimit({ maxSize })` でメモリ展開前に上限超過を `413` で遮断** |
| トークンの受け渡し | `?token=...` も受け入れがち | `Authorization` ヘッダー | **URL クエリの資格情報を明示拒否**し、`Authorization` ヘッダーのみ受け付ける |
| 認可チェック | ログイン済みかだけ確認（他人の ID を指定すれば見えてしまう） | 同左になりがち | **信頼できるサーバー境界でレコードごとの所有者一致（`note.ownerId === userId`）を毎回検証**（`Authorization on Every Access`） |

#### ① 基礎編（URL トークン・所有者チェックなし）

```ts
import { Hono } from "hono";
import type { Context } from "hono";

const notes: Record<string, { ownerId: string; text: string }> = {
  "1": { ownerId: "user-A", text: "Aさんの秘密メモ" },
};
const app: Hono = new Hono();
app.get("/notes/:id", function (c: Context): Response {
  // NG要素: URL に token を許している上、所有者確認をしていない
  const token: string | undefined = c.req.query("token");
  if (token === undefined) return c.json({ error: "unauthorized" }, 401);
  return c.json(notes[c.req.param("id")], 200);
});

async function demo(): Promise<void> {
  const res: Response = await app.request("/notes/1?token=user-B");
  console.log("基礎(他人のメモが見えてしまう):", res.status, await res.text());
  // 出力: 基礎(他人のメモが見えてしまう): 200 {"ownerId":"user-A","text":"Aさんの秘密メモ"}
}
demo();
```

#### ② 発展編（ヘッダー認証にしたが、所有者チェックやボディ上限が抜けている）

```ts
import { Hono } from "hono";

const notes: Record<string, { ownerId: string; text: string }> = {
  "1": { ownerId: "user-A", text: "Aさんの秘密メモ" },
};
const app = new Hono<{ Variables: { userId: string } }>();
app.use("/notes/*", async (c, next) => {
  const auth = c.req.header("Authorization");
  if (!auth?.startsWith("Bearer ")) return c.json({ error: "unauthorized" }, 401);
  c.set("userId", auth.slice("Bearer ".length));
  await next();
});
app.get("/notes/:id", (c) => c.json(notes[c.req.param("id")])); // 所有者検証漏れ

async function demo(): Promise<void> {
  const res = await app.request("/notes/1", { headers: { Authorization: "Bearer user-B" } });
  console.log("発展(ログイン済みだが他人のメモが見える):", res.status, await res.text());
  // 出力: 発展(ログイン済みだが他人のメモが見える): 200 {"ownerId":"user-A","text":"Aさんの秘密メモ"}
}
demo();
```

#### ③ `dev-standards` 準拠

```ts
import { Hono } from "hono";
import { bodyLimit } from "hono/body-limit";

const MAX_BODY_BYTES = 16 * 1024; // 16 KiB 上限

interface NoteRecord {
  readonly id: string;
  readonly ownerId: string;
  readonly text: string;
}

const notes = new Map<string, NoteRecord>([
  ["1", { id: "1", ownerId: "user-A", text: "Aさんの秘密メモ" }],
]);

const app = new Hono<{ Variables: { userId: string } }>();

// web-api.md (Request Size and Rate Limits): ボディサイズ上限を入口で強制
app.use(
  "*",
  bodyLimit({
    maxSize: MAX_BODY_BYTES,
    onError: (c) =>
      c.json(
        { type: "about:blank", title: "Payload Too Large", status: 413, detail: "リクエスト本文が大きすぎます。" },
        413,
        { "Content-Type": "application/problem+json" },
      ),
  }),
);

// security.md / web-api.md: URL クエリの資格情報を拒否し、Authorization ヘッダーのみ受け付ける
app.use("/notes/*", async (c, next) => {
  if (c.req.query("token") !== undefined || c.req.query("apiKey") !== undefined) {
    return c.json(
      { type: "about:blank", title: "Bad Request", status: 400, detail: "資格情報は URL ではなく Authorization ヘッダーで送信してください。" },
      400,
      { "Content-Type": "application/problem+json" },
    );
  }

  const auth = c.req.header("Authorization");
  if (!auth?.startsWith("Bearer ")) {
    return c.json(
      { type: "about:blank", title: "Unauthorized", status: 401, detail: "認証が必要です。" },
      401,
      { "Content-Type": "application/problem+json" },
    );
  }

  c.set("userId", auth.slice("Bearer ".length));
  await next();
});

// security.md (Authorization on Every Access): レコードごとの所有者一致を必ず検証する
app.get("/notes/:id", (c) => {
  const note = notes.get(c.req.param("id"));
  if (!note) {
    return c.json({ type: "about:blank", title: "Not Found", status: 404, detail: "メモが見つかりません。" }, 404, {
      "Content-Type": "application/problem+json",
    });
  }

  if (note.ownerId !== c.get("userId")) {
    return c.json({ type: "about:blank", title: "Forbidden", status: 403, detail: "このメモへアクセスする権限がありません。" }, 403, {
      "Content-Type": "application/problem+json",
    });
  }

  return c.json({ id: note.id, text: note.text }, 200);
});

// 【使い方】URL トークン拒否(400)・他人アクセス拒否(403)・本人アクセス許可(200)を確認
async function demo(): Promise<void> {
  const r400 = await app.request("/notes/1?token=user-A");
  console.log("URLトークン拒否:", r400.status);
  // 出力: URLトークン拒否: 400

  const r403 = await app.request("/notes/1", { headers: { Authorization: "Bearer user-B" } });
  console.log("他人アクセス拒否:", r403.status);
  // 出力: 他人アクセス拒否: 403

  const r200 = await app.request("/notes/1", { headers: { Authorization: "Bearer user-A" } });
  console.log("本人アクセス許可:", r200.status, await r200.text());
  // 出力: 本人アクセス許可: 200 {"id":"1","text":"Aさんの秘密メモ"}
}

demo();
```

---

## 第2部 `dev-standards` 共有ルール → Hono の書き方 逆引き表

| ルール（出典：v5.0.1） | 守るもの | やりがちな書き方（NG） | `dev-standards` 準拠（OK） |
|---|---|---|---|
| **Uniform Error Format & Status** (`web-api.md`) | クライアントが機械的にエラー処理できる | `200 OK` に `{ ok: false }` を包む／ルートごとに形式が違う | RFC 9457 Problem Details（`application/problem+json`）＋適切な `4xx`/`5xx` |
| **Bounded & Paginated Collections** (`web-api.md`) | 大量件数での枯渇・ページ重複防止 | 無制限 `SELECT *`、`limit` 上限なし | サーバー側 `MAX_PAGE_SIZE` 強制＋決定的全順序ソート |
| **Request Size & Rate Limits** (`web-api.md`) | 巨大ボディや連打によるサービス停止防止 | 上限なしで `c.req.json()` | `bodyLimit` ミドルウェア＋レート制限（`429` + `Retry-After`） |
| **Transport & Credentials** (`web-api.md`・`security.md`) | URL ログからのトークン漏えい防止 | `?apiKey=...` を受け入れる | HTTPS 前提・`Authorization` ヘッダーのみ・URL 資格情報は拒否 |
| **Authorization on Every Access** (`security.md`) | 他人データ参照（IDOR）防止 | 認証済みチェックだけで ID 指定取得 | 毎リクエストで `record.ownerId === callerUserId` をサーバー側検証 |
| **External Input** (`standard.md`) | 不正入力の侵入防止 | `await c.req.json() as Body` | 入口で Zod 検証し、不正値は丸めず `400` で拒否 |
| **Values Never Become Code** (`standard.md`・`db.md`) | SQL インジェクション防止 | SQL 文字列へクエリ値を連結 | `.prepare("... ?").bind(value)` のパラメータ化クエリ |
| **Failure Handling** (`standard.md`) | 内部情報漏えい・二重ログ防止 | `c.json({ error: err.stack }, 500)` | `app.onError` で1回ログ記録し、クライアントへは安全な案内文のみ |

---

## 第3部 プロジェクト構成と運用チェック基盤の早見表

```text
my-hono-api/
├── package.json
├── tsconfig.json        # strict: true / noUncheckedIndexedAccess: true
├── src/
│   ├── index.ts         # エントリーポイント（app.route と共通 onError / bodyLimit の束ね）
│   ├── books/           # ← 機能単位（routes.ts・schema.ts・repository.ts・policy.ts）
│   ├── notes/           # ← 機能単位
│   └── shared/          # ← 横断基盤（problemDetails.ts・authMiddleware.ts・db.ts）
└── tests/
    └── books/
        └── routes.test.ts  # app.request() を使った統合テスト（ポート起動不要で高速）
```
