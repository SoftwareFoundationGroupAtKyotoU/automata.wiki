automata は CGI として、あるいは独立したサーバーとして実行させることができます。

## apt
```
# apt-get install shared-mime-info vim curl zip
```
もしもapacheを使ってCGIとして動作させる場合には `mod_rewrite` が必要です。

## Ruby

```
$ bundle install               # 依存ライブラリをインストール（Gemfile が変更されたらやる）
$ bundle exec rake test        # テスト実行
$ bundle exec rake dummy       # ダミーユーザ追加
$ bundle exec rackup --help    # rackup のヘルプ
$ bundle exec rackup [-p port] [-o host] [-E environment] # サーバ起動(ポート番号 port) (ホスト host) (環境 environment デフォルトで development)
```

## JavaScript

```
$ npm i         # js の依存パッケージをインストール（package.json が変更されたらやる）
$ gulp build    # js ファイルをビルド（js ファイルが変更されたらやる）
```