##MilkCocoa
MilkCocoaはMilkCocoaを使用するに当たって不可欠なオブジェクトですが、このオブジェクトで直接データのやり取りは行いません。
MilkCocoaオブジェクトは、コネクションの確立、ユーザーのログイン機能やデータとのやりとりをするDataStoreオブジェクトの発行等アプリのマネージャーのように働きます。

###メソッド一覧

| メソッド          | 詳細                                                                            |
|:------------------|:--------------------------------------------------------------------------------|
| new MilkCocoa()   | データストアへの接続を確立し、通信に使うMilkCocoaのインスタンス取得します。     |
| addAccount()      | 新しいログインアカウントを作成します。                                          |
| anonymous()       | 固定アカウントを必要としない匿名ユーザーでのログイン処理を行います。            |
| dataStore()       | データストアとの通信を行うDataStoreオブジェクトを取得します。                   |
| getCurrentUser()  | 現在ログインしているユーザの情報を取得します。                                  | 
| login()           | ログインの処理を行います。                                                      |
| logout()          | ログアウトの処理を行います。                                                    |
***

### new MilkCocoa()
MilkCocoaのインスタンスを作ることで、コネクションを確立することができます。DataStoreの取得やログイン機能等もこのインスタンスを通して行います。

####引数
>#####new MilkCocoa(host,callback)
>######host
>MilkCocoaのデータストアのホストへのURLをStrigとして渡します。ホストサーバーへのURLはhttps://app-id.mlkcca.com となっており、app-idはそれぞれのアプリに固有のIDで、アプリケーションの作成の時に取得できます。app_idの取得やサインアップに関してはgetting startedを御覧ください。
>######callback
>任意でcallback関数を設定することができます。接続が確立されたときに呼ばれます。
>callbackに引数はありません。

####戻り値
正しいAppIDを渡した場合、戻り値としてホストとの通信が確立しているMilkCocoaのインスタンスを取得することができます。このインスタンスを使ってデータストアとの通信やログイン機能を使うことができます。

####使い方
```Javascript
var milkcocoa
milkcocoa = new MilkCocoa('https://app-id.mlkcocoa.com');

//このようにコールバックを指定することが出来ます。
milkcocoa = new MilkCocoa('https://app-id.mlkcocoa.com',function(){
	start_your_app();
});
```
***

### addAccount
アプリケーションで使うログインアカウントを新しく作成することができます。アカウントはそれぞれ24文字のハッシュ値をidとして持ちます。

#### 引数
>##### addAccount(email, password, options, callback)
>###### email 
>ログインに使用するemailアドレスを文字列で渡します。 
>###### password 
>ログインに使用するパスワードを文字列で渡します。
>###### options 
>アカウントに関する情報をjson形式で追加できます。
>追加情報が必要ない場合はnullを渡します。
>###### callback(error, user)
>コールバック関数を渡すことが出来ます。
>>###### error
>>アカウント追加に関するエラーを数値で渡します。
>>
>>| エラー番号  | 概要                                        |
>>|:------------|:--------------------------------------------|
>>|null         |正常に登録が完了しました                     |
>>|1            |無効な書式のメールアドレスです。             |
>>|2            |既に追加されているメールアドレスです。       |
>>###### user 
>>アカウントの追加に成功した場合にユーザーの情報がObject形式で渡されます。
>>失敗した場合はnullが渡されます。
>>ユーザー情報には以下のプロパティが登録されています。
>>
>>| プロパティ  | 値                                                                                               |
>>|:------------|:-------------------------------------------------------------------------------------------------|
>>| email       |登録されいるemailアドレス                                                                         |
>>| option      |登録する際に付加されたオプション(オプションの追加を行いっていない場合は空のオブジェクトになります)|
>>| id          |ユーザー固有の24文字のid                                                                  |
>>

#### 戻り値
>戻り値はありません。

#### 使い方
```javascript
var email = "mail@example.jp"
var password = "mybirthday"

milkcocoa.addAccount(email, password);
//アカウントを作成すると、ユーザ固有のidをもつことが出来きます。
milkcocoa.login(mail, password);
//以降ログインに成功すると、ユーザ固有のidを取得することが出来るようになります。

```
***

### anonymous()
匿名ユーザーでのログイン処理を行うメソッドです。このメソッドでログインをしたユーザーは使い捨ての匿名22文字のidを取得することが出来ます。

#### 引数
>##### anonymous(callback)
>###### callback(error, user)
>コールバック関数を渡すことが出来ます。
>>###### error
>>アカウント追加に関するエラーを数値で渡します。
>>匿名ログインに関して現時点ではフロントエンド側が関与するエラーは存在しません。
>>
>>| エラー番号  | 概要                                        |
>>|:------------|:--------------------------------------------|
>>|null         |idの発行が正常に完了しました。               |
>>
>>###### user 
>>匿名ユーザーでのログインに成功した場合にユーザーの情報をObject形式で渡されます。
>>失敗した場合はnullが渡されます。
>>ユーザー情報には以下のプロパティが登録されています。
>>
>>| プロパティ  | 値                                                                                               |
>>|:------------|:-------------------------------------------------------------------------------------------------|
>>| id          |匿名ユーザー固有の22文字のid。 "anonymous-"のプレフィクスが付いています。                         |
>>


#### 戻り値
>戻り値はありません。

#### 使い方
```javascript

var my_id;
milkcocoa.anonymouse(function(data){
	my_id = data.id;	
});
```
***


### dataStore()
DataStoreオブジェクトを取得します。このDataStoreオブジェクトを介してデータストアを操作することができます。

####引数
>#####dataStore(path)
>######path
>データストアへのパスを指定できます。/を用いてrootのデータストアからディレクトリのようにデータストアを指定することができます。現時点では存在していないパスへのデータストアオブジェクトも作成が可能であり、データストアにデータを保存することでそのデータストアへのパスが作成されます。

####戻り値
>指定したパスへのDataStoreオブジェクトを返します。

####使い方
```Javascript

//"chat/message"を扱うデータストアを作ります。
var messageDataStore = milkcocoa.dataStore("chat/message");

//rootへのパスはこのように取得することができます
var root = milkcocoa.dataStore("/");
root = milkcocoa.dataStore("");

//DataStoreのchildを使用することで、chat/Messageへこのようにアクセスすることもできます。
var messageDataStore = root.child("chat").child("message");
```
***

### getCurrentUser()
現在ログインしているユーザーの情報を取得するメソッドです。通常のユーザー、匿名ユーザ、どちらにも有効です。

#### 引数
>##### getCurrentUser(callback)
>###### callback(error, user)
>コールバック関数を渡すことが出来ます。
>>###### error
>>アカウント追加に関するエラーを数値で渡します。
>>
>>| エラー番号  | 概要                                              |
>>|:------------|:--------------------------------------------------|
>>|null         |ユーザー情報の取得が正常に終了しました。           |
>>|1            |現在どのユーザーとしてもログインしていません。     |
>>
>>###### user 
>>アカウントの追加に成功した場合にユーザーの情報をObject形式で渡されます。
>>失敗した場合はnullが渡されます。
>>ユーザー情報には以下のプロパティが登録されています。
>>
>>| プロパティ  | 値                                                                                               |
>>|:------------|:-------------------------------------------------------------------------------------------------|
>>| id          |ユーザー固有のid。                                                                            |
>>

#### 戻り値
>戻り値はありません。

#### 使い方
```javascript

var id;
var user_data;

milkcocoa.getCurrentUser(function(data){
	id = data.id;	
	milkcocoa.dataStore('users').query({ user_id:id }).done(function(data){user_data = data.user_data;});
	//'users'の中からuser_dataがユーザーidであるデータスアを取得しています。
});



```
***

### login()
ユーザーのログイン処理を行うメソッドです。

#### 引数
>##### login(callback)
>###### callback(error, user)
>コールバック関数を渡すことが出来ます。
>>###### error
>>ログインに関するエラーを数値で渡します。
>>
>>| エラー番号  | 概要                                              |
>>|:------------|:--------------------------------------------------|
>>|null         |ログインが正常に終了しました。                     |
>>|1            |メールアドレスのフォーマットが無効です。           |
>>|2            |無効なパスワードです。                             |
>>
>>###### user 
>>ログインに成功した場合にユーザーの情報をObject形式で渡されます。
>>失敗した場合はnullが渡されます。
>>ユーザー情報には以下のプロパティが登録されています。
>>
>>| プロパティ  | 値                                                                                               |
>>|:------------|:-------------------------------------------------------------------------------------------------|
>>| id          |ユーザー固有の24文字のid                                                                          |
>>| email          |ユーザーのemailアドレス                                                                        |
>>| option          |任意のオプション。特に指定してなかった場合は空のオブジェクトが帰ってきます。                  |
>>

#### 戻り値
>戻り値はありません。

#### 使い方
```javascript

var loginData = new Object();

milkcocoa.login(function(err,data){
	if(err === 1){
		console.log('Emailの形式が無効です。');
	}else(err === 2){
		console.log('登録されていないEmailか、無効なパスワードです。');
	}else{
		loginData.id = data.id;	
		loginData.option = data.option;	
	}
});

```
***

### logout()
ユーザーのログアウト処理を行うメソッドです。

#### 引数
>##### logout(callback)
>###### callback(error)
>コールバック関数を渡すことが出来ます。
>>###### error
>>ログインに関するエラーを数値で渡します。
>>ログアウトに関して現時点ではフロントエンド側が関与するエラーは存在しません。
>>
>>| エラー番号  | 概要                                              |
>>|:------------|:--------------------------------------------------|
>>|null         |ログインが正常に終了しました。                     |
>>

#### 戻り値
>戻り値はありません。

#### 使い方
```javascript

//匿名ユーザーとしてログインしているところを...
milkcocoa.anonymous();
milkcocoa.logout();

//ログアウトを行い他の正規ユーザーでログインしなおします。
milkcocoa.login(email, password);
milkcocoa.logout();

```
***

## DataStore
DataStoreはデータのやり取りを行うオブジェクトです。MilkCocoaのDataStoreメソッドや、DataStoreオブジェクト自身の親や子を取得するメソッドで取得することが出来ます。


###メソッド一覧

| メソッド          | 詳細                                                                              |
|:------------------|:----------------------------------------------------------------------------------|
| child()           | 子へのパスを指定することで新しいデータストアを取得できます。                      |
| get()             | IDを渡すことで特定のデータストアを取得することができます。                              |
| getPath()         | データストアへのパスをStringとして取得できます。                                  |
| off()             | データストアへのイベントを削除します。                                            |
| on()              | データストアへのイベントを登録します。                                            |
| parent()          | データストアへの親であるパスをStringとして取得します。                            |
| push()            | データストアに新しくデータを追加します。                                          |
| query()           | データストアからデータをまとめて取得します。                                              |
| remove()          | データストアからデータを削除します。                                              |
| root()            | データストアへのルートへのパスをStringとして取得できます                          |   
| set()             | データストアのデータを変更します。                                                |
| send()            | データストアにデータを残さず、現在接続されているユーザーにデータを送信することができます               |

***


### child()
子のDataStoreを取得するメソッドできます。もし指定した子が存在しない場合は子が自動で生成され、その子のDataStoreオブジェクトを取得することができます。
また応用的な手法ですがsetメソッドと組み合わせてIDを自分で指定する事もできます。

#### 引数
>##### child(path)
>###### path 
>このデータスアへのパスをString形式で指定することができます。UnixやWindowsのディレクトリのように指定することができます。

#### 戻り値
>指定したパスへのDataStoreオブジェクトを返します。

#### 使い方
```Javascript
var root = milkcocoa.dataStore('/') 

//このようにchildを使うことで柔軟にデータストアを管理することができます。
//以下の３つのオブジェクトは同じデータストアへのアクセスを行っています。
var messageDataStore1 = root.child("chat/message");
var messageDataStore2 = root.child("chat").child("message");
var messageDataStore3 = milkcocoa("chat/message"); 

//応用ですが、childで指定したパスに対してsetを使用することで独自のidをもったデータを保存することができます。
var messageDataStore = root.child("users"); 
var newUser = getNewUser();
messageDataStore.child(newUser.name).set({email : newUser.email, sex : newUser.sex});
//この操作では、ユーザー名をidとして/usersのデータストアに追加しています。
//child()を使用してパスを指定しています。
//set()の詳しい挙動はDataStoreのメソッドのリファレンスを御覧ください。
```
***


### get()
データストアにあるデータを取得するオブジェクトです。

#### 引数
>##### get(callback)
>###### callback(data) 
>>###### data
>>データストアにあるデータをプロパティにもつオブジェクトを返します。ただし、それに加え以下のプロパティが付属します。
>>
>>| タイプ  | 概要                                        |
>>|:--------|:--------------------------------------------|
>>|path     |エラーが生じた場合文字列が設定されます|
>>|id       |pushされたデータストアのid|
>

#### 戻り値
>指定したidのデータをオブジェクト形式で返します。

#### 使い方
```javascript

var user_data = new Object();
var user_name = "example_tarou"

//"users/basicData/example_tarou"というデータスアにあるユーザのデータを取得している例です。
milkcocoa.dataStore("users/basicDatat/" + user_name ).get(function(data){
	user_data.profile = data.profile;
	user_data.status = data.status;
});

```
***

### getPath()
現在のデータストアへのパスを取得するメソッドです。

#### 引数
>##### getPath()
>引数はありません。

#### 戻り値
>DataStoreオブジェクトへのパスをString形式で返します。

#### 使い方
```javascript

var path = dataStore.getPath();

```
***

### off()
detaStoreに登録されたイベントを解除します。

#### 引数
>##### off(event)
>###### event 
>登録を解除したいイベントを渡します。

#### 戻り値
>戻り値はありません。

#### 使い方
```javascript

dataStore.off('send');
//dataStore.on()で監視を始めた特定のデータストアへのイベントを解除することが出来ます。

```
***

### on()
データストアにイベントを登録するメソッドです。
子のデータストアに関する変更に関してもイベントを監視できます。
しかしrootは例外でルートのイベントを監視した際はルートに関する変更にのみ通知を行います。

#### 引数
>##### on(event, callback)
>###### event 
>イベントをstring形式で指定することができます。
>
>| タイプ  | 概要                                        |
>|:--------|:--------------------------------------------|
>|"push"   |データストアのプッシュイベントを監視します   |
>|"remove" |データストアへの削除のイベントを監視します   |
>|"send"   |データストアへののsendイベントを監視します   |
>|"set"    |データストアへのsetイベントを監視します      |
>###### callback(data)
>指定したいイベントに対するコールバックを設定できます。
>>###### pushに対するコールバック
>>| タイプ  | 概要                                        |
>>|:--------|:--------------------------------------------|
>>|error    |エラーが生じた場合文字列が設定されます|
>>|id       |pushされたデータストアのid|
>>|path     |pushされたデータストアへのパス|
>>|value    |pushされた値 |
>>###### removeに対するコールバック
>>| タイプ  | 概要                                        |
>>|:--------|:--------------------------------------------|
>>|error    |エラーが生じた場合文字列が設定されます|
>>|id       |removeされたデータストアへのid|
>>|path     |removeされたデータストアへのパス|
>>###### setに対するコールバック
>>| タイプ  | 概要                                        |
>>|:--------|:--------------------------------------------|
>>|error    |エラーが生じた場合文字列が設定されます|
>>|id       |setされたデータストアへのid|
>>|path     |setされたデータストアへのpath|
>>###### sendに対するコールバック
>>| タイプ  | 概要                                        |
>>|:--------|:--------------------------------------------|
>>|error    |エラーが生じた場合文字列が設定されます|
>>|id       ||
>>|path     ||
>>|value    ||




#### 戻り値
>戻り値はありません。

#### 使い方
```javascript

dataStore.on("push", function(data){
	addNewData(data.value, data.id);	
});

dataStore.on("set", function(data){
	updateData(data.id);	
});

dataStore.on("remove", function(data){
	removeData(data.id);	
});

//自分自身によるデータのプッシュ等もコールバックが呼ばれます。
dataStore.child("hoge").push(someData);

//またこのように子に対するイベントも監視の対象でコールバックが実行されます。
dataStore.child("hoge").push(someData);

//pushやset,remove自体にコールバックを設定し、なおかつデータストアのイベントを監視している場合
//どちらのコールバックも呼ばれますので気をつけてください。
dataStore.child("hoge").push(someData,function(data){addNewData(data)});

```
***

### parent()
親のデータストアを取得するメソッドです。

#### 引数
>##### parent()
>引数はありません。

#### 戻り値
>親のDataStoreオブジェクトを返します。

#### 使い方
```javascript

var parent = dataStore.parent();
//親のデータストアを取得します。

//このように親にイベント監視を行うことも出来ます。
dataStore.parent().on("push",function(data){
	addNewData(data.value, data.id);	
});

```
***

### push()
データストアに新しいデータを追加するメソッドです。

#### 引数
>##### push(object, callback)
>###### object
>データストアへプッシュするデータをオブジェクト形式で渡します。この時idというプロパティを指定することはできません。
>###### callback 
>プッシュが完了した際のコールバックを指定することができます。

#### 戻り値
>プッシュした時に生成されたidへのデータストアを返します。

#### 使い方
```javascript
var newData = { 
title : "hello",
content : "Let's Drink milk cocoa:)",
}
chatDataStore.push(newData);

newData = { 
title : "milkcocoa!",
content : "Why not:D",
id : 1 //idというプロパティはデータベース用に予約されており、使用しても登録時に上書きされます。
}
chatDataStore.push(data);
```
***

### query()
データストアからデータを取得するオブジェクトである、Queryオブジェクトを取得するメソッドです。

#### 引数
>##### query(condition)
>###### condition 
>検索条件をオブジェクトを用いて設定することができます。

#### 戻り値
>データの取得を行えるQueryオブジェクトを返します。Queryオブジェクトに関してはこちらを御覧ください。

#### 使い方
```javascript


var dataStore = milkcocoa('chatData/messages');
var query = dataStore.query();
//このように取得したオブジェクトを用いてデータの取得を行います。
query.limit(30);
query.done(function(data){
	makeList(data);		
});

//上記のデータの取得はメソッドチェーンを使用することでより簡潔に書くことが出来ます。
milkcocoa.dataStore('chatData/messages').query().limit(30).done(function(data){ makeList(data);});

//オブジェクトを用いて検索条件を指定することもできます。
//この例だとuserのstatusというプロパティで取得の条件を指定しています。
var basic_user;
var premium_user;

milkcocoa.dataStore('user').query({status:basic}).done(function(data){basic_user = data;});
milkcocoa.dataStore('user').query({status:premium}).done(function(data){premium_user = data;});

```
***

### remove()
データストアからデータを削除するメソッドです。

#### 引数
>##### remove(id)
>###### id
>削除したいデータストアのidを渡します。 

#### 戻り値
>戻り値はありません。

#### 使い方
```javascript

//データストアのデータをすべて削除するメソッドです。
dataStore.query().done(function(data){
	data.forEach(function(value){
		dataStore.remove(value.id);
	});
});

```
***

### root()
ルートのデータストアを取得することができます。

#### 引数
>##### root()
>引数はありません。

#### 戻り値
>rootのデータストアを返します。

#### 使い方
```javascript

//rootへのデータストアには以下のどちらの方法でもアクセスできます。
var root = milkcocoa.dataStore('/');
root = anyDataStore.root();

```
***


### set()
データストアのデータを編集、追加するメソッドです。
応用的な使用方法として独自のidを使用するpushのかわりとして使うことが出来ます。

#### 引数
>##### set(data)
>###### data 
>編集、追加するデータを引数として渡します。

#### 戻り値
>

#### 使い方
```javascript

//データの変更の例です。
var newMessage = 'hey jon!';
dataStore.query().limit(1).done(function(data){
	var id = data[0];	
	dataStore.child(id).set({message:newMessage});
});

//独自idをもったデータの追加の例です。
var myID = 'hogehoge';
dataStore.child(myID).set(newData);

```
***

### send()
データストアをにデータを保存しないデータの送信を行うことが出来ます。
このメソッドによって、同じデータストアのsendイベントを監視しているクライアントにデータを送信することが出来ます。
例えば対戦ゲームのそれぞれのオブジェクトの現在位置といった
データストアに保存する必要のないデータのやりとりといった使用方法があります。

#### 引数
>##### send(object)
>###### object
>相手に送りたいオブジェクトを渡すことができます。

#### 戻り値
>戻り値はありません。

#### 使い方
```javascript

currentPosition = {
	x:getX(),
	y:getY()
};

//現在dataStoreのsendイベントを監視しているユーザにデータを送ることが出来ます。
//ただし、データストにデータは保存されません。
dataStore.send(currentPosition);

```
***


## Query
Queryオブジェクトはデータを取得するメソッドです。
Queryオブジェクトを発行したDataStore以下にあるidをもつデータストアを取得することが出来ます。
メソッドチェーンを使用することで細かく取得条件を指定し、doneというメソッドを使用することデータの取得を行います。

###メソッド一覧

|メソッド           |詳細                                                                               |
|:------------------|:----------------------------------------------------------------------------------|
| done()            | データストアからデータの取得を行います。                      |
| limit()           | 取得件数に制限をかけます。                                            |
| skip()            | 読み飛ばすデータを指定します。                              |
| seort()            | 指定した要素でデータを降順にソートします。                                  |
***

### done()
データの取得を開始するメソッドです。追加された検索条件を元にデータストアからデータを取得し、指定したコールバック関数に渡すことが出来ます。

#### 引数
>##### done(callback)
>###### callback(data)
>データの取得が完了した際に呼ばれるコールバックを指定します。コールバックの引数に取得したデータを含むオブジェクトが渡されます。
>>###### data
>>データを配列形式で取得することが出来ます。


#### 戻り値
>戻り値はありません。

#### 使い方
```javascript

//データが取得された際にdoneに渡したコールバックが呼ばれます。
dataStore.query().done(function(data){ makeList(data);});

```
***

### limit()
データの取得数の制限を追加するメソッドです。

#### 引数
>##### limit(number)
>###### number 
>制限する数を指定します。

#### 戻り値
>条件が追加されたQueryオブジェクトを返します。

#### 使い方
```javascript

milkcocoa.dataStore('message').query().limit(30).done(function(data){ makeList(data);});
//最新30件のメッセージを取得します。

```
***


### skip()
指定した場所のデータを読み飛ばす条件を追加するメソッドです。

#### 引数
>##### skip(index)
>###### index 
>データの取得の際、index番目のオブジェクトがスキップされます。

#### 戻り値
>条件が追加されたQueryオブジェクトを返します。

#### 使い方
```javascript
var mydata;
milkcocoa.dataStore('user').query().skip(1).done(function(data){ mydata = data;});
//最初の要素を読み飛ばします。
```
***

### sort()
指定した要素でデータをソートする条件を追加するメソッドです。

>##### sort(attribute, mode)
>###### attribute 
>ソートに使用するプロパティをstringで指定します。
>######  mode
>ソートの昇順、降順を指定します。
>
>| タイプ  | 概要                                        |
>|:--------|:--------------------------------------------|
>|"asc"       |昇順でソートします。|
>|"desc"|降順でソートします。|
>
>

#### 戻り値
>条件が追加されたQueryオブジェクトを返します。

#### 使い方
```javascript

var nameList;
//名前を昇順で取得しています。
dataStore.child('users').query().sort('name','desc').done(function(data){nameList = data});

```
***
