**このブログは工事中です**

# GitHub Pagesに関するメモ

+ Prose.ioを使わなくても、画像の挿入くらいならなんとかなるかも？
+ `_config.yml`でpermalinkの設定を変更すると、過去のpostのアドレスも変わるので注意
+ ローカルで挙動確認するときのコマンド：
  ```
  bundle exec jekyll serve --baseurl "" -w
  ```  
  + `_config.yml`の`baseurl`は本番用の値になっているので、ローカルでは空にする必要がある
  + `-w`をつけておくと、内容を更新する度に自動でプレビューへ反映されるらしい
+ GAの設定：`_config.yml`へ`google_analytics: UA-xxx`を追加 

