ZooKeeper コネクションと Jubatus プロセスの関係
====================================================

仕様
------------------------------------------------

Jubatus (ZooKeeper C クライアントライブラリ) は、起動時に指定された ZooKeeper サーバ一覧の中からランダムに 1 台を選択し、接続を確立する。

![ZooKeeper Connection](zk_connection.png)

以下のいずれかの条件が満たされた場合に、Jubatus はプロセスダウンする。

- 0.5.x およびそれ以前
  - CONNECTED_STATE 以外のイベントが発生した場合
- 0.6.0 以降
  - CONNECTING_STATE イベントが発生後、タイムアウト時間以内に CONNECTED_STATE イベントが発生しなかった場合
  - EXPIRED_STATE イベントが発生した場合

0.6.0 では、ZooKeeper アンサンブル(冗長化)構成を組んだ場合の Jubatus の可用性を向上させるため、上記の通り仕様を変更した。
MIX 世代遅れ検知時に、学習モデルを他ノードから複製する機能が実装されたことから、NW 分断が発生し、一時的に MIX 対象から外れた場合であっても、自動的な復旧が期待できる。

ZooKeeper セッション状態
--------------------------

![ZooKeeper State Diagram](zk_state_diagram.png)

- CONNECTING_STATE
  - ZooKeeper との TCP 接続断をクライアントが検知した場合に発生する。
    具体的には、ZooKeeper (Leader) がダウンした際のマスタフェイルオーバによるサーバからの切断や、NW 分断によるハートビート失敗など。
- CONNECTED_STATE
  - ZooKeeper との TCP 接続が初回確立された場合。
  - または、ZooKeeper との TCP 接続が途絶した後、セッションタイムアウト以内に接続が回復した場合。
- EXPIRED_SESSION_STATE
  - ZooKeeper との TCP 接続が途絶した後、セッションタイムアウト以降に接続が回復した場合。
    - ZooKeeper との接続が回復するまで、本イベントは発生しないことに注意。
- AUTH_FAILED_STATE
  - ZooKeeper との認証失敗 (Jubatus では発生しない)
- ASSOCIATING_STATE
  - ZooKeeper との TCP 接続確立中。
  - Watcher イベントとしては通知されないが、zoo_state() でこの値が返却されることはありうる。

状態遷移図は [ZooKeeper Wiki](https://wiki.apache.org/hadoop/ZooKeeper/FAQ) より引用・加筆。


ZooKeeper セッションタイムアウト
----------------------------------

ZooKeeper のセッションタイムアウト時間は、接続時のネゴシエーションにより決定される。
必ずしもコマンドラインオプション (--zookeeper_timeout) で指定した値が使用されるわけではない。

* 下限値: サーバ側で設定された tick time の 2 倍
* 上限値: サーバ側で設定された tick time の 20 倍

詳細は [ZooKeeper Programmer's Guide](https://zookeeper.apache.org/doc/r3.4.5/zookeeperProgrammers.html#ch_zkSessions) を参照。