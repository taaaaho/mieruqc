# mieruqc

iOS アプリ「みえるQC」(品質管理(QC)3級・4級の学習アプリ)の公開情報(サポート・プライバシーポリシー・利用規約)。GitHub Pages(`main` ブランチの `/docs`)で公開する。

- サポート: https://taaaaho.github.io/mieruqc/
- プライバシーポリシー: https://taaaaho.github.io/mieruqc/privacy.html
- 利用規約: https://taaaaho.github.io/mieruqc/terms.html

アプリ本体は `../qc-kentei`。アプリの設定画面はこの3つの URL を開く(`qc-kentei/Mieru/Kit/HelpDesk.swift`)。

## 直すとき

- ページは手書きの HTML(`docs/*.html`)と `docs/style.css`。ビルドは要らない
- App Store の ID が出たら、`docs/index.html` の `APP_STORE_ID` を2か所置き換える(スマートアプリバナーのコメントを外す・`APP_STORE_LINK` の行をボタンにする)
- 3級コースの価格(¥800)や問題数(369問)を変えたら、`docs/index.html` の冒頭と表を直す
- 「QC検定」「品質管理検定」は日本規格協会の登録商標。協会のガイドラインでは Web での説明にも事前の許諾が要る。申請はしないと決めた(2026-12-11)ので、ページには書かない。「品質管理(QC)の3級・4級」と書く(`qc-kentei/app_store_listing.md` 0章)

本アプリは個人が制作した非公式の学習アプリで、試験の実施団体とは関係がなく、その承認や推奨を受けたものではありません。
