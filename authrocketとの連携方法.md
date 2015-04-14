認証機能の実装には[authrocket](https://authrocket.com/)を使用してください。
realmsでJWT (JSON web tokens)-JWT secretの項目にてpassphraseを登録してください。

'''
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
'''