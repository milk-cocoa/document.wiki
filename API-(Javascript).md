##MilkCocoa
MilkCocoaはMilkCocoaを使用するに当たって不可欠なオブジェクトですが、このオブジェクトで直接データのやり取りは行いません。
MilkCocoaオブジェクトは、コネクションの確立、ユーザーのログイン機能やデータとのやりとりをするDataStoreオブジェクトの発行等アプリのマネージャーのように働きます。

###メソッド一覧

|メソッド |詳細                                                                       |
|:------------------|:-------------------------------------------------------------------------------|
| new Milkcocoa()   |データストアへの接続を確立し、通信に使うMilkCocoaのインスタンス取得します。          |
| auth()            |データストアにアクセスする権限を設定します                                          |
| addAccount()      |新しいログインアカウントを作成します。                                             |
| dataStore()       |データストアとの通信を行うDataStoreオブジェクトを取得します。                        |
| getCurrentUser()  |現在ログインしているユーザの情報を取得します。                                      | 
| login()           |ログインの処理を行います。                                                       |
| logout()          |ログアウトの処理を行います。                                                      |
***

### new MilkCocoa()
MilkCocoaのインスタンスを作ることで、コネクションを確立することができます。DataStoreの取得やログイン機能等もこのインスタンスを通して行います。

####引数
>#####new MilkCocoa(host,callback)
>######host
>MilkCocoaのデータストアのホストへのURLをStrigとして渡します。ホストサーバーへのURLはhttps://app-id.mlkcca.com となっており、app-idはそれぞれのアプリに固有のIDで、アプリケーションの作成の時に取得できます。app_idの取得やサインアップに関してはgetting startedを御覧ください。
>######callback(任意)
>callback関数を設定することができます。callbackの引数は

####戻り値
正しいAppIDを渡した場合、戻り値としてホストとの通信が確立しているMilkCocoaのインスタンスを取得することができます。このインスタンスを使ってデータストアとの通信やログイン機能を使うことができます。

####使い方
```Javascript
    var milkcocoa = new MilkCocoa('https://app-id.mlkcocoa.com');
```
***

### dataStore()
DataStoreオブジェクトを取得します。このDataStoreオブジェクトを介してデータストアを操作することができます。

####引数
>#####dataStore(path)
>######path
>データストアへのパスを指定できます。/を用いてrootのデータストアから相対的にデータストアを指定することができます。現時点では存在していないパスへのデータストアオブジェクトも作成が可能であり、データストアにデータを保存することでそのデータストアへのパスが作成されます。

####戻り値
>指定したパスへのDataStoreオブジェクトを返します。

####使い方
```Javascript
```Javascript
    //"chat/message"を扱うデータストアを作ります。
    var messageDataStore = milkcocoa.dataStore("chat/message");
    
    //rootへのパスはこのように取得することができます
    var root = milkcocoa.dataStore("/");
    var root2 = milkcocoa.dataStore("");
    var this_should_be_true = root.getPath() == root2.getPath(); //"/"と""どちらでもrootへのアクセスが可能です。
    
    //DataStoreのchildを使用することで、chat/Messageへこのようにアクセスすることもできます。
    var messageDataStore = root.child("chat").child("message");
```
***

### addAccount
アプリケーションで使うログインアカウントを新しく作成することができます。アカウントはそれぞれ24文字のハッシュ値をidとして持ちます。



## DataStore

###メソッド一覧

|メソッド           |詳細                                                                               |
|:------------------|:----------------------------------------------------------------------------------|
| child()           | 子へのパスを指定することで新しいデータストアを取得できます。                      |
| get()             | IDを渡すことで子をひとつだけ取得することができます。                              |
| getPath()         | データストアへのパスをStringとして取得できます。                                  |
| off()             | データストアへのイベントを削除します。                                            |
| on()              | データストアへのイベントを登録します。                                            |
| parent()          | データストアへの親であるパスをStringとして取得します。                            |
| push()            | データストアに新しくデータを追加します。                                          |
| query()           | データストアからデータを取得します。                                              |
| remove()          | データストアからデータを削除します。                                              |
| root()            | データストアへのルートへのパスをStringとして取得できます                          |   
| set()             | データストアのデータを変更します。                                                |
| send()            |                                                                                   |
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
	//set()の詳しい挙動はDataStoreのメソッドのリファレンスを御覧ください。
```
***


### get()
子のdatastoreを取得するメソッドできます。もし指定した子が存在しない場合は子が自動で生成され、その子のdatastoreオブジェクトを取得することができます。
また応用的な手法ですがsetメソッドと組み合わせてidを自分で指定する事もできます。

#### 引数
>##### get(id)
>###### id
>データストアのidを指定します。

#### 戻り値
>指定したidのデータをオブジェクト形式で返します。

#### 使い方
```javascript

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

```
***

### on()
データストアにイベントを登録するメソッドです。

#### 引数
>##### on(event, callback)
>###### event 
>イベントをstring形式で指定することができます。
>
>|タイプ|概要                                            |
>|:--------|:--------------------------------------------|
>|"push"   |データストアのプッシュイベントを監視します   |
>|"remove" |データストアへの削除のイベントを監視します   |
>|"send"   |データストアへののsendイベントを監視します   |
>|"set"    |データストアへのsetイベントを監視します      |
>###### callback 
>指定したいイベントに対するコールバックを設定できます。

#### 戻り値
>戻り値はありません。

#### 使い方
```javascript

```
***

### parent()
親のデータストアを取得するメソッドです。

#### 引数
>##### parent()
>引数はありません。

#### 戻り値
>親のデータストアオブジェクトを取得することができます。

#### 使い方
```javascript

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
>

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
        id : 1 //idというプロパティはデータベース用に予約されており、使用するとエラーになります。
    }
    chatDataStore.push(data);
```
***

### query()
データストアからデータを取得するオブジェクトである、Queryオブジェクトを取得するメソッドです。

#### 引数
>##### query(condition)
>###### condition 
>検索条件を設定することができます。

#### 戻り値
>データの取得を行えるQueryオブジェクトを返します。Queryオブジェクトに関してはこちらを御覧ください。

#### 使い方
```javascript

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

```
***


### set()
データストアのデータを編集、追加するメソッドです。

#### 引数
>##### set(id)
>###### id 
>編集、追加するデータのidを指定します。

#### 戻り値
>

#### 使い方
```javascript

```
***


### query()
#### 引数
>##### a(b)
>###### b
>

#### 戻り値
>

#### 使い方
```javascript

```
***


### send()
#### 引数
>##### a(b)
>###### b
>

#### 戻り値
>

#### 使い方
```javascript

```
***



### push
データストアにデータを保存するメソッドです。オブジェクトをそのままデータとして保存することができます。
**注意**
保存するオブジェクトにidという名前のプロパティを含めることはできません。
**parameters**

element, callback

**return**

none

**examples**
```Javascript
    var newData = { 
        title : "hello",
        content : "Let's Drink milk cocoa:)",
    }
    chatDataStore.push(newData);
    
    newData = { 
        title : "milkcocoa!",
        content : "Why not:D",
        id : 1 //idというプロパティはデータベース用に予約されており、使用するとエラーになります。
    }
    chatDataStore.push(data);
```
***

### query
データストアからデータを取得るためのQueryオブジェクトを取得するメソッドです。
**parameters**

query

**return**

Query

**examples**
```Javascript
    //Queryオブジェクトはデータの取得の為につかいます。
    var query = chatDataStore.query({});
    query.sort()
    query.done(callback);    
    //このように一行で書くこともできます。
    chatDataStore.query({}).limit(10).done(callback);
```
Queryの使用法は[Query](Queru)を御覧ください。
***


