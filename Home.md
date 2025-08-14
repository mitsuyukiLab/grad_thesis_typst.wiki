これは、卒論・修論・博論などの卒業論文をTypstで書くためのフォーマットです。

このテンプレートを使ったPDFファイルの仕上がりは，[GitHub PagesのPDFファイル](https://mit.ynu.jp/grad_thesis_typst/main.pdf)をご確認ください．


## 使用方法

### 0. 執筆のためのPC環境設定

執筆のための環境設定サンプルは[こちら](https://github.com/mitsuyukiLab/grad_thesis_typst/wiki/%E7%92%B0%E5%A2%83%E8%A8%AD%E5%AE%9A)。

### 1. ファイルを準備する

- GitHubアカウントを持っている方は，[トップページ](https://mit.ynu.jp/grad_thesis_typst)から`use this template` で．自分用のレポジトリを生成してください

- GitHubアカウントを持っていない方は，[トップページ](https://mit.ynu.jp/grad_thesis_typst)の `<>Code▼` から `Download ZIP` し，ZIPファイルを解凍して使用してください．

### 2. 編集&コンパイルでpdfを作成する

編集するファイルはmain.typです．

#### コンソールでコンパイルをする場合 (推奨)

以下のコマンドを実行することでファイルの変更時に自動でコンパイルを行ってpdfファイルを生成してくれます。コンパイルが失敗する場合はエラーメッセージが表示されるので、該当の場所を修正しましょう。

```sh
typst watch main.typ main.pdf
```

詳しくは、[公式サイト](https://github.com/typst/typst?tab=readme-ov-file#usage)を参照ください．