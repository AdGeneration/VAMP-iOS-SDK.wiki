#### VAMP.VAMPError
|コード|内容|発生条件|
|---|---|---|
|VAMPErrorCodeUnknown|不明なエラー|起動元アプリと接続できなくなりました。|
|VAMPErrorCodeServerError|サーバー間通信エラー|アドジェネのサーバーでエラーが発生しているので、お問合せください。|
|VAMPErrorCodeNoAdnetwork|配信可能なアドネットワークがない|アドジェネ管理画面でアドネットワークの配信がONになっていない、またはEU圏からのアクセスの場合（GDPR）、または広告枠IDを存在しないものにすると発生します。|
|VAMPErrorCodeNeedConnection|通信不通|ネットワークに接続できない状況（電波状況が悪い、機内モードなど）です。電波状況をご確認ください。機内モード（設定＞Wi-FiをOFFになっていること）で、loadすると発生します。|
|VAMPErrorCodeMediationTimeout|タイムアウト|アドネットワークSDKから返答が得られず、１５秒以上経過すると発生。デフォルト１５秒ですが、setMediationTimeoutで秒数を変更（５秒〜６０秒）できます。|
|VAMPErrorCodeUserCancel|ユーザ都合の途中終了|RTBやAdMobで、動画視聴を途中でキャンセルすると発生します。※RTBはキャンセル機能使用時のみ。[動画説明](https://youtu.be/3Rqspd8aZO4)|
|VAMPErrorCodeNoAdStock|広告在庫が無い|在庫無し、またはフリクエンシーキャップにかかっている場合があります。UnityAds管理画面で配信状態OFFに設定すると在庫無し状態にできる。|
|VAMPErrorCodeNotSupportedOsVersion|非対応OSバージョン|対応していないOSバージョンなので、ダイアログでユーザーに広告機能が使えない旨の通知をしてください。|
|VAMPErrorCodeNotLoadedAd|広告のロードが完了していないときにshowで広告を表示しようとした|isReadyで広告表示できるか確認してからshowメソッドを実行してください。load後、vampDidReceiveの通知を受け取る前にshowを実行すると発生。|
|VAMPErrorCodeAdnetworkError|アドネットワークにてエラーが発生した|アドネットワーク側でエラーが発生しました。|
|VAMPErrorCodeInvalidParameter|パラメータが不正|不正なパラメータが設定されています。placementIdを空にすると発生します。|
|VAMPErrorCodeFrequencyCapped|フリークエンシーキャップ|アドジェネ動画リワードのキャップ制限にかかりました。setFrequencyCapで設定した時間まで待つことでキャップが解除されます。[動画説明](https://youtu.be/hCnCHPrhQ9U)|
***
