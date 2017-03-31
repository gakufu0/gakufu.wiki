# サーバーAPI
|API|メソッド|Content-Type|リクエスト|レスポンス|説明|
|:-----------|:-----------|:-----------|:-----------|:-----------|:-----------|
|/music/|GET|application/json|N/A|json{[]music...}|登録されている楽譜をすべて返します。おおくなってくるとやばそうです。|
|/music/|POST|application/json|json{<br>music_name:str,<br>content:○○,<br>description:str,<br>tag:str<br>}|200 or 404|楽譜を投稿します。| 