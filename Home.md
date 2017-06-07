# マルチスレッド処理
* このサンプルコードでは、マルチスレッド処理の極めてシンプルな実装例を紹介する
* UIスレッドに関する制約を犯すサンプルを用意したので、実際の挙動を確認してほしい

#### 確認すべきファイル
* manifests/AndroidManifest.xml
    * アプリの属性情報
* java/jp.ac.u_tokyo.t.utdroid_multithread/MainActivity.java
    * ロジック
* res/layout/activity_main.xml
    * 画面レイアウト


## マルチスレッドの概念

#### スレッドとは？
* 「並列処理に対応したOS上でのプログラムの最小の実行単位」（[e-Words](http://e-words.jp/w/%E3%82%B9%E3%83%AC%E3%83%83%E3%83%89.html)より）
* ソースコードに書かれた命令が、一連の流れの中で順に実行されるのを、糸（Thread）に例えている

#### マルチスレッドとは？
* 複数のスレッドを同時並行に実行すること
* マルチコアCPUの登場により、真の意味で「同時並行に」スレッドを実行できるようになった

<img src="https://raw.github.com/wiki/rironriron/UTdroid_MultiThread/MultiThread.png" width="600px">


## Androidでの実装方法

#### ThreadとHandler
* AndroidのActivityは、UIの描画を司るUIスレッドのみが存在するシングルスレッド設計
    * しかし、UIスレッドで高負荷な命令を実行すると、UIの描画がおろそかになりフリーズ状態になってしまう
    * Threadクラスを使って、別のスレッドを生成することで、UIスレッドの負荷を低減できる
* ただし、Androidには【UIスレッド以外のスレッドでUIの描画をしてはいけない】という制約がある
    * Handlerクラスを使って、スレッド間での意思疎通を行うことで、上記の制約を回避できる
    * Handler経由でUIスレッドに渡された命令は、次にUIスレッドが暇になった時に実行される
* Threadクラスから生成したスレッドのインスタンスは、1回だけしか実行できない（再利用はできない）

<img src="https://raw.github.com/wiki/rironriron/UTdroid_MultiThread/Handler.png" width="600px">

#### AsyncTask
* マルチスレッド処理（非同期処理）をより簡潔に記述するためクラス
* Java言語にはないAndroid独自の機能
* 大きく3つの実行フェーズが用意されており、自然な流れで命令を記述できる
    * onPreExecute（呼び出し元のスレッドで実行）
    * doInBackground（別スレッドで実行）
    * onPostExecute（呼び出し元のスレッドで実行）

#### ライブラリの利用
* 通信機能の実装にあたっては、UIスレッドと通信用スレッドの分離やエラー処理など、考慮すべき事が多く、煩雑なコードになりがち
* 利用頻度が高い機能であるため、シンプルに記述できるライブラリが多く提供されている
* 有名なもの
    * [Volley](https://android.googlesource.com/platform/frameworks/volley/)
    * [android-query](https://code.google.com/p/android-query/)
    * [Retrofit](http://square.github.io/retrofit/)
* ライブラリの導入方法は、[HTTP通信の講義資料](https://github.com/rironriron/UTdroid_HTTP/wiki)を参照

***

[トップに戻る](https://github.com/rironriron/UTdroid_Lecture/wiki)