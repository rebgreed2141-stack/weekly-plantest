iPhone通信テスト専用アプリです。本番アプリとは別フォルダーで使ってください。

置き場所例：
Mserver\apps\weekly-planip-debug

同梱の server.js は Mserver\server.js として上書きしてください。

テスト後に見るログ：
Mserver\logs\access.log
Mserver\logs\headers.log
Mserver\logs\request-body.log
Mserver\logs\response.log
Mserver\logs\error.log
Mserver\logs\client.log

テスト手順：
1. server.js を上書き
2. weekly-planip-debug フォルダーをアプリとして公開
3. iPhoneで通信テスト版を開く
4. 受信・送信を1回ずつ実行
5. logsフォルダーを確認
