#チュートリアル

###MilkCocoaとのコネクションの確立まで

まずコンテンツサーバからmilkcocoa.jsを読み込みましょう。以下をHTMLファイルのheadタグ内に書きます。

    <script type='text/javascript' src='http://cdn.mlkcca.com/v2.1/milkcocoa.js'></script>

milkcocoaとのコネクションを確立します。

    var milkcocoa = new MilkCocoa('https://mlkcca.com', 'app id', function() {/*onconnected*/});


###データストアオブジェクトの取得しデータを書き込みましょう

データストアオブジェクトを作成し、データを読み書きする準備をします。以下では、messagesデータストアにデータを追加しています。

    var messageDataStore = milkcocoa.dataStore("messages");
    messageDataStore.push({title : "タイトル", content : "内容"});
    //または
    messageDataStore.child('messageid').set({title : "タイトル", content : "内容"});

###データの読み込み

追加したデータを読むには、query関数を使います。データを一つだけ取ってくるには、get関数を使用します。

    //クエリをかける。
    messageDataStore.query({}).done(function(message){});
    //データを一つとってくる。
    messageDataStore.child('messageid').get(function(message){});

###イベントを受け取る

on関数で、イベントの監視をします。登録したコールバック関数は、他の誰かがデータをpushした時に呼ばれます。

    messageDataStore.on('push', function(message) {});

###複雑なクエリ

    //titleでソートして、５個だけとってくる。
    messageDataStore.query({}).sort("title").limit(5).done(function(message){});
