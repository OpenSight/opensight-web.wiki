# 微信web页面退出事件
微信退出时不会上报```beforeunload```事件，但是会上报```unload```事件，也可以通过监听```visibilitychange```达到相同的效果

以下两种方式都可以正常工作
```js
$(window).on('unload', function () {
  //资源销毁代码
});
```
```js
$(document).on('visibilitychange', function () {
  if (document.visibilityState == 'hidden') {
    //资源销毁代码
  }
});
```
以下方式在微信webview中无效
```js
$(window).on('beforeunload', function () {
  //资源销毁代码
});
```