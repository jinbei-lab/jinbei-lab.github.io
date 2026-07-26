# 開発者サイト（複数アプリ共用）

GitHub Pages のユーザーサイト（`<ユーザー名>.github.io`）としてそのまま公開できる構成。
アプリが増えてもこのリポジトリ1つで回せるようにしてある。

```
/                       ← ドメイン直下
├── index.html          開発者トップ（アプリ一覧）
├── app-ads.txt         ★全アプリ共通。ドメイン直下でなければ機能しない
└── routinezero/
    ├── index.html      アプリ紹介ページ（Play掲載情報の「ウェブサイト」に指定）
    ├── privacy.html    このアプリのプライバシーポリシー
    └── icon.png
```

## なぜドメイン直下に1つでよいのか

`app-ads.txt` は**アプリ単位ではなくドメイン単位**の仕組み。
Playの掲載情報に書いたウェブサイトのドメインを辿って `https://<ドメイン>/app-ads.txt` を読みに来る。
AdMobのパブリッシャーID（`pub-3646041959008305`）は全アプリで共通なので、
アプリを何本出しても**この1行のままでよい**。

将来メディエーションで他の広告ネットワークを足したときだけ、行を追加する。

## アプリを追加する手順

1. `routinezero/` を複製して `<新しいアプリID>/` を作る
2. `index.html` と `privacy.html` の内容を新アプリ向けに書き換える
3. トップの `index.html` にあるアプリカードのブロックを複製してリンクを足す
4. Play Console で
   - ウェブサイト → `https://<ドメイン>/<新しいアプリID>/`
   - プライバシーポリシー → `https://<ドメイン>/<新しいアプリID>/privacy.html`

`app-ads.txt` は触らなくてよい。

## 公開手順（GitHub Pages）

```bash
cd store_assets/website
git init -b main
git add .
git commit -m "Add developer site"
gh repo create <ユーザー名>.github.io --public --source=. --push
```

その後 GitHub の Settings → Pages で Branch を `main` / `(root)` に設定。
数分で `https://<ユーザー名>.github.io/` が公開される。

## 独自ドメインに移すとき

Settings → Pages → Custom domain にドメインを設定し、DNSにCNAMEを追加するだけ。
ディレクトリ構成は変えなくてよいが、**Play Console のウェブサイトとプライバシーポリシーのURLを
新ドメインに更新すること**（app-ads.txt の参照先ドメインも変わるため）。

## 公開前に埋めるもの

`【要記入：...】` を検索して、以下を置換する。

- 開発者名または屋号
- 連絡先メールアドレス
- プライバシーポリシーの制定日・最終更新日
