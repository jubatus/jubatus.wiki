# Jubatus開発ガイド

## Jubatus本体を開発するには

- コントリビュータ向け
 - 開発環境の構築
 - githubのPull-Request手順を知る
  - [貢献ガイド](https://github.com/jubatus/jubatus/blob/master/CONTRIBUTING.md) に沿ってPull Requestを送る

- Jubatus開発チーム向け
 - 開発環境の構築
 - github Jubatus organizationへ追加、リポジトリなどへのアクセス権限を付与
 - 開発ポリシー（Jubatusチーム向け）の理解
 - リリース手順 (まだgithub wikiに掲載されていない）

## 開発環境の構築

- 初心者向けの開発環境構築手順
  1. 公式サポート環境を用意する
  2. バイナリパッケージをインストールする
    - RHEL の場合は jubatus-devel を一緒にインストールする
  3. 開発用の環境設定ファイル(以下参照)を用意する (どこにおいてもよいが、ここでは ~/.jubatus-devel.profile とする)
  4. jubatus/jubatus-core などのビルドを行う前に環境設定ファイルを読み込む
    - Ubuntu の場合: `source /opt/jubatus/profile; source ~/.jubatus-devel.profile`
    - RHEL の場合: `source ~/.jubatus-devel.profile`
  5. jubatus/jubatus-core を configure する際に --prefix=${JUBATUS_HOME} とする
    - 例: `./waf configure --prefix=${JUBATUS_HOME} --enable-zookeeper && ./waf install`
  6. このようにすることで、開発に必要なライブラリはバイナリパッケージ由来のファイル (Ubuntu であれば /opt/jubatus 配下、RHEL　であれば /usr 配下)を参照しつつ、上書きしたいもの (自身で改造した部分) だけ `${JUBATUS_HOME} (/tmp/jubatus)` にインストールしたファイルで上書きすることができる
    - ただしヘッダファイルを削除する場合やライブラリの構成を変える場合などは、少し工夫が必要

```sh
# 開発用の環境設定ファイルを作成する
cat << '_EOF_' > ~/.jubatus-devel.profile
export JUBATUS_HOME="/tmp/jubatus"
export PATH="${JUBATUS_HOME}/bin:${PATH}"
export LD_LIBRARY_PATH="${JUBATUS_HOME}/lib:${LD_LIBRARY_PATH}"
export LDFLAGS="-L${JUBATUS_HOME}/lib ${LDFLAGS}"
export CPLUS_INCLUDE_PATH="${JUBATUS_HOME}/include:${CPLUS_INCLUDE_PATH}"
export PKG_CONFIG_PATH="${JUBATUS_HOME}/lib/pkgconfig:${PKG_CONFIG_PATH}"
export MANPATH="${JUBATUS_HOME}/share/man:${MANPATH}"
_EOF_
```

- 自分で LD_LIBRARY_PATH, PATH を管理できる場合の構築手順
  - 案1. 依存ライブラリが混在しない環境を用意し、パスの通った場所（例: prefix=/usr/local) 以下へ依存ライブラリを含めてインストールする
  - 案2. jubatus_insterller を用いて任意のディレクトリへJubatusを含んだ依存のライブラリをインストールし、Jubatusだけアンインストールする（ `./waf uninstall` )。jubatus_installerの場合は、 $PREFIX/share/jubatus/jubatus.  profile に環境変数を設定したファイルが用意されるため、それをシェルのprofileからロードするように設定しておく。  
  - 案3. ソースコードから依存ライブラリを任意のディレクトリへインストールし、LD_LIBRARY_PATHやPATH等の環境変数を設定する。
    - http://jubat.us/ja/build.html

- 注意事項
 - 異なる位置にあるライブラリを混在させないよう徹底すること。
 - 例：バイナリパッケージと（パッケージ管理ツールによるもの）、jubatus_installer（やソースから手動）で同じライブラリがインストールされないようにすること。インストールしたときは、意図しないライブラリを参照しないようにすること。

### 開発環境が構築できたことを確認する

- クローン・ビルド・configure・単体テスト
  - git clone https://github.com/jubatus/jubatus.git
  - cd jubatus
  - ./waf --prefix=${JUBATUS_HOME} configure --enable-zookeeper --enable-mecab --enable-ux
    - wafのオプションは waf --helpで見ることができる
  - ./waf --checkall
  - ./waf install
  - which jubaclassifier # => /tmp/jubatus/bin/jubaclassifier と表示されれば OK
  - ldd /tmp/jubatus/bin/jubaclassifier # => /tmp/jubatus/lib/libjubaserv_* を参照していれば OK

### 開発環境に関するメモ

- Mac OS X でのビルド(experimental, 10.8を想定)
 - clangの利用を推奨する。特にJubatusのビルドで--enable-zookeeperオプション有効時はllvm-gccでビルドできない。
 - export CXX=clang++ して waf configure, jubatus_installerの実行を推奨する
 - XcodeのpreferencesからCommand Line Toolsを最新版に保つ
 - Jubatus公式では、OS Xでの動作は実験的に対応しているため未実装の機能が存在したり、CIテスト環境を用意していない。機能修正等あればPull Requestを受け付けることになっている
 -  standaloneでビルドするときはllvm-gccも可能かもしれない。llvm-gccは古いバージョンのGCCフロントエンドを使っている。

- Mac OS X 10.9
 - C++11を有効にすればソースからビルドも可能
 - [homebrew-jubatus](https://github.com/jubatus/homebrew-jubatus) の利用を推奨

- waf tips
 - 環境変数：コンパイラ(CXX)、コンパイルフラグ(CXXFLAGS)、リンクフラグ(LINKFLAGS), pkg-config(PKG_CONFIG_PATH)
 - waf configure:  - --prefix=$JUBATUS_HOME オプションでインストール先を変更可

- jubatus_installerを使わず、prefix=$JUBATUS_HOMEとしたときに1コマンドで./waf configureを実行するコマンド例を以下に示す。

```
PKG_CONFIG_PAHT=$JUBATUS_HOME/lib/pkgconfig CXXFLAGS="-I$JUBATUS_HOME/include" LINKFLAGS="-L$JUBATUS_HOME/lib" ./waf configure --prefix=$JUBATUS_HOME --enable-zookeeper --enable-debug --enable-ux
```

## Jubatus コードツリーに手を入れるために

### Jubatus概念・フレームワークとしてのポリシー

- TBD

### client, core, server の使い分け基準

- server, client
 - サーバプログラムとクライアントライブラリ
 - サーバアプリ, 通信レイヤ(RPC), 分散システムに関する処理はこちら
 - クライアントのC++コードは、IDLから自動生成される。2013/07/10時点でC++クライアントライブラリが依存しているのは、クライアントヘッダ + msgpack-rpc + mpioのみであり、サーバのモジュールには依存しない形で配布が可能である。いまのところ、Jubatusのサーバと同梱してインストールする形態である。
- jubatus_core
 - Jubatus 0.4.4 からRPCサーバとして必要なコードを取り除き、特徴抽出や解析アルゴリズムを実装・利用するためのコードで構成した共有オブジェクトとなった。また、0.6.0からjubatus_coreリポジトリへサーバから分離した。
 - coreのみを使ってプログラムを作成することも可能ではあるが、バージョンアップに伴うAPIの互換性は保証していない

- core/serverの目指す先
 - coreをライブラリとして利用可能にできることを目指している
 - server, coreのリポジトリは分離できたが、現在もAPI・フレームワーク設計の途中である

### waf configureのチェック項目

waf configureではJubatusが依存しているライブラリ、ツールの情報をチェックしている。以下に記述する。
ライブラリ・ヘッダ・コンパイラの条件の確認に利用している。

- プラグイン
 - pkg-configもしくはcheck_cxx
- pkg-config
 - log4cxx
 - jubatus_core (jubatusから)
- check_cxx 依存ライブラリ(Linux含む)
- check_cxx 依存ヘッダ(システムヘッダ含む)
- コンパイラ拡張のチェック
 - __thread キーワード(TLS拡張)。--enable-zookeeper時にはこの拡張が利異様できる必要がある（keeperで使用している）。
 - __sync_fetch_and_add (64ビット) アトミック拡張

### wafで定義されるマクロ

wafはconfigure時に依存ライブラリ等のチェックを行い、以下に説明するマクロがビルド時に定義される。

- check_cxxによって確認したヘッダ、ライブラリがマクロとして定義される
- wscriptでcheck_cxxしたものや、自動的に定義されるものは以下のような名前となる
 - headerだと HAVE_UNISTD_H=1
 - pkgconfigだと HAVE_PFICOMMON=1
- HAVE_ZOOKEEPER_H
 - ZOOKEEPER_HEADER: ZKヘッダのファイル名(パス)

- その他、定義するもの
 - BUILD_DIR： wafのビルド作業ディレクトリ。jubatus/build のフルパスとなる
 - NDEBUG：標準で定義する。--enable-debugオプションがついたときは定義しない。
 - JUBATUS_DISABLE_ASSERTIONS：JUBATUS_ASSERT系列のマクロを無効化する。--enable-debugオプションが指定されなかった場合に定義される。
 -  ATOMIC_I8_SUPPORT：アトミック拡張が利用できるか
- Jubatusビルド情報
 - JUBATUS_VERSION： バージョン番号（文字列）
 - JUBATUS_APPNAME： プログラム名 "jubatus"（文字列）
 - JUBATUS_PLUGIN_DIR：プラグインのインストール先ディレクトリ(LIBDIR/jubatus/plugin)。LIBDIRは、公式環境ではLIBDIR=$prefix/libとなる（環境依存）。


configure実行時に、BUILD_DIR/jubatus/config.hppが生成される。このヘッダファイルはインストール対象でもある。config.hppに定義されるのは JUBATUS_VERSION, JUBATUS_APPNAME, JUBATUS_PLUGIN_DIRの3つである。以下は例。

```c++
#define JUBATUS_VERSION "0.4.4"
#define JUBATUS_APPNAME "jubatus"
#define JUBATUS_PLUGIN_DIR "/usr/local/lib/jubatus/plugin"
```

## server, core以下のインクルードヘッダのパスのポリシー

### 基本的なこと

- 基本的には相対パス、ダブルクオートでインクルードを行う
- インクルードの順序は、[コーディング規約](Coding-Rules)で規定されている

- 追加情報
 - インストール専用のplugin.hppはserver, core内から参照しない
 - jubatus/server/framework.hppはserver/???_impl.cppがインクルードしているが、現状では許す

### serverからcoreへの参照は絶対パスとする

coreはserverから片方（一方向）に参照されており、coreからserverを参照することはない。

- server(及びclientからは)coreのヘッダのインクルードには、絶対パスで指定し、ダブルクオートを使う
- serverなどからは、coreのヘッダを使うときはwscriptのshlibなどの引数にuse = 'core_headers' を指定する必要がある。

これらの目的は、

- coreの独立性を保つ
- 将来的なリポジトリ変更（分離）を視野に入れる(TBD)

## 利用（依存）ライブラリの追加・変更・削除

- 利用しているものはWikiに記載
 - https://github.com/jubatus/jubatus/wiki/Supported-Library-Versions

- 追加・変更・削除については、定例ミーティングで議論し、その決定をもとに実行する

## プラグインの作成

- 新機能を追加するとき、基本的にはJubatus標準の機能として実装する
- 可能な限りプラグインの作成は避ける
 - その機能（プラグイン）のためだけの外部ライブラリの依存がある・ライセンス上の理由・experimentalな実装といった、特別な場合に限り、プラグインを作成する方針とする

現在プラグインの仕組みがあるのはfv_converterのみ。
参考: 正規表現ライブラリをre2から鬼車へ移行した際に議論を行った議論 ([#494](https://github.com/jubatus/jubatus/pull/494#issuecomment-26790368), [定例ミーティング 2013-10-28](https://github.com/jubatus/jubatus/wiki/Meeting%3A2013_10_28))。

## ソフトウェアテスト

- 機能テスト
 - 単体テスト：gtestを単体テストに使用し、waf --check (--checkone=classifier_test)などで実行できる
 - **(TBD)** 結合テスト：C++クライアントのテストは[gtest](https://github.com/jubatus/jubatus/blob/1faa55502fffabd6897ec38bf7917038b7ae93ad/client_test/README.md)で書かれている。テスト全般は[jubatest](https://github.com/kmaehashi/jubatest)の利用推進を予定(2013-12-16)。
- 非機能テスト
 - TBD

## コード内でのassert使用の有無

- [Jubatus Assert Policy](https://github.com/jubatus/jubatus/wiki/Jubatus-Assert-Policy-%28ja%29) に従う
 - 原則として標準ライブラリの`assert`ではなく`jubatus/core/common/assert.hpp`で定義された`JUBATUS_ASSERT`系列のマクロを使う
 - デフォルト設定では`assert`および`JUBATUS_ASSERT`は無効化(`NDEBUG`,`JUBATUS_DISABLE_ASSERTIONS`)した状態でビルドされる

## C++標準化動向、C++11、Boostの扱いについて

- TBD