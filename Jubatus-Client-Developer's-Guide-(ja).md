# サポートに必要な情報

以下の情報・プログラムを提供できている事をもってサポートするものとする。

- クライアント生成プログラム
  - jubatus/jubatus/jenerator
  - 各クライアント言語に対応するコード生成部のコード(xxx.ml)

- クライアントライブラリの雛形
  - jubatus/jubatus-xxx-client
  - generate.sh でライブラリ生成、各言語用にパッケージングで切ると良い
  - 各言語用のテストが書かれていること

- 配布用のパッケージ
  - 各言語用のパッケージ公開サイトに公開されていること
  - 例えばrubyならruby-gems、pythonならpipなど

- クライアントプログラムの雛形
  - jubatus/jubatus-xxx-skeleton
  - クライアントライブラリを利用してプログラムを作成する場合の雛形となるサンプル・アプリケーション

- インストール方法のドキュメント
  - http://jubat.us/en/quickstart.html#install-jubatus-client-libraries

- RPCエラーハンドリングのドキュメント
  - http://jubat.us/en/faq_rpc_err_workaround.html
  - 各言語向けのmsgpack-rpcクライアントの動作を調べ、以下のエラーが起こった時にどのような振る舞いになるかとその対処方法について記述する
    - 該当するメソッドがなかった時の振る舞い
    - 渡された引数の型が間違っていた時の振る舞い
    - トランスポート層でのエラー時の振る舞い
    - タイムアウト時の振る舞い
    - リトライの上限回数がある場合のサンプルコード
    - コネクションを閉じるための方法

- クライアントと本体とのバージョンの整合性を記載
  - wikiページに記載
  - https://github.com/jubatus/jubatus/wiki/Client-Compatibility-and-Documentation