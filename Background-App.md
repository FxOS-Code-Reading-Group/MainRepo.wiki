# バックグラウンドタスクとか
## 1.1? v1-train?の頃
### バックグラウンドアプリが管理される仕組み
#### バックグラウンドサービスのイベント処理

*   ${B2G}/gaia/apps/system/js/background_service.js
    *   window.addEventListener('mozbrowseropenwindow', function bsm_winopen(evt) {
    *   window.addEventListener('mozbrowserclose', function bsm_winclose(evt) { 
    *   window.addEventListener('mozbrowsererror', function bsm_winclose(evt) {
    *   window.addEventListener('applicationinstall', function bsm_oninstall(evt) {
    *   window.addEventListener('applicationuninstall', function bsm_oninstall(evt) {

　applicationinstallのリスナ内で

``` javascript backgorund_service.js
    var app = evt.detail.application;
```

　なappで

``` javascript backgorund_service.js
    var url = origin + app.manifest.background_page;
    open(manifestURL, AUTO_OPEN_BG_PAGE_NAME, url);
```

　な感じの処理をしている。  
　->app.manifest.background_pageは何者か。


#### app.manifest.background_pageは何者か。

*   ${B2G}/gecko/xpcom/components/ManifestParser.cpp


#### パーミッションいるかも？

*   ${B2G}/gaia/apps/system/js/background_service.js
    *   var hasBackgroundPermission = function bsm_checkPermssion(app) {

　で

``` javascript backgorund_service.js
    var mozPerms = navigator.mozPermissionSettings;
```

　パーミッションを取ってきて

``` javascript backgorund_service.js
    var value = mozPerms.get('backgroundservice', app.manifestURL,
                             app.origin, false);
 
    return (value === 'allow');
```

　してる。

##### MDN
*   https://developer.mozilla.org/id/docs/Apps/Manifest
*   https://developer.mozilla.org/en-US/Apps/Developing/App_permissions

　を見る感じbackgroundserviceのパーミッションはなんかある。でもCertified。

##### 実例
*   https://github.com/sihorton/b2g-desktop-profile/blob/master/webapps/sms.gaiamobile.org/manifest.webapp

　やってる人いる。
　多分FxOS1.2ぐらいまでは動く。

## 現在
　<del>前述のbackground_service.jsもBackgroundServiceManagerもさっぱり消えた。  
　このあたりのCommitとBugzillaっぽい。</del>  
　消えてなかった。

*   https://github.com/mozilla-b2g/gaia/commit/7f27d41a9202f9390c5e09475fe03fc7f3e77b83
*   https://bugzilla.mozilla.org/show_bug.cgi?id=866174

### backgorund_service.js

*   framesにbackgroundserviceを持つアプリを集めている
*   framesに入るのはiframe
    *   以下のようなオブジェクトが入ってるっぽい

``` javascript background_service.js
frame: {
  'mozbrowser': 'mozbrowser',
  'mozapp': manifestURL, // アプリのマニフェストのURL
  'name': name, // アプリ名
  'remote': true,
  'src': url, // バックグラウンド動作するHTMLのURL
  'className': 'backgroundWindow',
  'dataset': {
    'frameType': 'background',
    'frameName': name
  }
}
```

*   更にsystemアプリのbodyに入ってる

``` javascript background_service.js

    document.body.appendChild(frame);

```

