#イントロダクション
今回チュートリアルとしてMilkcocoaを使って**ログイン機能をもったリアルタイムで動くチャットアプリケーション**を作ってみましょう。
このチュートリアルを通してMilkcocoaの使い勝手の良さやスピードを実感できるでしょう。
今回チュートリアルでは教材として[このファイル](link)を使います。これははcssやhtmlが書かれているチャットアプリケーションの雛形です。ここにあなた自身の手でのソースコードを書いてmilkcocoaの使い方を学びながらチャットアプリケーションを完成させてみましょう。
尚このチュートリアルはJavascriptの知識を前提としており、UI作成に関してはjQueryを使用しています。またチュートリアルにかかる時間は30分程度です。それでは早速始めましょう！

##前準備
1. Milkcocoaに[サインアップ](サインアップのWikiのURL)しましょう
2. Milkcocoaにログインして[新しいアプリケーションを作りましょう](アプリケーションの作り方のwikiへのリンク)
3. [ここ](linkたぶんgit)から、必要なファイルをクローンまたはダウンロードしてください。

さて、今からmilkcocoa_tutorial/script/chat.jsを編集してチャットアプリケーションをつくっていきます。それでは始めましょう。

#データの取得と更新
MilkcocoaのデータはDataStoreというオブジェクトを介して操作されます。DataStoreオブジェクトはデータの操作から他人の操作の通知まで行い、あたかもそのオブジェクトが本物のデータストアのように扱うことが出来ます。今回はそのDataStoreオブジェクトを使いチャットアプリケーションの為に必要なデータの保存と取得の枠組みをつくります。

##DataStoreオブジェクトを取得する

Milkcocoaのインスタンスをつくります。この際"app id"というものが必要で、これはmilkcocoaを使用するアプリケーションに割り振られる固有のidです。（もう少し説明入れます）
```Javascript
var milkcocoa = new MilkCocoa("https://app_id.mlkcca.com");
//app_idはmilkcocoaでアプリを登録した際にこちらから配信するIDです。
```

このMilkcocoaインスタンスはDataStoreオブジェクトの取得や、ユーザーのログインやログアウトなどを管理するオブジェクトです。Milkcocoaオブジェクトの説明はのちのち行います。

MilkcocoaオブジェクトからDataStoreオブジェクトを取得します
```Javascript
var messageDataStore = milkcocoa.dataStore("message");
//milkcocoaからDataStoreを取得します
```

それでは記念すべき初めてのメッセージを呟くべく、post関数を実装していきます。
```Javascript
function post() {
	if($("#content").val() == "") return;

	//"chat"データストアにメッセージをプッシュする
	messageDataStore.push({
		content : escapeHTML($("#content").val()),
		date : new Date().getTime()
	}, function(e) {
		$("#content").val("");
		//console.log("Message \"" + e.value.content + "\" is successfully pushed. The id is " + e.id + " and the path to this     data is " + e.path);
	});
}
```
データストアにデータをプッシュするにはdataStoreオブジェクトのメンバ関数(?)であるpush(object,callback)使います。
引数のobjectには任意のオブジェクトを入れることができ、callbackでは引数としてエラーやプッシュしたデータの情報などを受け取ることができます。（詳しくはAPIリファレンスを御覧ください）
