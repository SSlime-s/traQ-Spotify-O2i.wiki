# 手順
## 0. 手元で試す
`chrome://extensions/` or `edge://extensions` の `パッケージ化されていない拡張機能を読み込む` からローカルでのこのリポジトリを選択  
有効にする (web store から install したものがある場合はそっちは無効にしておく)

## 1. バージョンを上げる
[![SSlime-s/bump-manifest-json - GitHub](https://gh-card.dev/repos/SSlime-s/bump-manifest-json.svg)](https://github.com/SSlime-s/bump-manifest-json)  
の `manifest-bump` を使うなどして `manifest.json` のバージョンを上げて bump のコミットを打つ  
そしたら `git tag` でタグを打って `git push && git push --tags` とかで push

## 2. GitHub で release を打つ
さっき打った tag から `create releasse` を押して Release を作成  
この際 `auto generate release` を押すと ChangeLog への URL を作ってくれる  
PR 駆動じゃないので中身は自分で書く

## 3. Chrome Web Store に上げる
https://chrome.google.com/webstore/devconsole/  
からデベロッパーツールを開いて、当該アプリを選択  
左のタブから `パッケージ` を選択して `新しいパッケージをアップロード` から release で生成された zip file をアップロードする  
その後下書きとして保存したあとに審査に送信すれば、あとは審査を待つだけ