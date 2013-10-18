# Principalとは！
* セキュリティポリシーを表現するもの
* [mozilaサイトの説明](https://developer.mozilla.org/en-US/docs/Security_check_basics)


## 見つけた箇所
* ``nsIPrincipal *principal = GetPrincipal();``
* [ソース](http://mxr.mozilla.org/mozilla-central/source/dom/base/nsGlobalWindow.cpp#8960)

## 本体
* http://mxr.mozilla.org/mozilla-central/source/caps/idl/nsIPrincipal.idl


## reading memo
> *ＵＲＩとＣＳＰを利用しているので、おそらく、同一生成元ポリシーのチェックをしたり、ＣＳＰで定義されていない外部ドメインへのアクセスを禁止したりということをしているように見えます。