# コードリーディング入門ノウハウ

## このページの短縮 URL
# https://goo.gl/7Po36g


## そもそも Firefox OS って何だっけ？...な場合
このあたりを一通り読んで概念を理解しとくと良いかも。

- [『つくろう！Firefox OS アプリ』](http://www.slideshare.net/chikoski/firefox-os-43867933) by 清水さん
- [『パッケージ型アプリ』](https://developer.mozilla.org/ja/Apps/Packaged_apps)@MDN
- [『マニフェスト』](https://developer.mozilla.org/ja/Apps/Manifest)@MDN
- [『WebAPI』](https://developer.mozilla.org/ja/docs/WebAPI)@MDN
- [『パーミッション』](https://developer.mozilla.org/ja/Apps/App_permissions)@MDN
- [『Web Activity』](https://developer.mozilla.org/ja/docs/Web/API/Web_Activities)@MDN

## どこを読む？
- Gaia
  - UI の実装。
  - HTML/CSS/JavaScript だけの世界。
  - System アプリ ... 画面管理などの仕組み (WindowManager, StatusBar, etc）
  - 標準アプリの実装。
- Gecko
  - プラットフォームの実装。
  - C/C++ がいっぱい。
  - WebAPI の定義（WebIDL）や仕組み。 

## クロスリファレンス

ブラウザだけでソースが読めるし、シンボルで飛べるし、URL もメモれる。。。

- MXR
  - http://mxr.mozilla.org/
  - Gecko
    - 開発済の最新バージョン > [Mozilla Central](http://mxr.mozilla.org/mozilla-central/)
    - 以前のバージョン > [Mozilla B2G30 v1_4](http://mxr.mozilla.org/mozilla-b2g30_v1_4/) とか [Mozilla B2G34 v2_2](http://mxr.mozilla.org/mozilla-b2g37_v2_2/) とか
  - Gaia
    - [B2G - Gaia](http://mxr.mozilla.org/gaia/)
    - Gaia のソースは GitHub で管理されているので直接そちらを見てもよい。
      - https://github.com/mozilla-b2g/gaia

- DXR
  - https://dxr.mozilla.org/mozilla-central/
  - 「フィルタ」を指定して高度な検索ができる。
    - 例) ext:js ContactManager
    - 例) ext:webidl path:Camera
  - 入力フィールド右端の “Filters” をクリックするとフィルタの一覧が見られる。
    - 残念ながら「function」フィルタとかは JavaScript には効かない。
    - なので JS は飛べない。(C は飛べる)
  - Gecko の最新ソース (Mozilla Central) のみ。Gaia はない。
  - 参考
    - https://wiki.mozilla.org/DXR
    - [DXR demo@youtube](http://www.youtube.com/watch?v=_8_XKg_Zwd0)

- OpenGrok＠FxOSコードリーディング
  - http://reading.fxos.org/source/
  - ビルドすることで生成されるファイルもインデックスされてる。
  - idl バイディングとか追うのに役立つ...けど、追おうと思わないほうが幸せらしい。

## アプリ作る人が見ると良さそうな所
- WebIDL
  - WebAPI のインターフェース定義
  - http://mxr.mozilla.org/mozilla-central/source/dom/webidl/
  - 参考
    - [『webidlでのAPIの追加』](http://www.gcg.bz/labo_blog/?p=456) by 藪下さん
    - [『組み込みでも使える Firefox OS』](http://www.slideshare.net/chikoski/20140407html5jautomotive) by 清水さん

- dom 配下のテスト
  - WebAPI の呼び方が分かる。標準アプリを見るより分かりやすい。
  - 例) [dom/camera/test](http://mxr.mozilla.org/mozilla-central/source/dom/camera/test/)
  - 例) [dom/contacts/tests/](http://mxr.mozilla.org/mozilla-central/source/dom/contacts/tests/)

- 標準アプリ
  - http://mxr.mozilla.org/gaia/source/apps/
  - WebAPI の実践的な使い方。

## アーキテクチャ
やみくもに読むよりアーキテクチャを把握しておいたほうが楽。

- (ネ申)  [『Firefox OSアーキテクチャクイックツアー』](https://prezi.com/dxbgeptaxqtb/firefox-os/)  by 藪下さん
- (ネ申)  ["Firefox Diagrams"](https://github.com/sotaroikeda/firefox-diagrams/wiki/Firefox-Diagrams) by 池田さん ... 各種アーキテクチャ図
- ["System browser"](http://www.slideshare.net/YiFanLiao/system-browser) ... system アプリの解説。

## ソースの落とし方
- Gaia だけ (30分位で行ける？)

  ```
  git clone https://github.com/mozilla-b2g/gaia.git`
  ```

- コード全体 (一晩寝かせましょう)
  - 『[Firefox OS ビルドの必要条件](https://developer.mozilla.org/ja/docs/Mozilla/Boot_to_Gecko/B2G_build_prerequisites)』で先に環境を整える。

  ```
  git clone git://github.com/mozilla-b2g/B2G.git
  cd B2G
  ./config.sh flame
  ```

  - https://developer.mozilla.org/ja/docs/Mozilla/Boot_to_Gecko/Preparing_for_your_first_B2G_build

## 動的解析（デバッグ）
ややこしいものは動かしながら調べたほうが早い。

- Gaia
  - WebIDE で System アプリや標準アプリ（認定アプリ）のデバッグが可能。

- (参考) [Firefox OSをデバッグする](https://developer.mozilla.org/ja/Firefox_OS/Debugging)

## 参考情報

- [Mozillaにおけるビルドインフラ](http://www.slideshare.net/djraven/mozilla-15457768) ... by 加藤さん

