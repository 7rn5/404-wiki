# 404 NotFound Wiki

404-NotFound の公式Wikiです。Minecraft Java Edition 1.21.4 / Java 21 向けの操作ガイド、設定、モジュール一覧、開発資料を掲載します。

## このWikiの編集方法

このサイトは表示プログラムとWikiデータを分離した静的サイトです。Markdown本文・ページ一覧・表示テーマをデータフォルダから読み込みます。ページを追加・編集するとき、表示プログラムのコードを変更する必要はありません。

- 本文: `data/sites/404/pages/**/*.md`
- ページ一覧・ナビゲーション: `data/sites/404/pages.json` と `data/sites/404/navigation.json`
- 現在のサイト・テーマ: `data/current.json`
- テーマ: `data/themes/<theme-folder>/theme.json` と `layouts.json`
- 表示プログラム: `assets/app.js` と `assets/style.css`

### ページを追加する

1. `data/sites/404/pages/` 以下に Markdown ファイルを追加します。
2. `data/sites/404/pages.json` にページID・タイトル・概要・Markdownファイルのパス・レイアウトを登録します。
3. `data/sites/404/navigation.json` の任意のセクションにページIDを追加します。

Markdownは標準的な見出し・段落・リスト・表・引用・コードブロック・リンクに対応します。内部リンクは `#/ページID` を使用します。

### 見た目を切り替える

`data/current.json` の `theme` を `themes/mono` または `themes/glass` に変更します。色・余白・角丸・カード列数などは各テーマフォルダのJSONにあります。表示ロジックは共通です。

## GitHub Pages

このリポジトリはブランチのルートから公開する構成です。GitHub Pages の設定で `main` ブランチの `/(root)` を公開元に選択してください。GitHub Pages はこのリポジトリの静的ファイルをそのまま配信します。ビルド用の Actions workflow は使用しません。

## ソースとの対応

掲載内容は `7rn5/404` の `main` ブランチ、参照コミット `3cfe8d0cf4cfcc815811dda05c2730f2fdfb17eb` を確認して作成しています。機能の実装状態は、クラス名だけでなく `ModuleManager` の登録と実装コードを基準に記載します。

ソースが更新された場合、Wikiの「ソース確認情報」と該当ページを確認してから内容を更新してください。
