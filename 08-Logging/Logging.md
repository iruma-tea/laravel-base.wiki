# 8.ロギングについて
**チャネル**とはログの設定に名前を付けたものである。  
ドライバには次のような種類がある。  

|名前|説明|
|:---|:---|
|single|単一のファイルにログファイルを作成する|
|daily|日単位でログファイルを作成する|
|null|ログを出力しない|
|slack|チャットツールSlackにログを出力する|
|syslog|システムログに出力する|
|stack|複数のチャネルを指定するためのチャンネル|

## 8.1. Logファサード
自分でログを出力するには**Log**ファサードを使用する。書籍詳細画面にアクセスされた際に、  
ログを出力するようにしてみる。　  
Logファサードにはログレベルに合わせて以下のメソッドが用意されている。  

|メソッド|説明|
|:---|:---|
|Log::emergency($log)|$logをemergencyレベルで出力する|
|Log::alert($log)|$logをalertレベルで出力する|
|Log::critical($log)|$logをcriticalレベルで出力する|
|Log::error($log)|$logをerrorレベルで出力する|
|Log::warning($log)|$logをwarningレベルで出力する|
|Log::notice($log)|$logをnoticeレベルで出力する|
|Log::info($log)|$logをinfoレベルで出力する|
|Log::debug($log)|$logをdebugレベルで出力する|
