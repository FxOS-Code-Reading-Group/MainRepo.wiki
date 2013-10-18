#LocalStrageまわりのメモとか

## localStrage idl
http://mxr.mozilla.org/mozilla-central/source/dom/interfaces/base/nsIDOMWindow.idl
249行目 あたり
``

 readonly attribute nsIDOMStorage localStorage;

``
 
## 関数の実装
http://mxr.mozilla.org/mozilla-central/source/dom/base/nsGlobalWindow.cpp
9044行目あたりに実体あり
``

 nsGlobalWindow::GetLocalStorage(nsIDOMStorage ** aLocalStorage)

``


``

do_GetService("@mozilla.org/dom/localStorage-manager;1", &rv);

``


