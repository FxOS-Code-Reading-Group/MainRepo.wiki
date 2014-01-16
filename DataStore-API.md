# DataStore API
## 大雑把な話

*   1.3で入る
    *   https://wiki.mozilla.org/B2G/Roadmap/#1.3_Features
*   このあたりにいろいろ書いてある
    *   https://wiki.mozilla.org/WebAPI/DataStore

## idl定義

*   あとで整理するとしてとりあえずidlはここ
    *   https://wiki.mozilla.org/WebAPI/DataStore#Interface
*   あとでちゃんとjsからみたインターフェイスとか書く

## 使う時のマニフェスト

*   これもサンプルは後で用意するとしてマニフェストについてはここ
    *   https://wiki.mozilla.org/WebAPI/DataStore#Manifest
*   データソースを作る側と使う側で書き方が違うので２アプリ作ってみる

## thenとかやってるのでプロミスっぽい

*   Examples見てたらなんかそんなん
    *   https://wiki.mozilla.org/WebAPI/DataStore#Examples
    *   pdf.jsとかでもPromise使ってたけどどこのライブラリ？　FirefoxのECMAScript先行実装？

