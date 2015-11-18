# マルチスレッド処理

#### 確認すべきファイル
* manifests/AndroidManifest.xml
 * アプリの属性情報
* java/jp.ac.u_tokyo.t.utdroid_multithread/MainActivity.java
 * ロジック
* res/layout/activity_main.xml
 * 画面レイアウト


## マルチスレッドの概念
* To be written


## Androidでの実装方法

#### ThreadとHandler
* Threadは、Java言語の汎用的なクラスで、マルチスレッド処理の実装に
* Handlerは、Android独自のクラスで、

#### AsyncTask
* AsyncTaskは、Android独自のクラスで、マルチスレッド処理を簡便に

#### ライブラリの利用
* 通信機能の実装にあたっては、UIスレッドと通信用スレッドの分離やエラー処理など、考慮すべき事が多く、煩雑なコードになりがち
* 利用頻度が高い機能であるため、シンプルに記述できるライブラリが多く提供されている
* 有名なもの
 * [Volley](https://android.googlesource.com/platform/frameworks/volley/)
 * [android-query](https://code.google.com/p/android-query/)
 * [Retrofit](http://square.github.io/retrofit/)
* ライブラリの導入方法は、[HTTP通信の講義資料](https://github.com/rironriron/UTdroid_HTTP/wiki)を参照