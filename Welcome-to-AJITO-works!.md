# アジトワークスへようこそ
ご覧いただきありがとうございます。  
アジトワークスで仕事をする方の快適な開発体験のために、おすすめ情報を記載していきます。

## おすすめ環境・アプリ
### 物理的環境
* Macbook Pro 14インチ
* 14インチモバイルモニター（PCから給電できるタイプ）

### 基本アプリ
* ターミナルアプリ
  * Hyper
* ブラウザ
  * Chrome
  * Brave
  * Safari
* チャットツール
  * Slack
  * Discord
  * ~Chatwork~
* メモ帳
  * Bear
  * メモ（Apple）
* AI
  * ChatGPT
  * DeepL翻訳

### 開発系ソフト
* エディタ
  * VSCode
* FTPソフト
  * FileZilla
  * Cyberduck
* HTTPクライアント
  * Postman
* DBクライアント
  * IntelliJ製品、DataGrip
* プロトタイピング
  * Figma
  * Adobe XD
* イラストレーション・画像編集
  * Affinity Designer, Affinity Photo


## VSCode拡張機能
## 選定の基準
- フロントエンド界隈で複数取り上げられているもの。
- 概ね1M（100万）以上DLされているもの。
- 過去1年以内に更新されているもの（一部除く）。

※VSCodeに標準搭載された機能がある場合はそちらを使う。
[VS Code - You don't need that extension](https://www.roboleary.net/vscode/2020/08/05/dont-need-extensions.html)
[VS Code: You don’t need that extension part 2](https://www.roboleary.net/2021/11/06/vscode-you-dont-need-that-extension2.html)
### 汎用的
#### Japanese Language Pack for Visual Studio Code
日本語化
#### indent-rainbow
インデントを背景色でわかりやすく
### - [Bookmarks](https://marketplace.visualstudio.com/items?itemName=alefragnani.Bookmarks)
* 4M DL、2024/4更新
* コードの任意の行を記憶しておいて、すぐに開けるようにできる。
* 行のところを右クリック->Add Bookmark
特定のコードに付箋を貼る
#### GitLens
エディタ上にコミットログが表示される
#### Git Graph
Gitツリーを視覚的にみやすく
### - [Error Lens](https://marketplace.visualstudio.com/items?itemName=usernamehw.errorlens)
* 5.7M DL、2024/12更新
* エラーをホバーしなくても、横に表示される。
* ちょっと目がチカチカする気も。
エラーをハイライトして見やすくしてくれる
#### Material Icon Theme
ファイルビューのアイコンを見やすく
#### Project Manager
#### Trailing Spaces
行末スペースを赤くハイライト
#### GitHub Pull Requests
GitHubのPRやIssueをVSCode上で作成
#### Code Spell Checker
英単語のスペルをチェック
### - [Edit CSV](https://marketplace.visualstudio.com/items?itemName=janisdd.vscode-edit-csv)
* 1.7M DL、2024/12更新
* CSVをエクセルっぽく編集できる高機能な拡張機能。
CSVをエクセルっぽく編集することができる
#### - [Partial Diff](https://marketplace.visualstudio.com/items?itemName=ryu1kn.partial-diff)
* 1M DL、**2021/4更新**
* コードを2回選択して差分を比較できる
差分比較ツール
#### Markdown All in One
Markdownのプレビュー機能など
#### Better Comments
コメントがハイライトされる
#### - [SVG](https://marketplace.visualstudio.com/items?itemName=jock.svg)
* 1.8M DL、2024/6更新
* SVG画像をVSCode上でプレビュー、編集できる高機能な拡張機能。

### フロントエンド
#### Prettier
定番フォーマッター
#### ESLint
定番リンター
#### StyleLint
定番CSSリンター
#### Live Server
さっとサーバーでプレビュー
### - [Import Cost](https://marketplace.visualstudio.com/items?itemName=wix.vscode-import-cost)
* 4.5M DL、**2022/4更新**
* インポートするライブラリの容量を表示してくれる。肥大するバンドルサイズの抑制に。
importするファイルのファイルサイズを表示する
### - [Tailwind CSS Intellisense](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss)
* 8.7M DL、2025/1更新
* 公式が出している。TailwindのClassNameをサジェストしてくれる。
Tailwindのクラス名補完
#### CSS Peek
CSSクラス名やID名でコードを検索できる
#### ES7+ React/Redux/React-Native snippets
JSXとか？
### - [Simple React Snippets](https://marketplace.visualstudio.com/items?itemName=burkeholland.simple-react-snippets)
* 5M DL、2024/4更新
* スニペット（短いアルファベットで頻繁に使うコード出力する）機能
* 例）imr -> `import * as React from 'react';`
* 例）uef -> `useEffect(() => {}, []);`

```
なお、以下の拡張機能なども挙げられていたが、長らく更新されていないため、採用しない。
・ES7 + React/Redux/React-Native snippets
・JavaScript (ES6) code snippets
```
コードスニペット（短い断片）でよく使うコードを追加できる。
例）enf + TABキー -> export const log = () => {}
#### IntelliSense for CSS class names in HTML
すでにワークスペース内で定義しているクラス名を検索してサジェストする機能？
#### Easy Sass
Sassコンパイラ
### - [Pretty TypeScript Errors](https://marketplace.visualstudio.com/items?itemName=yoavbls.pretty-ts-errors)
* 1.3M DL、2024/11更新
* TypeScriptエラーを少し見やすく表示してくれる
TSエラーを見やすく表示してくれる
#### zenkaku
全角スペースを目立たせる
#### axe Accessibility Linter
アクセシビリティを考慮したリンター
#### Image preview
ホバーで画像をサムネ表示

### その他
Emmet記法を使えば短いコマンド + EnterでHTML要素を生成できる
例）ul>li*3 + Enter で👇
```
<ul>
  <li></li>
  <li></li>
  <li></li>
</ul>
```

### 参考サイト
https://webdesign-trends.net/entry/13588
https://docs.emmet.io/cheat-sheet/


