# ドキュメント

## Ruby

http://www.rubydoc.info/github/SoftwareFoundationGroupAtKyotoU/automata/master

# 環境設定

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

# 提出処理の設定
`/config/master.yml`の`check:`エントリで設定します。
`check:`直下の`default:`エントリで個別の設定のない課題のデフォルト値を指定します。
各課題に対して別の設定を与えたい場合は、`default:`と同じレベルに`scheme.yml`で設定した課題idのエントリを追加してください。
課題別の設定とデフォルトの設定は**浅い**マージが行われます。
```
check:
  default:
    ignore:
      - \.o$
    test:
      run: echo
      input: solved.in
  report1:
    test:
      run: pwd
```
上記の設定があった場合、report1に使用される設定は以下のようになります。
```
ignore:
  - \.o$
test:
  run: pwd
```
`test:`以下がreport1の設定で置き換わって`input:`が消えることに気をつけてください。

## 自動ビルドの設定
提出処理設定の`build:`エントリでビルドの設定を行います。
```
check:
  default:
    build:
      command:
        - build.sh
      file_location:
        - location: default
```
上記のような設定があった場合、以下のようにサーバーで処理が行われます。（ビルド用の作業ディレクトリを`tmp`とします）

1. 提出されて展開されたファイルをすべて`tmp/src`以下にコピーする。
2. `/build/default`以下のファイルを`tmp`以下にコピーする。（`check.default.build.file_location`で指定したディレクトリからコピーされます）
3. `build.sh`コマンドが実行されます。（`check.default.build.command`で指定したコマンドが上から順番に実行されます）

### システム側で用意するビルド用ファイルの詳細設定
`file_location`以下の設定では、解いた問題によってコピー元に使用するディレクトリを変更することが可能です。
```
- location: base
- exercise:
  - Ex1
  location: ex1
- exercise:
  - Ex1
  - Ex2
  location: ex1-2
```
上記のような設定をすると、Ex1と2を解いていれば`base,ex1,ex1-2`ディレクトリのファイルがビルド用ディレクトリにコピーされます。Ex4だけを解いていれば`base`ディレクトリのみが使われます。
コピーは上から順に行われるので、例えばEx1だけを解いていて`base/hoge.txt`と`ex1/hoge.txt`があればビルド用ディレクトリに残るのは`ex1/hoge.txt`からコピーされたファイルだけになります。

## 自動テストの設定
提出処理設定の`test:`エントリで設定を行います。
```
check:
  default:
    test:
      sandbox: "http://sandbox.example.com/tester.cgi"
      files:
        - test.sh
        - solved.txt
      run: ./test.sh
      input: solved.txt
      output: :argument
```
上記のような設定があった場合、以下のような処理が行われます。（自動ビルド時に使用された作業ディレクトリを`tmp`とします）

1. 提出時にチェックされた回答済みの問題の一覧が`solved.txt`に出力されます。（`check.default.test.input`で指定したファイルに出力されます）
1. `http://sandbox.example.com/tester.cgi`にテストに必要なファイルと実行するコマンドが送られます。（`check.default.test.sandbox`で指定したURLが使用されます）
  1. `tester.cgi`にアップロードされるファイルは`check.default.test.files`で指定します。この例の場合は`tmp`以下の`test.sh`と`solved.txt`がアップロードされます。
  1. `tester.cgi`で実行されるテストコマンドは`check.default.test.run`で指定します。

### `check.default.test.output`について
この設定は`tester.cgi`で実行されるテストコマンドの出力先ファイルの指定に用いられます。具体的にはこのファイル名のファイルを生成した後に、テストコマンドの実行引数としてこのファイル名が渡ります。

`:argument`を指定するとランダムなファイル名が使用されます。

## Java Appletの使い方

### Appletの設定
実行に必要なライブラリとappletの表示サイズの指定のみで、いずれも必須項目ではないです。
ライブラリは、`/public/jar`以下に置いてください。
```
check:
  default:
    applet:
      java_library: ["objectdrawV1.1.2.jar"]
      width: 800
      height: 400
```

### 動かし方
提出された`.class`ファイルを選択することで、テキスト等と同様に内部HTMLとして表示されます。
ただしJavaの例外サイトに追加しなければ動作しません．
https://www.java.com/ja/download/help/java_blocked.xmlなどを参考にしてください