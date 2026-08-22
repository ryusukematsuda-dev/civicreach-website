# CivicReach Website

Cloudflare Pagesにそのまま配置できる静的サイトの初期版です。

## ファイル
- `index.html`：トップページ本体
- `styles.css`：デザイン
- `script.js`：スマホメニュー等
- `README.md`：この説明

## GitHubへアップロード
1. GitHubで新しいRepositoryを作成
2. Repository名は `civicreach-website` などでOK
3. このフォルダ内の4ファイルをアップロード
4. Commit changes

## Cloudflare Pagesへ接続
1. Cloudflare Dashboardを開く
2. Workers & Pages
3. Create
4. Pages
5. Connect to Git
6. GitHubの `civicreach-website` を選択
7. Framework preset は None
8. Build command は空欄
9. Build output directory は `/`
10. Deploy

## 公開前に必ず直す箇所
- 会社所在地
- 代表者名
- 設立日
- 正式な事業内容
- お問い合わせフォーム
- プライバシーポリシー
- 必要に応じて特定商取引法・利用規約
- 実績、料金、提携先表示

## お問い合わせ
現状はデモ表示です。
GoogleフォームのURLが決まれば、ボタンを直接フォームへリンクできます。
Cloudflare Workersを使えば、サイト内フォームとして送信する構成にも変更できます。
