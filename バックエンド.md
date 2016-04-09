
## 環境構築
環境そのものはVagrantをそのまま流用する前提で。

### Goのインストール
Goは1.5を使う予定ですが、バージョンの切り替えを容易にするためにgvmを使おうと思います。
必要な手順だけ下記から抜き取ってここに書いときます。
- gvmインスコ
    - http://qiita.com/isaoshimizu/items/1a5d51aed98a57a9bcd4
- GOPATH変更
  -  http://blog.mnrtks.jp/posts/2014/02/24/gvm-revel/

### 使うパッケージ
- Echo
  - [github](https://github.com/labstack/echo)
  - [doc](http://labstack.com/echo)
- ORマッパーは[gorm](https://github.com/jinzhu/gorm)でいいかな。
- 後は必要に応じて適宜追加

## 参考資料とか
- http://qiita.com/masahikoofjoyto/items/b2e6c2cad447e48f91ee
- http://qiita.com/isaoshimizu/items/1a5d51aed98a57a9bcd4
- http://www.slideshare.net/hico_horiuchi/ginbindatawebapp
- https://github.com/Shaked/GoVagrant