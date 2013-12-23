# ConoHa Server Infomation

## Git Version管理をyumからソース取得に

 + とりあえずyumのアップデートがアレなので、最新(1.8系）にする。

### とらえずyumのgitを削除

```sh

yum remove git

```

### gitのインストール（ソースからコンパイル）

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

#### オワリ
