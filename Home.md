# ツカザキ眼科 ドキュメント
　ページ右側のペインから、「[Google Colaboratory](https://github.com/hiroki-mas-med/classify-image/wiki/Google-Colaboratory)」などの別のページを参照出来ます。

## Gitについて
　機械学習に使うコードをGitHubで管理します。
Git自体の学習は[「Git導入の手引き」](https://github.com/hiroki-mas-med/classify-image/wiki/Git%E5%B0%8E%E5%85%A5%E3%81%AE%E6%89%8B%E5%BC%95%E3%81%8D)を参照してください。

　このリポジトリでは`master`ブランチは[protected branch](https://help.github.com/ja/github/administering-a-repository/configuring-protected-branches)に指定されており、masterに直接コミットしたりセルフマージは出来ないようになっています。
`master`ブランチへのマージにはプルリク提出者以外の最低1人の承認(approve)が必要です。


## Wikiについて
　このページを含め、Wikiの全てのページは右上の`Edit`ボタンから編集出来ます。
編集を行うと、Edit中のページから見える`Page History`に[変更履歴](https://github.com/hiroki-mas-med/classify-image/wiki/_history)が残ります。
自動的にバックアップが取れているため、万一ページの構造を壊してしまっても復旧は可能です。

　このWikiは独立したGitリポジトリになっています。https://github.com/hiroki-mas-med/classify-image.wiki をcloneすることでお好みのエディタで編集できます。
本リポジトリとは異なり、**force-pushが許可されています**。
Wikiの「[変更履歴](https://github.com/hiroki-mas-med/classify-image/wiki/_history)」はコミットログと同等なのでpushによっては[変更履歴](https://github.com/hiroki-mas-med/classify-image/wiki/_history)を破壊します。
強制pushを行いたい場合は[--force-with-leaseを使う](https://qiita.com/wMETAw/items/5f47dcc7cf57af8e449f)などして十分に注意してください。