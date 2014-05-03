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
>---
>######host
>MilkCocoaのデータストアのホストへのURLをStrigとして渡します。ホストサーバーへのURLはhttps://app-id.mlkcca.com となっており、app-idはそれぞれのアプリに固有のIDで、アプリケーションの作成の時に取得できます。app_idの取得やサインアップに関してはgetting startedを御覧ください。
>######callback(任意)
>callback関数を設定することができます。callbackの引数は

####戻り値
正しいAppIDを渡した場合、戻り値としてホストとの通信が確立しているMilkCocoaのインスタンスを取得することができます。このインスタンスを使ってデータストアとの通信やログイン機能を使うことができます。

####使い方
```Javascript
    var milkcocoa = new MilkCocoa('https://app-id.mlkcocoa.com);
```
***


### dataStore()
DataStoreオブジェクトを取得します。このDataStoreオブジェクトを介してデータストアを操作することができます。
####引数
>#####dataStore(path)
>---
>######path
>データストアへのパスを指定できます。/を用いてrootのデータストアから相対的にデータストアを指定することができます。現時点では存在していないパスへのデータストアオブジェクトも作成が可能であり、データストアにデータを保存することでそのデータストアへのパスが作成されます。

####戻り値
>指定したパスへのDataStoreオブジェクトを返します。

**使い方**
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

**parameters**

email, password, option, callback

**return**

none

***

### signIn

**parameters**

email, password, option, callback

**return**

none

***

### signOut

**parameters**

callback

**return**

none

***

### getCurrentUser

**parameters**

callback

**return**

none


***

## DataStore

###メソッド一覧

|メソッド |詳細                                                                       |
|:------------------|:----------------------------------------------------------------------------------|
| child()           | 子のパスを指定します。  |
| get()             |   |
| getPath()         |   |
| off()             |   |
| on()              |   |
| parent()          |   |
| push()            |   |
| query()           |   |
| remove()          |   |
| root()            |   |
| set()             |   |
| send()            |   |



### child
子のDataStoreを取得するメソッドです。
**parameters**

path

**return**

DataStore

**examples**
```Javascript
    var roomDataStore = milkcocoa.dataStore('room');
    var messageDataStore = ds.child('room id').child('messages');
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

### get

**parameters**

callback

**return**

none

***

### set

**parameters**

element, callback

**return**

none

***

### remove

**parameters**

callback

**return**

none

***

### send

**parameters**

element

**return**

none

***

### on

**parameters**

event, callback

**return**

none

***

### off

**parameters**

event

**return**

none


***

## Query

### sort

**parameters**

sort key

**return**

Query

***

### desort

**parameters**

sort key

**return**

Query

***

### limit

**parameters**

limit

**return**

Query

***

### skip

**parameters**

skip

**return**

Query

***

### done

**parameters**

callback

**return**

none
