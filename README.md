# 404-NotFound Wiki

Minecraft Java Edition 1.21.4 向け 404-NotFound クライアントのWikiです。

## GitHub Pages

GitHub Pagesの設定で **Deploy from a branch** を選び、Branchを **main**、Folderを **/(root)** にしてください。独自の .github/workflows ファイルやカスタムビルド手順は追加していません。ブランチ公開を設定すると、GitHub Pages側の管理されたデプロイ処理で公開されます。

設定後のURL: https://7rn5.github.io/404-wiki/

## データと表示プログラムの分離

- index.html: ページの外枠
- assets/app.js: JSONとMarkdownを読み込む共通表示プログラム
- assets/style.css: 共通コンポーネントとレスポンシブ表示
- data/current.json: 現在使うサイト・テーマのフォルダを指定
- data/sites/<site-folder>/: Markdown本文、ページ一覧、ナビゲーション
- data/themes/<theme-folder>/: 色・サイズ・ページレイアウト

### データフォルダを切り替える

data/current.jsonのsiteとthemeの値を変更します。たとえばthemeをthemes/glassへ変えると別テーマになります。表示コードの変更は不要です。

### ページを追加する

1. data/sites/404/pages/以下へMarkdownファイルを追加
2. pages.jsonにID、タイトル、説明、ファイルパス、layoutを登録
3. navigation.jsonへページIDを追加

Markdown本文はページ単位で保存します。見出し、段落、リスト、引用、表、リンク、画像、コードブロックに対応します。HTMLは実行せず文字としてエスケープします。ページ間リンクはハッシュルート形式を使用します。

### レイアウト

各ページのlayoutにはhome、guide、article、catalog、referenceを指定できます。テーマ側layouts.jsonでページ幅やカード列数を変更できます。
