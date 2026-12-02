# アプリの種類・構成パターン一覧表

> **見方**:
> - **表1（完成セット一覧）**: **1行＝そのまま1つのアプリが完成する組み合わせ**です。行同士を見比べると、「どの列をどの言語へ差し替えられるか」がそのまま分かります。
> - **表2（言語別の担当列クロス表）**: 各言語・フレームワークが、表1のどの列（役割）に入れる部品かを `○` / `—` で示しています。
> - **表3（Web アプリ3方式の違い）**: 「分離型」「サーバー生成型」「モダン一体型」の違いと現代での使い分けを並べています。
> - **表4（Web 3層アーキテクチャとの対応）**: インフラ視点の「Web 層 / AP 層 / DB 層」が各方式で何を担当するかを整理しています。

---

## 表1：完成するアプリ構成一覧（1行＝1つの完成セット）

| アプリ種類 | 構成パターン | ① 見た目（レイアウト） | ② 画面の動き（クライアント） | ③ サーバー / 本体ロジック | ④ データ保存 | 動き方・特徴 |
|---|---|---|---|---|---|---|
| **Web（分離型）** | **TS 統一（`code-study` 構成）** | HTML + CSS（JSX） | TypeScript + React | TypeScript + Hono（API） | SQL（SQLite / D1） | 画面と API を同じ TS で書くモダン構成 |
| **Web（分離型）** | **React + C# バック** | HTML + CSS（JSX） | TypeScript + React | **C# + ASP.NET Core（API）** | SQL（SQL Server / SQLite） | 上の行の③だけを C# へ差し替えた構成 |
| **Web（分離型）** | **React + PHP バック** | HTML + CSS（JSX） | TypeScript + React | **PHP + Laravel（API）** | SQL（MySQL / PostgreSQL） | 上の行の③だけを PHP へ差し替えた構成 |
| **Web（分離型）** | **React + Python バック** | HTML + CSS（JSX） | TypeScript + React | **Python + FastAPI（API）** | SQL（PostgreSQL / SQLite） | AI・データ処理と相性がよい API 構成 |
| **Web（分離型）** | **React + Java バック** | HTML + CSS（JSX） | TypeScript + React | **Java + Spring Boot（API）** | SQL（PostgreSQL / Oracle） | 大規模企業システムで多い構成 |
| **Web（分離型）** | **React + Go バック** | HTML + CSS（JSX） | TypeScript + React | **Go（net/http / Gin）** | SQL（PostgreSQL / MySQL） | 軽量・高速な API 構成 |
| **Web（分離型）** | **C# フル統一** | HTML + CSS | **C# + Blazor** | **C# + ASP.NET Core（API）** | SQL（SQL Server / SQLite） | JS/TS を使わず②③とも C# で統一する構成 |
| **Web（サーバー生成型）** | **PHP 王道** | HTML + CSS | 不要（小動きだけ JS） | **PHP + Laravel（HTML生成＋処理）** | SQL（MySQL / PostgreSQL） | サーバーが HTML を丸ごと作って返す。API 不要 |
| **Web（サーバー生成型）** | **C# 王道** | HTML + CSS | 不要（小動きだけ JS） | **C# + ASP.NET Core（Razor / MVC）** | SQL（SQL Server / SQLite） | PHP 王道の③を C# へ差し替えた構成 |
| **Web（サーバー生成型）** | **Ruby 王道** | HTML + CSS | 不要（小動きだけ JS） | **Ruby + Ruby on Rails** | SQL（PostgreSQL / MySQL） | 画面＋DB を素早く1本で作る構成 |
| **Web（サーバー生成型）** | **Python 王道** | HTML + CSS | 不要（小動きだけ JS） | **Python + Django** | SQL（PostgreSQL / SQLite） | 管理画面込みで1本で作る構成 |
| **Web（一体型）** | **Next.js フルスタック** | HTML + CSS（JSX） | TypeScript + React | TypeScript + Next.js（API・SSR一体） | SQL（PostgreSQL / SQLite） | フロントとサーバーを1プロジェクトに同居させる |
| **Web（静的サイト）** | **紹介ページ・LP** | HTML + CSS | 必要な動きだけ JavaScript | 不要（サーバー処理なし） | 不要 | ファイルを置くだけで公開できる最小構成 |
| **デスクトップ（Win）** | **Windows ネイティブ** | XAML（WPF / WinUI 3） | C#（UI イベント / ViewModel） | C#（ローカル本体ロジック） | JSON / SQLite（SQL） | 1台の PC 内で完結。共有するなら別途 Web API |
| **デスクトップ（両対応）** | **Web 技術ベース** | HTML + CSS（JSX） | TypeScript + React | Rust（Tauri）または Node.js（Electron） | SQLite（SQL） | Win / Mac 両対応。画面は Web 技術で書く |
| **スマホ（iOS 専用）** | **iPhone ネイティブ** | SwiftUI | Swift | Swift（端末内）＋ 必要なら Web API | SQLite / サーバー DB | iPhone / iPad 専用。端末機能フル活用 |
| **スマホ（Android 専用）** | **Android ネイティブ** | Jetpack Compose | Kotlin | Kotlin（端末内）＋ 必要なら Web API | SQLite / サーバー DB | Android 専用。端末機能フル活用 |
| **スマホ（両対応）** | **クロスプラットフォーム** | Flutter / React Native | Dart / TypeScript | 端末内 ＋ 必要なら Web API | SQLite / サーバー DB | 1コードで iOS・Android 両方を作る |
| **ゲーム** | **Unity / Unreal** | Unity / Unreal Engine | C#（Unity） / C++（Unreal） | 端末内 ＋ 必要ならゲームサーバー | ローカルセーブ / DB | 毎秒60回以上描画する専用ループ構造 |
| **CLI / コンソール** | **コマンドツール** | 不要（文字出力のみ） | 不要 | C# / Go / Python / TS / Rust（いずれか1つ） | ファイル / SQLite | 1言語だけで完結。自動化・ツールに最適 |
| **Web API（単体）** | **サーバー専用 API** | 不要（JSON を返すのみ） | 不要 | TS(Hono) / C#(ASP.NET) / PHP / Python / Go（1つ） | SQL（各種 DB） | Web・スマホ・PC すべてから呼ばれる裏方 |
| **常駐・バッチ・ボット** | **定期実行・監視** | 不要（裏で自動実行） | 不要 | C# / Python / TS / PowerShell（いずれか1つ） | DB / Slack 等通知先 | タスクスケジューラや Cron が時刻起動する |
| **組み込み / IoT** | **家電・マイコン制御** | 不要（センサー・LED等） | 不要 | C / C++ / Rust（試作は Python） | 基板メモリ / Web API | 省メモリでハードウェアを直接制御する |

---

## 表2：言語・技術ごとの担当列クロス表（どの役割に入る部品か）

| 言語・技術 | ① 見た目 | ② 画面の動き | ③ サーバー / API | ④ PC・スマホ・CLI本体 | ⑤ DB操作 | ひとこと役割 |
|---|:---:|:---:|:---:|:---:|:---:|---|
| **HTML** | ○ | — | — | — | — | ブラウザ画面の骨組み（見出し・ボタン・入力欄） |
| **CSS** | ○ | — | — | — | — | ブラウザ画面の装飾（色・余白・レイアウト） |
| **JavaScript** | — | ○ | ○（Node.js） | ○（CLI/Electron） | — | ブラウザが直接動かせる唯一の言語 |
| **TypeScript** | — | ○ | ○（Hono等） | ○（CLI/RN） | — | JS に型チェックを足した言語（フロントもバックも書ける） |
| **React** | ○（JSX） | ○ | — | ○（RN/Tauri画面） | — | 状態変化に合わせて画面を自動再描画する UI ライブラリ |
| **Hono** | — | — | ○ | — | — | TS で書く軽量 Web API フレームワーク |
| **C#** | — | ○（Blazor） | ○（ASP.NET） | ○（WPF/CLI/Unity） | — | Win アプリ・Web API・ゲームまで広く作れる万能言語 |
| **XAML（WPF）** | ○ | — | — | — | — | Windows デスクトップ画面のレイアウト定義（Web の HTML 相当） |
| **ASP.NET Core** | ○（Razor） | — | ○ | — | — | C# の Web API / サーバー生成 Web フレームワーク |
| **Blazor** | ○ | ○ | — | — | — | C# でブラウザ画面の動きを書くフレームワーク |
| **PHP（Laravel）** | ○（Blade） | — | ○ | — | — | Web サーバー特化。HTML 生成も API も1本で作れる |
| **Python（FastAPI / Django）** | ○（Django） | — | ○ | ○（CLI/AI/バッチ） | — | Web API・AI・自動化スクリプトに強い |
| **Java（Spring Boot）** | — | — | ○ | ○（大規模業務） | — | 銀行・基幹系など大規模 Web サーバーの定番 |
| **Go** | — | — | ○ | ○（CLI/基盤） | — | 高速・単体バイナリ配布が強い API / CLI 言語 |
| **Ruby（Rails）** | ○（ERB） | — | ○ | — | — | 画面＋DB の Web アプリを素早く作る定番 |
| **Swift（SwiftUI）** | ○ | ○ | — | ○（iOS/Mac） | — | Apple 製品（iPhone / Mac）専用 |
| **Kotlin（Compose）** | ○ | ○ | ○ | ○（Android） | — | Android アプリの標準言語 |
| **Dart（Flutter）** | ○ | ○ | — | ○（iOS/Android） | — | 1コードで両スマホ画面を描く専用言語 |
| **Rust** | — | — | ○ | ○（CLI/Tauri/組込） | — | 超高速・メモリ安全なシステム・基盤言語 |
| **C / C++** | — | — | — | ○（ゲーム/OS/組込） | — | ハードウェアやゲームエンジンを直接動かす低層言語 |
| **SQL** | — | — | — | — | ○ | データベースへの保存・検索・更新・削除専用言語 |

---

## 表3：Web アプリの3方式の違い（分離型・サーバー生成型・モダン一体型）

| 比較項目 | ① 分離型（フロント＋API） | ② サーバー生成型 | ③ モダン一体型 |
|---|---|---|---|
| **代表的な組み合わせ** | `React` ＋ `Hono` / `ASP.NET Core` / `FastAPI` / `Laravel API` | `PHP (Laravel)` / `C# (ASP.NET MVC・Razor)` / `Rails` / `Django` | `TypeScript + React + Next.js`（Remix 等） |
| **サーバーが返すもの** | データだけの **JSON** | 完成した **HTML** | 初回は **HTML**、操作時は **JSON / データ** |
| **画面を組み立てる場所** | ブラウザ側（React 等） | サーバー側 | 初回はサーバー、操作時はブラウザ |
| **画面の切り替わり** | ページ再読み込みなしで一部だけサクッと変わる | 操作のたびにページ全体を読み込み直す | 初回表示が速く、操作時もサクッと変わる |
| **スマホアプリ等への流用** | 同じ JSON API をそのまま使い回せる | HTML を返すため流用しづらい | API ルートを併用すれば流用可能 |
| **構成のシンプルさ** | フロントと API の2つを管理する | 1アプリ・1言語で完結しシンプル | 1リポジトリだが、サーバー／ブラウザ境界の理解が必要 |
| **現代での立ち位置** | **現代の王道（潰しが効き最もおすすめ）** | 社内管理画面・少人数開発で現役 | 公開 Web サービス・SEO 重視サイトで人気 |

---

## 表4：Web 3層アーキテクチャ（インフラ視点）との対応

「Web 3層」はサーバー側を **Web 層・AP 層・DB 層** の3段に分けるインフラ構成の呼び方であり、分離型でもサーバー生成型でも同じ3層構成を取れます。

| 方式 | ① Web 層（Nginx / Cloudflare / IIS 等） | ② AP 層（アプリサーバー） | ③ DB 層（DB サーバー） |
|---|---|---|---|
| **サーバー生成型** | HTTPS 受付、画像・CSS 配信、AP 層への振り分け | PHP / ASP.NET MVC 等が DB を読み **HTML を生成** | MySQL / PostgreSQL / SQL Server 等で保存・検索 |
| **分離型（フロント＋API）** | HTTPS 受付、**React の静的ファイル（HTML/CSS/JS）配信**、`/api` を AP 層へ振り分け | Hono / ASP.NET Core API 等が DB を読み **JSON を返す** | Cloudflare D1 / PostgreSQL / SQL Server 等で保存・検索 |
| **モダン一体型（Next.js 等）** | HTTPS 受付、静的アセット配信、Next.js サーバーへ振り分け | Next.js が初回 HTML 生成と API 処理の両方を実行 | PostgreSQL / SQLite 等で保存・検索 |

