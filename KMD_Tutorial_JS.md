#milkcocoaをつかってチャットを作ろう！
今回チュートリアルとしてMilkcocoaを使って**リアルタイムで動くチャットアプリケーション**を作ってみましょう。
このチュートリアルを通してMilkcocoaの使い勝手の良さやスピードを実感できるでしょう。
今回チュートリアルでは教材として[このファイル](link)を使います。これははcssやhtmlが書かれているチャットアプリケーションの雛形です。ここにあなた自身の手でのソースコードを書いてmilkcocoaの使い方を学びながらチャットアプリケーションを完成させてみましょう。
尚このチュートリアルはJavascriptの知識を前提としており、UI作成に関してはjQueryを使用しています。またチュートリアルにかかる時間は30分程度です。それでは早速始めましょう！

##前準備
1. Milkcocoaに[サインアップ](サインアップのWikiのURL)しましょう
2. Milkcocoaにログインして[新しいアプリケーションを作りましょう](アプリケーションの作り方のwikiへのリンク)
3. [ここ](linkたぶんgit)から、必要なファイルをクローンまたはダウンロードしてください。

さて、今からmilkcocoa_tutorial/script/chat.jsを編集してチャットアプリケーションをつくっていきます。それでは始めましょう。

##DataStoreオブジェクトを取得する
MilkcocoaのデータはDataStoreというオブジェクトを介して操作されます。DataStoreオブジェクトはデータの操作から他人の操作の通知まで行い、あたかもそのオブジェクトが本物のデータストアのように扱うことが出来ます。

Milkcocoaのインスタンスをつくります。この際"app id"というものが必要で、これはmilkcocoaを使用するアプリケーションに割り振られる固有のidです。**このインスタンスを作ることでmilkcocoaのサーバーとこのチャットアプリケーションの接続が確立されます。**接続が確立するとコンソールに"connected"の表示がされます。
```Javascript
var milkcocoa = new MilkCocoa("https://app_id.mlkcca.com");
//app_idはmilkcocoaでアプリを登録した際にこちらから配信するIDです。
```

MilkcocoaのインスタンスからDataStoreオブジェクトを取得します
```Javascript
var chatDataStore = milkcocoa.dataStore("chat");
//milkcocoaからDataStoreを取得します
```
これで無事にDataStoreオブジェクトを取得することができました。これを使ってデータの送受信を行っていきましょう。

##チャットにメッセージを投稿する
データを投稿するpostメソッドを実装します。
```Javascript
function post() {
	//メッセージが空だったらなにもしない
	if($("#content").val() == "") return;
	//"chat"データストアにメッセージをプッシュする
	chatDataStore.push({
		message : escapeHTML($("#content").val()),
		date : new Date().getTime()
	});
	//投稿テキストボックスを空にする
	$("#content").val("");
}
```
データストアにデータをプッシュするにはDataStoreのメソッドであるpush関数を使います。

データを送信し、保存するためのコーディングはたったのこれだけです！それでは記念すべき初めてのメッセージを呟くべく、ブラウザでchat.htmlを開いてみて、メッセージを早速投稿してみましょう。
まだ、データを取得する機能を実装していないのでブラウザ上ではメッセージが反映されてはいませんが、データストアにデータは保存されています。早速milkcocoaにログインしてアプリケーションの状況を見てみましょう。

![post_test_on_milkcocoa](image_path/post_test_on_milkcocoa.png)

ちゃんと投稿が反映されていますね！！

##チャットのメッセージを取得する
チャットのページを再度読み込みなおしてみるとわかると思いますが、今の状態では投稿したメッセージを取得することができていません。
早速取得するメソッドを実装してみましょう！

以下のコードを打ち込んでチャットアプリケーションを開いてみましょう。データが取得されるようになったのがわかりますね。
```Javascript
//4."message"データストアからメッセージを取ってくる
chatDataStore.stream({}).size(20).sort("desc").next(function(err, data) {
	for(var i=0;i < data.length;i++) {
		renderMessage(data[i]);
		//renderMessageは{massage:内容,date:日付}が含まれるオブジェクトを渡すとdomに新しくメッセージを追加するメソッドです。
	}
});
```
データストアからのデータの取得はStreamオブジェクトを用いて行います。
StreamオブジェクトはDataStoreのメソッドであるstream関数で取得することができ、Streamオブジェクトを用いて柔軟なデータの取得を行えます。例えば、今つくっているチャットアプリケーションのデータの取得を30件までに抑えたいときはこう書くことができます。
```Javascript
chatDataStore.stream().size(30).next(callback_function);
```
Queryオブジェクトのデータの条件を指定する関数はいずれも自身への参照を返すため、検索条件を好きなように追加することができます。
```Javascript
var newStream = chatDataStore.stream();
newStream.size(30);
newStream.sort("desc"); //もちろん必要に応じて追加していくこともできます。
newStream.next(callback);//doneを呼ぶことでデータの取得を行います。
```

###リアルタイムで更新を反映する
さて、ここまででチャットアプリケーションに必要なデータの保存や取得の実装は殆ど終わりました。あとはチャットをリアルタイムに更新する機能を実装すればチャットアプリは完成です。早速実装してみましょう。
```Javascript
chatDataStore.on("push", function(callback) {
	renderMessage(event.value);
	//callback.valueにプッシュされたデータが格納されています。
});
```
DataStoreにはデータストアの変更に対してイベントリスナを登録することができます。この場合、DataStoreオブジェクトはチャットデータストアに行われるpushの監視を行っており、データストアが更新されるたびにrenderMessageを行いリアルタイムにチャットを更新しています。

###完成!!
お疲れ様です！これでチャットアプリケーションは完成です。これらのファイルをこのままwebにアップロードするだけであなたのオリジナルチャットアプリケーションが動き出します！
