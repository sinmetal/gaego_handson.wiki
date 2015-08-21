Welcome to the gaego_handson wiki!

## Hangs-on

### Part 0

環境整備

[Google Cloud SDK](https://cloud.google.com/sdk/), [App Engine Go SDK](https://cloud.google.com/appengine/downloads?hl=ja#Google_App_Engine_SDK_for_Go)をDownloadし、Pathを通す

$GOPATHを設定する
gae/goの場合GOPATHをアプリケーションとは別のディレクトリに設定してあげるのが良いです。

goapp commandが使えるようになればOK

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

[handson/part1](https://github.com/sinmetal/gaego_handson/tree/handson/part1)を写経する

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

* [handson/part5](https://github.com/sinmetal/gaego_handson/tree/handson/part5)を写経する。

[DHC](https://chrome.google.com/webstore/detail/dhc-resthttp-api-client/aejoelaoggembcahagimdiliamlcdmfm) などを利用して、Put Requestを送る。

* http://localhost:8080/api/1/item?key={item key} に対して以下のようなjsonを送って200と共に更新されたデータが返ってくればOK

```
{
    "title": "fuga"
}
```