# auth0

[サンプルコード](https://github.com/milk-cocoa/document/tree/master/examples/auth-auth0)

auth0のダッシュボードのClient Secretにパスフレーズを貼付けます。

# authrocket

認証機能の実装には[authrocket](https://authrocket.com/)を使用してください。

* milkcocoaの管理画面を開いてください。設定タブにてPassphraseのrevokeをしてください。authrocketのrealmsでJWT (JSON web tokens)-JWT secretの項目にてpassphraseを登録してください。
* authrocketのJWTについては[Login tokens](https://authrocket.com/docs/jwt_login_tokens)もご覧ください。
* Auth Providersの設定にて、"Enable hosted and authrocket.js logins"と"Enable hosted and authrocket.js signups"にチェックを入れてください。
* Connected Appsにてアプリケーションを作ってください。

```
            $("#login").click(function() {
                AuthRocket.setInstanceUrl("https://milkcocoa-test.e1.loginrocket.com/v1/");
                AuthRocket.authenticate({
                    username: "username",
                    password: "password"
                }, function(e) {
                    milkcocoa.authWithToken(e.token, function(err, user){
                        console.log(user);
                    });
                });
            });
```