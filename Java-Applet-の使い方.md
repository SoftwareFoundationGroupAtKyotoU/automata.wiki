## Appletの設定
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

## 動かし方
提出された`.class`ファイルを選択することで、テキスト等と同様に内部HTMLとして表示されます。
ただしJavaの例外サイトに追加しなければ動作しません．
https://www.java.com/ja/download/help/java_blocked.xml などを参考にしてください