# 学習モデルの Save と Load について

このページでは、 Jubatus 0.5 以降における学習モデルの Save および Load に関して記述します。

## SaveData Format

Save により出力される情報は、大きく `header` と `system_data_container` と `user_data_container` の 3のブロックに分けられています。

`system_data_container` と `user_data_container` は、それぞれ、サーバプログラムの種類に依存しない情報 と 機械学習に依存する情報 を msgpack 形式で出力しています。 フレームワークを利用して、あらたな種類のサーバプログラムを実装する場合は、独自の user_data_container を定義・実装する必要があります。

マルチバイト値はビッグエンディアンで読み書きを行います。

| Item                  | Size    | Description                                   |
|:----------------------|:--------|:----------------------------------------------|
| header                | 48 Byte | ヘッダー情報                                  |
| system_data_container |         | 全サーバプログラムで共通の情報 [msgpack 形式] |
| user_data_container   |         | 機械学習ごとに定義するコンテナ [msgpack 形式] |


### header

`header` は、ファイル自体の情報 を管理し、主にファイル読み込み時のチェックに利用します。

| Item                  | Type     | Size   | Description                                 |
|:----------------------|:---------|:-------|:--------------------------------------------|
| magic_number          | char[8]  | 8 Byte | マジックナンバー (`'jubatus\\\0'` 固定)     |
| format_version        | uint64_t | 8 Byte | 出力フォーマットバージョン(現在は`1`)       |
| jubatus_version       | uint32_t | 4 Byte | Jubatus のバージョン番号 (Major)            |
|                       | uint32_t | 4 Byte | Jubatus のバージョン番号 (Minor)            |
|                       | uint32_t | 4 Byte | Jubatus のバージョン番号 (Maintenance)      |
| crc32                 | unit32_t | 4 Byte | `crc32` を除くファイル全体の CRC32 値       |
| system_data_size      | uint64_t | 8 Byte | `system_data_container` の サイズ           |
| user_data_size        | uint64_t | 8 Byte | `user_data_container` の  サイズ            |

* `magic_number`    : `'jubatus\\0'` と一致することを確認します。
* `format_version`  : 動作している Jubatus サーバの `format_version` と比較し、互換性があることを確認します。 `format_version` は、フォーマット全体の構造や header で管理する情報を変更(追加、更新、削除)する度にインクリメントされます。
* `jubatus_version` : 動作している Jubatus サーバの `jubatus_version` と比較し、互換性があることを確認します。
* `crc32`           : `crc32` を除くエントリの CRC32 値と比較を行います。


### system_data_container

`system_data_container` は、以下の通り サーバプログラムの種類に依存しない情報 を管理します。
将来的な拡張に備え、構造体(Array)として定義しています。

現時点では、動作しているサーバープロセスに情報を取り込むことは行わず、動作しているサーバープロセスの情報との確認のみに利用します。

| Item          | Type     | Description                           |
|:--------------|:---------|:--------------------------------------|
| version       | uint64_t | コンテナのバージョン番号              |
| timestamp     | time_t   | タイムスタンプ(UNIX epoc time)        |
| type          | string   | サーバプログラムの種類の名前          |
| id            | string   | `save` メソッドの引数                 |
| config        | string   | 設定ファイルの内容                    |

* ``version`` : 動作しているサーバープロセスの ``system_data_container`` の version と比較し、互換性があることを確認します。 `system_data_container` で管理する情報を変更(追加、更新、削除)する度にインクリメントされます。
* ``type``    : 動作しているサーバープロセスの サーバプログラムの種類 と一致していることを確認します。
* ``config``  : 動作しているサーバープロセスの設定ファイルの内容と比較を行います。現時点では、セマンティクスレベルのチェックではなく、string の完全一致のみを確認します。


### user_data_container

`user_data_container` は、機械学習に依存する情報 を管理します。

| Item          | Type     | Description                            |
|:--------------|:---------|:---------------------------------------|
| version       | uint64_t | コンテナのバージョン番号               |
| user_data     |          | サーバプログラムごとに定義されるデータ |

`user_data` は現在、サーバプログラムの持つ `mixable_holder` に登録された全てのデータを配列で格納しています。

したがって、 `user_data_container` の中身は以下の様な形式となります。

```
[
  [0], // version
  [mixable, mixable, mixable...]  // user_data
]
```


## Define User Data Container

Save/Load 処理を実現するためには、まず、各サーバプログラムにおいて `mixable_holder` に登録された model や fv_converter に対し、以下のようなメンバ関数を定義する必要があります。

```
void pack(msgpack::packer<msgpack::sbuffer>& packer) const {
  packer.pack(*this);
}

void unpack(msgpack::object obj) {
  obj.convert(this);
}
```

その後、各サーバの `xxx_serv` において、 `user_data_version` を実装します。

```
uint64_t user_data_version() const {
  return 0;  // 必要に応じてインクリメントする
}
```

`user_data_version` 関数によって返されるバージョン番号は、 `mixable_holder` に登録された model や fv_converter の構成が変わる度にインクリメントされる必要があります。