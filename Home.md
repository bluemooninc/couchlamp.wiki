Welcome to the couchlamp wiki!

# beer-sample 説明

Couchbaseインストール時に作成される beer-sample を使って、クエリー検索と詳細データ取得について説明します。

まず、検索に必要なMapViewを作ります。
Couchbaseの管理画面にログインして、Viewsタグをクリックします。
そこから、Create Development View をクリックします。
ここに Design Document Name: dev_beer として View Name: by_name というMapViewを作成します。

![createView](wiki/images/createView.png)

MapView の VIEW CODEの中身はシンプルには、名前だけにします。

```
function (doc, meta) {
    if (doc.type && doc.type == "beer") {
        emit(doc.name, null);
    }
}
```
SaveしてShowResultsで結果を確認します。

![showResults](wiki/images/showResults.png)


## beer.php の説明
以下名称検索して結果のキーより詳細を取得し配列に格納するサンプルプログラムとなります。
```
<?php
/**
** Couchbase beer-smaple
**/
define("COUCHBASE_CONNSTR", "192.168.33.10:8091");
define("COUCHBASE_BUCKET", "beer-sample");
define("INDEX_DISPLAY_LIMIT", 20);

$myCluster = new CouchbaseCluster(COUCHBASE_CONNSTR);
$myBucket = $myCluster->openBucket();

// Some input from GET/POST
$input = 'brew';

// Connecting to Couchbase
$cluster = new CouchbaseCluster(COUCHBASE_CONNSTR);
$myBucket = $cluster->openBucket(COUCHBASE_BUCKET);

// Define the Query options
$options = array(
  'limit' => INDEX_DISPLAY_LIMIT, // Limit the number of returned documents
  'startkey' => $input, // Start the search at the given search input
  'endkey' => $input . '\uefff' // End the search with a special character (see explanation below)
);
//
// Retrieve a document 
// You have to make a ViewMap on the Couchbase Admin Tool
// beer-sample > Views > _design/dev_beer/_view/by_name
//
$query = CouchbaseViewQuery::from('dev_beer', 'by_name')
	->limit(INDEX_DISPLAY_LIMIT)
	->range($input, $input . '\uefff')
	->order(CouchbaseViewQuery::ORDER_ASCENDING);
$results = $myBucket->query($query);

// Do something for result value
foreach($results['rows'] as $row) {
    // Load the full document by the ID
    $ret = $myBucket->get($row['id']);
    if($ret) {
        // Decode the JSON string into a PHP array
        $doc = json_decode($ret->value, true);
        $beers[] = array(
            'name' => $doc['name'],
            'brewery' => $doc['brewery_id'],
            'id' => $row['id']
        );
    }
}
var_dump($beers);
```

## それぞれ細かく説明します。

### Vagrant の Couchbase Server に対して接続を設定します。
```
define("COUCHBASE_CONNSTR", "192.168.33.10:8091");
define("COUCHBASE_BUCKET", "beer-sample");
define("INDEX_DISPLAY_LIMIT", 20);
```

### 検索したい名称を入力（リクエストパラメータ等）
```
$input = 'brew';
```

### Couchbaseにコネクションを張ります。
```
$cluster = new CouchbaseCluster(COUCHBASE_CONNSTR);
$myBucket = $cluster->openBucket(COUCHBASE_BUCKET);
```

### 入力値を元に検索クエリを作ります。
```
$options = array(
  'limit' => INDEX_DISPLAY_LIMIT, // Limit the number of returned documents
  'startkey' => $input, // Start the search at the given search input
  'endkey' => $input . '\uefff' // End the search with a special character (see explanation below)
);
```

### Couchbaseサーバの管理画面にて作成したViewsのテンプレートを設定します。
```
// beer-sample > Views > _design/dev_beer/_view/by_name
$query = CouchbaseViewQuery::from('dev_beer', 'by_name')
	->limit(INDEX_DISPLAY_LIMIT)
	->range($input, $input . '\uefff')
	->order(CouchbaseViewQuery::ORDER_ASCENDING);
```

### クエリを実行し結果セットを保存します
```
$results = $myBucket->query($query);
```

### 結果セットより主キーを抜き出して詳細データを取得し配列につみます。
```
foreach($results['rows'] as $row) {
    // Load the full document by the ID
    $ret = $myBucket->get($row['id']);
    if($ret) {
        // Decode the JSON string into a PHP array
        $doc = json_decode($ret->value, true);
        $beers[] = array(
            'name' => $doc['name'],
            'brewery' => $doc['brewery_id'],
            'id' => $row['id']
        );
    }
}
```
### ここではターミナルに出力しておしまい。
```
var_dump($beers);
```
