# ConoHa Server Infomation

## Git をyumからソースで手動取得＆コンパイルに

 + とりあえずyumのアップデートがアレなので、最新(1.8系）にする。
 + （サーバーはCentOSです）

### とらえずyumのgitを削除

```sh

yum remove git

```

### 必要なモジュールを入れる、gitのインストール（ソースからコンパイル）

```sh
cd /usr/local/src
yum install -y zlib-devel perl-devel gettext
wget http://git-core.googlecode.com/files/git-1.8.5.2.tar.gz
tar zxvf git-1.8.5.2.tar.gz
cd git-1.8.5.2

```

### コンパったる！

```sh

./configure prefix=/usr/local
make
make install

```

### シンボリックリンクはる

```sh

ln -s /usr/local/bin/git /usr/bin/git 

```

### バージョン確認

```sh

$ git --version
git version 1.8.5.2

```

#### 今後の注意

以降のgitアップデートの選択肢！もとい課題
 1. 最新ソース取得＆コンパイルをハンドで！
 1. 上記をするバッチを作ったりスケジューラーしたり
 1. ダウングレードしてyum管理に戻す
 1. あきらめたら

#### オワリ