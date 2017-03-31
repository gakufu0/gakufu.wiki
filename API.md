# サーバーAPI
|API|メソッド|Content-Type|リクエスト|レスポンス|説明|
|:-----------|:-----------|:-----------|:-----------|:-----------|:-----------|
|/music/|GET|application/json|N/A|json{[]music...}|登録されている楽譜をすべて返します。おおくなってくるとやばそうです。|
|/music/|POST|application/json|json{music_name:str,<br>}|||