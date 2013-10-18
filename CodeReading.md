# FireFoxOs Code Reading 虎の巻 
## 必要なもの
* githubアカウント
* FxOs-Code-Reading-Groupのグループ権限(誰かに頼む)
* やる気。

## やりかた
### (案募集中／暫定)
* 読んだコードに対し、何かを残す場合の方法（コードにコメントを記入していく方式、別に書かなくてもいい。）

1. FireFoxOSのCodeを取得
([Directory Map](https://github.com/FxOS-Code-Reading-Group/MainRepo/wiki/DirectoryMap)参照)
 1. Githubの場合は最新の場合ソースをフォークします。
 2. ○○の場合・・・・

2. 読んだCodeに内容、気づいたこと、その他適当にコメントを記入していきます。
3. フォークしたソースにコメントをマージする。
4. どこを読んでどう直したか、どこかに置く？（もしくはblog書いたりする？）

## ソースコード
* [gaia(git.mozilla)](http://git.mozilla.org/)の``release/gaia.git``
* [gaia(github)](https://github.com/mozilla-b2g/gaia)
* [Gecko(git.mozilla)](http://git.mozilla.org/)の``release/gecko.git``
* [Gecko(Mercurial)](http://mxr.mozilla.org/mozilla-central/source/)
* [Gonk](https://github.com/mozilla-b2g/gonk-misc)

### 補足/メモ/先人のアドバイス的なもの
> * [b2g-manifest](https://github.com/mozilla-b2g/b2g-manifest/blob/master/base-jb.xml)
> * Geckoに関しては、hg.mozilla.orgのミラーになってるんじゃないかなあ。
> * gaiaがgit.mozilla.org/release/gaia.gitから、geckoがgit.mozilla.org/release/gecko.gitから来てる
> * mozilla-central(Mercurial)だと、gecko27のコードなんで、FirefoxOSのリリースリビジョンとの比較には向かないと思います。たぶん

## リンク
[FireFox Diagrams](https://github.com/sotaroikeda/firefox-diagrams/wiki/Firefox-Diagrams)

[【Firefox OS】 Gaia System Architecture Diagram](https://docs.google.com/drawings/d/18DnhTgQBK3M0KBeLGJkWW1hfiYBB6GgTmfdbUnT2SLs/edit?pli=1)