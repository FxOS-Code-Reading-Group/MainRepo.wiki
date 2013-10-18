#LocalStrageまわりのメモとか
(後でforkするか何かしたgeckoのソースにコメントとして適用する用)

## localStrage idl
http://mxr.mozilla.org/mozilla-central/source/dom/interfaces/base/nsIDOMWindow.idl
* ここでIFが定義されてる
``
 readonly attribute nsIDOMStorage localStorage;
``
 
## LayoutModuleにも何かいる
http://mxr.mozilla.org/mozilla-central/source/layout/build/nsLayoutModule.cpp#1040
* なんかしらレンダリングしてレイアウトするときになんか一回作りに行ってる?(後でしっかり追いかける)
``
{ &kNS_DOMLOCALSTORAGEMANAGER_CID, false, nullptr, DOMLocalStorageManagerConstructor }
``

## 関数の実装
http://mxr.mozilla.org/mozilla-central/source/dom/base/nsGlobalWindow.cpp
* 実体のIF
``
 nsGlobalWindow::GetLocalStorage(nsIDOMStorage ** aLocalStorage)
``

1. ``if (!Preferences::GetBool(kStorageEnabled)) {``で``about:flags``の``dom.storage.enabled``を確認
2. その後``if (!mLocalStorage) {``で既にLocalStrageが生成済みであることを確認し、生成されてればポインタを返す。
3. more...


## 実体から呼ばれている何らかのStrage関係ありそうなもの
http://mxr.mozilla.org/mozilla-central/source/dom/src/storage/DOMStorage.cpp#225
* あとで読む
``
DOMStorage::CanUseStorage(DOMStorage* aStorage)
``

***

### チャットメモ
・後で整理したい
・nsGlobalWindowに対してはシングルトンとは思いますが、Gecko全体に対してはそれぞれインスタンス持つはずです。> localStorage
・DomStorageManager自体は、何かしらのレンダリングが始まるタイミングで生成されていて、 mLocalStorageへの代入はまた別のタイミングで行われるってことですかね。といってもWindowなんで、タブを開く都度なのか、表示しているページが変わる都度なのか。。。
・メモ：さっきのNS(中略)GENERATOR(DOMSessionStorageManager)で作られたコンストラクタはkLayoutCIDs[]に入る
・メモ： kLayoutCIDsはkLayoutModuleの初期化に使われる
・メモ：
・107 # define NSMODULENAME(name) name##NSModule 
・108 # define NSMODULEDECL(name) extern mozilla::Module const *const NSMODULENAME(name) 
・109 # define NSMODULEDEFN(name) NSMODULEDECL(name)
・メモ：NSMODULE_DEFN(nsLayoutModule) = &kLayoutModule;
・nsGlobalWindow=JSのwindowオブジェクト
・nsDocShellに、nsGlobalWindow型への参照をmScriptGlobalとして持ってるメンバがある