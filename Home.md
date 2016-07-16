## Initialize

* [GCP Free Trial](https://cloud.google.com/free-trial/?hl=ja)
* [Google Cloud SDK](https://cloud.google.com/sdk/)
* [App Engine Go SDK](https://cloud.google.com/appengine/downloads?hl=ja#Google_App_Engine_SDK_for_Go)

## Tool

* [DHC](https://chrome.google.com/webstore/detail/dhc-resthttp-api-client/aejoelaoggembcahagimdiliamlcdmfm)

## Resouces

* [golang](http://golang.org/)
* [The Go Playground](http://play.golang.org/)
* [A Tour of Go](https://go-tour-jp.appspot.com/#1)
* [Go言語の初心者が見ると幸せになれる場所](http://qiita.com/tenntenn/items/0e33a4959250d1a55045)
* [GOPATH は適当に決めて問題ない](http://qiita.com/yuku_t/items/c7ab1b1519825cc2c06f)
* [GAE/Go でのGOPATH設定](http://knightso.hateblo.jp/entry/2014/11/26/103637)
* [GAE/Goのハマったところ( ・᷄ὢ・᷅ )](http://qiita.com/hogedigo/items/fae5b6fe7071becd4051)
* [setup go-lang-idea-plugin for gae/go](http://qiita.com/sinmetal/items/0073a5cf9e613e05786f)
* [goenvでgae/goと普通のgoの環境を切り替える](http://qiita.com/sinmetal/items/71cfba4ae27cc2366572)
* [GAE/GoのWebアプリをCircleCIで自動テスト&自動デプロイする](http://qiita.com/kyokomi/items/84af37e9774faf9072ed)

## Hangs-on

### Part 0

環境整備

* [Google Cloud SDK](https://cloud.google.com/sdk/), [App Engine Go SDK](https://cloud.google.com/appengine/downloads?hl=ja#Google_App_Engine_SDK_for_Go)をDownloadし、Pathを通す

* $GOPATHを設定する
gae/goの場合GOPATHをアプリケーションディレクトリとは別のディレクトリに設定してあげるのが良いです。
GOPATHは:(Windowsは;)区切りで複数指定できるので、僕は以下のように共通的なGOPATHとアプリケーションディレクトリを設定しています。

```
$ echo $GOPATH
/Users/sinmetal/go:/Users/sinmetal/workspace/gaego_handson
```
設定ができたかどうかの確認は、goapp commandが使えるようになればOK

```
$ goapp
Go is a tool for managing Go source code.

Usage:

	goapp command [arguments]
...
```

[Free Trial申し込みページ](https://cloud.google.com/free-trial/)からGoogle Cloud Platform Projectを作成する。


### Part 1

Hello Worldを表示するApplicationを作成してdeployする

[handson/part1](https://github.com/sinmetal/gaego_handson/tree/handson/part1)を写経する

#### local server

```
$ goapp serve {your src dir}
```

http://locahost:8080/hello にアクセスしてHello Worldが表示されればOK

#### deploy command

[app.yaml](https://github.com/sinmetal/gaego_handson/blob/handson/part1/src/app.yaml)のapplicationを自分のGCP Project IDに修正する

```
$ goapp deploy {your src dir}
```

### Part 2

jsonをpayloadに使うAPIの作成してみよう。
データはApp EngineのデフォルトのDBである[Datastore](https://cloud.google.com/appengine/docs/go/datastore/)に保存する。
Part2ではhttp postを受け取り、Datastoreに保存するAPIを作成する。

* [handson/part2](https://github.com/sinmetal/gaego_handson/tree/handson/part2)を写経する。
* [DHC](https://chrome.google.com/webstore/detail/dhc-resthttp-api-client/aejoelaoggembcahagimdiliamlcdmfm) などを利用して、Post Requestを送る。

* http://localhost:8080/api/1/item に対して以下のようなjsonをPOSTして、http status 201が返ってくれば完成。

```
{
    "title": "hoge"
}
```

* http://localhost:8000 からDatastore Viewerを利用して、登録したデータが保存されていることも確認してみよう。
* localで確認できたら、deployして確認してみよう。

### Part 3

Part2のAPIにGet Requestを追加して、登録したデータの一覧を取得できるようにする

* [handson/part3](https://github.com/sinmetal/gaego_handson/tree/handson/part3)を写経する。

* http://localhost:8080/api/1/item にGET Requestを送って登録したデータの一覧が返ってくればOK

### Part 4

Part3では一覧を取得したが、Part4ではkeyを指定して1件取得するAPIを作成する

* [handson/part4](https://github.com/sinmetal/gaego_handson/tree/handson/part4)を写経する。

* http://localhost:8080/api/1/item?key={item key} にGET Requestを送って該当のデータが取得できればOK

### Part 5

Part5 では指定したデータを更新するAPIを作成する。更新時はTransactionを使う。
datastore.RunInTransactionは失敗した時に自動的に3回リトライするようになっているので、冪等性に気を付けること。

* [handson/part5](https://github.com/sinmetal/gaego_handson/tree/handson/part5)を写経する。

[DHC](https://chrome.google.com/webstore/detail/dhc-resthttp-api-client/aejoelaoggembcahagimdiliamlcdmfm) などを利用して、Put Requestを送る。

* http://localhost:8080/api/1/item?key={item key} に対して以下のようなjsonを送って200と共に更新されたデータが返ってくればOK

```
{
    "title": "fuga"
}
```

### Part 6

Part6 では指定したデータを削除するAPIを作成する。

* [handson/part6](https://github.com/sinmetal/gaego_handson/tree/handson/part6)を写経する。

[DHC](https://chrome.google.com/webstore/detail/dhc-resthttp-api-client/aejoelaoggembcahagimdiliamlcdmfm) などを利用して、http://localhost:8080/api/1/item?key={item key}に対してDelete Requestを送り、200が返ってくればOK

* http://localhost:8000 からDatastore Viewerを利用して、指定したデータが削除されているかも確認してみよう。

### Part 7

Task QueueのPush Queueを使ってみよう。
Push QueueはApp Engineが最初から持っているQueueの仕組み。
ユーザの操作とは別のタイミングで非同期に処理を利用する時に、よく使う。
今回のサンプルでは、新しくItemが登録された時に、なんらかの操作を行うことが想定されている。

* [handson/part6](https://github.com/sinmetal/gaego_handson/tree/handson/part7)を写経する。

* http://localhost:8080/api/1/item に対して以下のようなjsonをPOSTして、 `/queue/1/item` へのアクセスログが出力されれば成功

```
{
    "title": "hoge"
}
```

deployして試した場合は、 [App Engine Task Queue](https://console.cloud.google.com/appengine/taskqueues) を確認すると、実行中のTaskの数や直近1分間に処理したTaskの数を確認できます。