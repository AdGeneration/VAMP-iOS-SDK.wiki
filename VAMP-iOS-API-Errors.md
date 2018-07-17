#### VAMP.VAMPError
|コード|内容|発生条件|
|---|---|---|
|VAMPErrorCodeUnknown|不明なエラー|起動元アプリと接続できなくなりました。|
|VAMPErrorCodeServerError|サーバー間通信エラー|アドジェネのサーバーでエラーが発生しているので、お問合せください。広告枠IDを存在しないものにすると発生します。|
|VAMPErrorCodeNoAdnetwork|配信可能なアドネットワークがない|アドジェネ管理画面でアドネットワークの配信がONになっていない、またはEU圏からのアクセスの場合（GDPR）発生します。|
|VAMPErrorCodeNeedConnection|通信不通|ネットワークに接続できない状況（電波状況が悪い、機内モードなど）です。電波状況をご確認ください。|
|VAMPErrorCodeMediationTimeout|タイムアウト|アドネットワークSDKから返答が得られず、１５秒経過した場合発生。デフォルト１５秒ですが、setMediationTimeoutで秒数を変更（５秒〜６０秒）できます。|
|VAMPErrorCodeUserCancel|ユーザ都合の途中終了|AdMobなどで動画を途中でキャンセルできる場合に発生します。|
|VAMPErrorCodeNoAdStock|広告在庫が無し|在庫が無いので、再度loadをしてもらう必要があります。連続で発生する場合、時間を置いてからloadをする必要があります。フリクエンシーキャップにかかっている場合があります。|
|VAMPErrorCodeNotSupportedOsVersion|非対応OSバージョン|対応していないOSのバージョンなので、ダイアログでユーザーに広告機能が使えない旨の通知をしてください。|
|VAMPErrorCodeNotLoadedAd|広告のロードが完了していないときに表示しようとした|広告のロードが完了した後気にshowメソッドを実行してください。|
|VAMPErrorCodeAdnetworkError|アドネットワークにてエラーが発生した|アドネットワーク側でエラーが発生しました。|
|VAMPErrorCodeInvalidParameter|パラメータが不正|不正なパラメータが設定されています。広告枠IDまたはActivityが不正です。|
|VAMPErrorCodeFrequencyCapped|フリークエンシーキャップ|設定した視聴回数以上動画を視聴しました。setFrequencyCapで設定した時間以上待てばキャップが解除されます。|
***
