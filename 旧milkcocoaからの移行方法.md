# 旧milkcocoaからの移行方法

milkcocoaが新バージョンに移行します。それにともないβ版での新規アプリ作成は４月末で終了し、β版で作られたアプリは５月末にて削除されます。お手数おかけして申し訳ございませんが新バージョンへの移行をお願い致します。

JavaScript SDKでの旧milkcocoaからの移行方法を示します。
新バージョン{新バージョンのURL}で新しくアプリを作る必要があります。新しいapp idが発行されます。β版のデータを引き継ぐことは出来ませんので、ご了承ください。

## スクリプトタグ

スクリプトタグが変更になります。

### 旧milkcocoa

    <script"src="http://cdn.mlkcca.com/v0.2.x/milkcocoa.js"></script>

### cocoabox

    <script"src="http://cdn.mlkcca.com/v2.0.0/dev/milkcocoa.js"></script>

## Query

query機能は廃止されます。かわりにstreamを利用してください。streamではデータを降順または昇順に任意の数ずつ取得することが出来ます。

### 旧milkcocoa

```
var milkcocoa = new MilkCocoa("https://{appid}.mlkcca.com");
milkcocoa.dataStore("path").query({}).limit(10).done(function(elems) {
 console.log(elems);
});
```

### cocoabox

```
var milkcocoa = new MilkCocoa("https://{appid}.mlkcca.com");
milkcocoa.dataStore("path").stream().size(10).next(function(err, elems) {
 console.log(elems);
});
```

## アカウント周り

旧milkcocoaでのaddAccount関数とlogin関数は廃止されました。今後は[authrocket](https://authrocket.com/)と連携することでアカウント機能を実現します。cocoaboxではgetCurrentUser関数とlogout関数を引き継ぎます。また新たにloginWithToken関数を追加しました。loginWithToken関数では、JWT(Json-Web-Token)を利用してログインを実現します。トークンにはuidというパラメータが必要です。authrocketのauthenticate関数によって得たトークンを利用して、milkcocoa.loginWithTokenを呼び出してください。
