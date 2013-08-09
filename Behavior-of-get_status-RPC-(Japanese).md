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
