# ログ出力ポリシ

log4cxx を利用してログを出力する。

## 出力形式

* Jubatus のログは log4cxx の設定 (起動時のコマンドラインオプション ``--log_config`` で指定された XML ファイル) に従って出力される。
  設定が指定されない場合は標準出力に出力される。
  * サンプルの log4cxx 設定ファイルは $JUBATUS_HOME/share/jubatus/example/log/log4cxx.xml にインストールされている。内容は以下の通り。
  * 設定ファイル中では、${JUBATUS_PROCESS}, ${JUBATUS_HOST}, ${JUBATUS_PORT}, ${JUBATUS_PID} の 4 つがファイル名のパラメタとして利用できる。

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE log4j:configuration SYSTEM "log4j.dtd">
<log4j:configuration xmlns:log4j="http://jakarta.apache.org/log4j/" >

  <appender name="stdout" class="org.apache.log4j.ConsoleAppender">
    <param name="Target" value="System.out" />
    <layout class="org.apache.log4j.PatternLayout">
      <param name="ConversionPattern" value="%d %X{tid} %-5p [%F:%L] %m%n" />
    </layout>
  </appender>

  <appender name="file" class="org.apache.log4j.FileAppender">
    <param name="File" value="${JUBATUS_PROCESS}.${JUBATUS_HOST}_${JUBATUS_PORT}.jubatus.log.${JUBATUS_PID}" />
    <param name="Append" value="true" />
    <layout class="org.apache.log4j.PatternLayout">
      <param name="ConversionPattern" value="%d %X{tid} %-5p [%F:%L] %m%n" />
    </layout>
  </appender>

  <root>
    <priority value="info" />
    <!-- <appender-ref ref="stdout" /> -->
    <appender-ref ref="file" />
  </root>

</log4j:configuration>
```

* ZooKeeper クライアントのログは、起動時のコマンドラインオプション ``-l`` で指定されたディレクトリに、ファイル名 ``[プロセス名].[IP]_[ポート番号].zklog.[pid]`` で出力する。
  ただし、 ``_[IP]_`` と ``_[ポート番号]_`` は、Zookeeper に登録されているものが使用される。

## ログレベル

* LOG(FATAL), LOG(ERROR), LOG(WARN), LOG(INFO), LOG(DEBUG), LOG(TRACE) の 6 レベルがある。
  * INFO レベル未満のログはコンパイル時に取り払われる。ただし、 `--enable-debug` でビルドされた場合は全てのログが出力される。
  * DLOG() は deprecated (google-glog の名残)。LOG(DEBUG) 相当で動作する。
* 出力するログレベルは log4cxx の設定に準じる。

## 出力内容

### FATAL

目的: プロセスがなぜ動いていないのかを確認する。

* 出力箇所(例)
    * プロセスが何かしらの理由で終了するとき (ZK に接続できないので自分から終了する場合など)
* 必ず出力する内容
    * どの終了処理内で終了したか
    * なぜ終了するのか

FATAL ログは出力 = 即 abort となる点に注意。(Jubatus 独自仕様)

### ERROR

目的: システム内で起きているトラブルを確認する。

* 出力箇所(例)
    * サーバが例外を返す場合
* 必ず出力する内容
    * 例外の内容の詳細を出力

### WARNING

目的: トラブル・故障の兆候を確認する。

* 出力箇所(例)
    * 処理に失敗してリトライをするとき
* 必ず出力する内容
    * 接続先、出力先、読み込み先 などの外部情報
    * なぜリトライしなければならないのかの例外詳細情報

### INFO

目的: そのプロセスの（U/A以外の）外部とのやりとりを確認する。

* 出力箇所（例）
    * 起動
        * バージョン
        * 引数（タイムアウト時間、スレッド数、ZooKeeper、インスタンス名 など）
        * モード（スタンドアロン or マルチノード）
        * プロセスID
        * プロセス実行ユーザ
        * **[TBD]** プロセス実行グループ
    * サーバ準備
        * ZKへIPアドレス登録完了（分散環境向け準備完了）
        * TCP (RPCサーバ) listen 完了
        * 設定ロード
        * **[TBD]** (ログの外部出力準備)
    * 準備完了
    * モデルへ対する大きな変更
        * set_config
        * clear
    * 外部ファイルからの読み出し/書き込みの開始と終了
        * save
        * load
    * mixの開始,終了
    * **[TBD]** keeper: ZK のキャッシュ更新情報
    * プロセス終了
        * シグナル受信
        * **[TBD]** その他のケースがあるか?
    * **[TBD]** (将来的には) リクエスト送信元の client を特定する情報 (IP:port 等)
        * 現在は msgpack で抽象化されているので取れない

### DEBUG

* 出力箇所(例)
    * モデルの更新を伴うRPC
        * train, update など
    * ZooKeeper 上のファイル操作
        * create
        * remove
    * 他プロセスへのrpc通信
        * keeper からの server へのリクエスト
        * mix
        * graph エンジン内のレプリカ作成
