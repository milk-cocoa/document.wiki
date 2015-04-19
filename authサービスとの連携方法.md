# auth0

[auth0](https://auth0.com/)に登録してください。
アプリのダッシュボードのClient Secretにパスフレーズを貼付けます。

[サンプルコード](https://github.com/milk-cocoa/document/tree/master/examples/auth-auth0)

# authrocket

[authrocket](https://authrocket.com/)に登録してください。

* milkcocoaの管理画面を開いてください。設定タブにてPassphraseのrevokeをしてください。authrocketのrealmsでJWT (JSON web tokens)-JWT secretの項目にてパスフレーズを登録してください。
* authrocketのJWTについては[Login tokens](https://authrocket.com/docs/jwt_login_tokens)もご覧ください。
* Auth Providersの設定にて、"Enable hosted and authrocket.js logins"と"Enable hosted and authrocket.js signups"にチェックを入れてください。
* Connected Appsにてアプリケーションを作ってください。

[サンプルコード](https://github.com/milk-cocoa/document/tree/master/examples/auth-authrocket)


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