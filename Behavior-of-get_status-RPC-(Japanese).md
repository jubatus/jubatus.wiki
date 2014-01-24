# get_status RPCの振る舞いについて

## 概要

Jubatus 0.4.5をもとに、 get_status RPCの返す値の形式、内容について記述する。

## API
- map\<string, map\<string, string\>\> get_status(string name)
- 引数
 - インスタンス名（実行時引数の--name, -n）
 - ただし、無視されるので空文字列の指定でも現状は動作する
- 返り値
 - 型情報（mapのkey, valueは全部string）
 - key: ホスト名。形式は "127.0.0.1\_9199" (sprintf(value, "%s_%d", ipaddr, port))
 - value: map\<string, string\>: ステータス情報
  - key: ステータス名
  - value: ステータスの値（文字列）

## ステータス情報（key, value）

timeout, threadnum, tmpdir, interval_sec, interval_count, zkはJubatus起動時に指定した引数を返す。
VIRT, RSS, SHRはJubatusプロセスのメモリ情報（ただしページサイズ単位で計測される）。単位はKB。Linux以外のOSでは0が返る。
VERSIONはビルド時に決定されるためインストール後に値が変わることはない。PROGNAMEは基本的にインストール後に変わる可能性はまずないが、プロセス起動時に自身のプロセス名を確認しにいくため、ユーザがプログラム名のファイル名を変化させるとそれに追随して変化する（開発者がオリジナルのサーバを自作した時にも対応できるようにするのがその理由である）。

アルゴリズムによってはstorage等をキーとして利用しているクラス名のような情報を返すものもある。

- **VERSION**
 - Jubatusのバージョン番号の文字列
 - "0.4.5"
- **PROGNAME**
 - "jubaclassifier"や"jubastat"といったJubatusサーバのプログラム名（プロセス名）

- **timeout**
 - PRCサーバの通信タイムアウト秒数
- **threadnum**
 - RPCサーバのRPC処理可能なスレッド数
- **tmpdir**
 - ログ出力ディレクトリ先のパス
- **interval_sec**
 - （分散構成、ZK使用時）のMIXのインターバル[秒]
- **interval_count**
 - （分散構成、ZK使用時）のMIXのインターバルとなるupdate回数[数]

- **is_standalone**
 - 1台で動いているときは "1"、分散構成のZK有り動いているときは "0" を返す
- **update_count**
 - **update**（書き込み、更新）のRPCが実行された回数。updateの度にインクリメントされる
 - src/server/classifier.idl などのIDLに **@update** といった装飾子でどんな操作か指定されている

- **zk**
 - jubatus起動時に指定するZKホスト名、指定しなければ空文字列
 - 192.168.0.10:2181,192.168.0.11:2181 といった形式で複数指定されることもある
- **use_cht**
 - chtを使うとき"1"、使わないとき"0"

- **linear_mixer.count**
 - update_countと同期してインクリメントされるMIXのカウンタ
 - interval_countを超えるとMIXの実行を試みる
 - MIXが実行されると、カウントが0にリセットされる
- **linear_mixer.ticktime**
 - 最後にMIXした時刻の秒数 (1970年1月1日00:00:00 UTCからの経過時間)
 - この時刻からinterval_secを超えると、MIXの実行を試みる
 - MIXが実行されると、その時刻にセットされる

- **VIRT** (virtual size)
 - 1プロセスで有効な仮想メモリサイズ（総量）
- **RSS** (resident size)
 - 1プロセスで利用している物理メモリのサイズ。RESとも言う。
- **SHR** (shared)
 - 他プロセスと共有しているメモリサイズ


## jubaclassifier standaloneでの例(Ruby)

``` ruby
{"192.168.0.10_9199"=>{"PROGNAME"=>"jubaclassifier", "RSS"=>"11636", "SHR"=>"5576", "VERSION"=>"0.4.5", "VIRT"=>"280056", "datadir"=>"/tmp", "interval_count"=>"512", "interval_sec"=>"16", "is_standalone"=>"1", "linear_mixer.count"=>"0", "linear_mixer.ticktime"=>"1375872127", "num_classes"=>"0", "num_features"=>"0", "storage"=>"local_storage", "threadnum"=>"2", "timeout"=>"10", "update_count"=>"0", "use_cht"=>"0", "zk"=>""}}
```

# get_status および get_proxy_status RPCの振る舞いについて (develop)

## 概要

develop ブランチの get_status および get_proxy_status RPC の返す値の形式、内容について記述する。

## API

### get_status

- map\<string, map\<string, string\>\> get_status()
 - 引数
  - なし
 - 返り値
  - 型情報（mapのkey, valueは全部string）
  - key: ホスト名。形式は "127.0.0.1\_9199" (sprintf(value, "%s_%d", ipaddr, port))
  - value: map\<string, string\>: ステータス情報
   - key: ステータス名
   - value: ステータスの値（文字列）

### get_proxy_status

- map\<string, map\<string, string\>\> get_proxy_status()
 - 引数
  - なし
 - 返り値
  - 型情報（mapのkey, valueは全部string）
  - key: ホスト名。形式は "127.0.0.1\_9199" (sprintf(value, "%s_%d", ipaddr, port))
  - value: map\<string, string\>: ステータス情報
   - key: ステータス名
   - value: ステータスの値（文字列）

## ステータス情報（key, value）

### get_status, get_proxy_status 共通

- **VERSION**
 - Jubatusのバージョン番号の文字列
  - ビルド時に決定されるためインストール後に値が変わることはない

- **PROGNAME**
 - "jubaclassifier" や "jubastat_proxy" といった Jubatus サーバのプログラム名（プロセス名）
  - 基本的にインストール後に変わる可能性はないが、プロセス起動時に自身のプロセス名を確認しにいくため、ユーザがプログラム名のファイル名を変化させるとそれに追随して変化する

- **VIRT** (virtual size)
 - 1プロセスで有効な仮想メモリサイズ（総量）
  - 単位はKB
  - Linux以外のOSでは0が返る

- **RSS** (resident size)
 - 1プロセスで利用している物理メモリのサイズ
  - RESとも言う
  - 単位はKB
  - Linux以外のOSでは0が返る

- **SHR** (shared)
 - 他プロセスと共有しているメモリサイズ
  - 単位はKB
  - Linux以外のOSでは0が返る

- **clock_time**
 - サーバープロセスが稼働している稼働OSのシステム時刻
  - エポック秒 (1970年1月1日00:00:00 UTCからの経過時間)
  - 精度は秒

- **start_time**
 - RPCサーバーの起動時刻
  - エポック秒
  - 精度は秒

- **uptime**
 - RPCサーバーの稼働時間
  - 単位は秒

- **pid**
 - プロセスID

- **user**
 - プロセス起動ユーザー名

- **timeout**
 - PRCサーバの通信タイムアウト秒数

- **threadnum**
 - RPCサーバのRPC処理可能なスレッド数

- **loglevel**
 - ログレベル
  - "INFO" や "ERROR" のような文字列

- **logdir**
 - ログ出力先ディレクトリ
  - 起動時引数に指定していない場合(出力なし)の場合は ""(空文字)

- **zookeeper**
 - 引数に指定された ZooKeeper の文字列
  - get_status では分散構成で ZooKeeper 利用時にのみ返却される

- **connected_zookeeper**
 - 実際に接続している ZooKeeper
  - 形式は "127.0.0.1:9199" (sprintf(value, "%s:%d", ipaddr, port)
  - get_status では分散構成で ZooKeeper 利用時にのみ返却される

- **zookeeper** or **zk**
 - 引数に指定された ZooKeeper の文字列
  - get_status では分散構成で ZooKeeper 利用時にのみ返却される

- **zookeeper_timeout**
 - ZooKeeper と Jubatus サーバ間のセッションのタイムアウト時間
  - get_status では分散構成で ZooKeeper 利用時にのみ返却される

- **interconnect_timeout**
 - Jubatus Proxy と Jubatus サーバ間、Jubatus サーバ と Jubatus サーバ間 で利用するの RPC リクエストのタイムアウト時間
  - get_status では分散構成で ZooKeeper 利用時にのみ返却される


### get_status 固有

- **type**
 - "classifier" や "anoaly" といった Jubatus の機械学習の種類を示す識別子

- **is_standalone**
 - スタンドアロン構成のときは "1"、分散構成で ZooKeeper 利用時には "0"

- **datadir**
 - save/load RPC リクエストを受信したときに学習モデルを保存/復元するディレクトリ

- **configpath**
 - サーバの設定ファイルへのパス
  - 分散構成時には、ZooKeeper 上のノードのパスが返却される

- **update_count**
 - **update**（書き込み、更新）のRPCが実行された回数
 - src/server/classifier.idl などのIDLに **@update** と指定されている RPC が対象

- **use_cht**
 - CHT を利用している場合は "1"、利用していない場合は "0"
  - 分散構成で ZooKeeper 利用時にのみ返却される

- **last_loaded**
 - 最後に load に成功した時刻
   - エポック秒

- **last_loaded_path**
 - 最後に load に成功したファイルパス

- **last_saved**
 - 最後に save に成功した時刻
   - エポック秒

- **last_saved_path**
 - 最後に load に成功したファイルパス

- **use_cht**
 - CHT を利用している場合は "1"、利用していない場合は "0"
  - 分散構成で ZooKeeper 利用時にのみ返却される

- **name**
 - インスタンス名 (タスクを識別する ZooKeeper クラスタ内でユニークな名前)
  - 分散構成で ZooKeeper 利用時にのみ返却される

- **interval_count**
 - MIXのインターバルとなる update 回数
  - 分散構成で ZooKeeper 利用時にのみ返却される

- **interval_sec**
 - MIXのインターバルとなる秒数
  - 分散構成で ZooKeeper 利用時にのみ返却される

- **mixer**
 - "linear_mixer" や "skip_mixer" などの MIX 戦略の名前
  - 分散構成で ZooKeeper 利用時にのみ返却される

- **linear_mixer.count** or **push_mixer.count**
 - update_count と同期してインクリメントされるMIXのカウンタ
   - interval_countを超えるとMIXの実行を試みる
   - MIXが実行されると、カウントが0にリセットされる
  - 分散構成で ZooKeeper 利用時にのみ返却される

- **linear_mixer.ticktime** or **push_mixer.ticktime**
 - 最後にMIXした時刻
   - エポック秒
   - この時刻から interval_sec を超えると、MIXの実行を試みる
   - MIXが実行されると、その時刻にセットされる
  - 分散構成で ZooKeeper 利用時にのみ返却される

この他にも、アルゴリズムによってはstorage等をキーとして利用しているクラス名のような情報を返すものもあるが、現時点では未精査。


### get_proxy_status 固有

- **forward_count**
 - RPC を転送した回数

- **request_count**
 - RPC リクエストを受け付けた回数

- **session_pool_expire**
 - セッション・プールのタイムアウト秒数

- **session_pool_size**
 - スレッドごとに保持するセッション・プールの最大数


## jubaclassifier での例(Ruby)

### get_status (スタンドアロン構成)

``` ruby
{"192.168.0.10_9199"=>{"PROGNAME"=>"jubaclassifier", "RSS"=>"4900", "SHR"=>"4164", "VERSION"=>"0.5.1", "VIRT"=>"240356", "clock_time"=>"1390555699", "configpath"=>"config/classifier/arow.json", "datadir"=>"/tmp", "is_standalone"=>"1", "last_loaded"=>"0", "last_loaded_path"=>"", "last_saved"=>"0", "last_saved_path"=>"", "logdir"=>"", "loglevel"=>"INFO", "num_classes"=>"2", "num_features"=>"10", "pid"=>"6799", "start_time"=>"1390555496", "storage"=>"local_storage", "threadnum"=>"2", "timeout"=>"10", "type"=>"classifier", "update_count"=>"1", "uptime"=>"203", "user"=>"jubatus"}}
```

### get_proxy_status

``` ruby
{"192.168.0.10_9199"=>{"PROGNAME"=>"jubaclassifier_proxy", "RSS"=>"3840", "SHR"=>"3196", "VERSION"=>"0.5.1", "VIRT"=>"931304", "clock_time"=>"1390556151", "connected_zookeeper"=>"127.0.0.1:2181", "forward_count"=>"0", "interconnect_timeout"=>"10", "logdir"=>"", "loglevel"=>"INFO", "pid"=>"8540", "request_count"=>"4", "session_pool_expire"=>"60", "session_pool_size"=>"0", "start_time"=>"1390556078", "threadnum"=>"16", "timeout"=>"10", "uptime"=>"72", "user"=>"jubatus", "zookeeper"=>"localhost:2181", "zookeeper_timeout"=>"10"}}
```