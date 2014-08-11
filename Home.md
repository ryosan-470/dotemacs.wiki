# Welcome to jtwp470's dotemacs repository!!
This pages explains you about some elisp which contains my dotemacs(.emacs.d) repository. I can write Japanese well but don't do English. I'm sorry that this page is written by Japanese language.

気を取り直して日本語で書きます.

本ページはdotemacsに含まれているelispを紹介・説明するページです.基本的に日本語で書きますので英語圏の方はご容赦を.

あと私elispｶｹﾅｲヨ~

## ブランチ
Gitを使っているためいっぱいブランチを切ります.この中でも各ブランチの役割とそのブランチに関する説明,命名規則などを載せておきルールとして使うことにします.

### master
その名の通り非常に重要.安定に動くことを保証.基本的に次に上げるdevelopmentブランチを定期的に取り込む感じ

### development
開発中のブランチとなる.つまり面白そうな機能などを見つけ次第ここで導入,テストをしよさげならそのままmasterに取り込まれることも.またここから更にブランチを切り分けることもある.

命名規則: dev-[hoge]

### feature
developmentブランチから更に切り分けを行う.

### hotfix
developmentブランチで主に利用するが基本的に緊急のbugfixに利用する.これが存在するときは他のブランチでの作業を停止する