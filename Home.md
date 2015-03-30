# ドキュメント

## Ruby

http://www.rubydoc.info/github/SoftwareFoundationGroupAtKyotoU/automata/master

# 環境設定

## Ruby

```
$ bundle install               # 依存ライブラリをインストール（Gemfile が変更されたらやる）
$ bundle exec rake test        # テスト実行
$ bundle exec rake dummy       # ダミーユーザ追加
$ bundle exec rackup [-p port] # サーバ起動(ポート番号 port)
```

## JavaScript

```
$ npm i         # js の依存パッケージをインストール（package.json が変更されたらやる）
$ gulp build    # js ファイルをビルド（js ファイルが変更されたらやる）
```