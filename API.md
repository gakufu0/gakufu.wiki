# サーバーAPI
|API|メソッド|Content-Type|リクエスト|レスポンス|説明|
|:-----------|:-----------|:-----------|:-----------|:-----------|:-----------|
|/music/|GET|application/json|N/A|json{[]music...}|登録されている楽譜をすべて返します。おおくなってくるとやばそうです。|
|/music/|POST|application/json|json{<br>music_name:str,<br>content:○○,<br>description:str,<br>tag:str<br>}|200 or 404|楽譜を投稿します。| 
|/music/new/|GET|application/json|N/A|json{[]music...}|登録されている楽譜を新着順に100個返します。|
|/tag/[:guid]/|GET|application/json|N/A|json{[]music...}|[:guid]に該当する楽譜を100個返します。|
|/[:userid]/follow/|GET|application/json|N/A|json{follow}|[:userid]に該当するユーザーがフォローしているアカウントをすべて返します|
|/[:userid]/follower/|GET|application/json|N/A|json{follower}|[:userid]に該当するユーザーがフォローされているアカウントをすべて返します|
|/[:userid]/notice/|GET|application/json|N/A|json{notification}|[:userid]に該当するユーザーに対する通知を30件まで取得します。|
|/[:userid]/history/|GET|application/json|N/A|json{histroy}|[:userid]に該当するユーザーの履歴を20件まで取得します。|
|/[:userid]/creating|GET|application/json|N/A|json{[]creating...}|[:userid]に該当するユーザーの履歴を20件まで取得します。|