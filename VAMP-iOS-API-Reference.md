Version： v1.3.0

対応OS： 8.0以降
## API Reference
- VAMP Class
    - Methods
        - [setTestMode](#settestmode)
        - [isTestMode](#istestmode)
        - [setDebugMode](#setdebugmode)
        - [isDebugMode](#isdebugmode)
        - [setMediationTimeout](#setmediationtimeout)
        - [SDKVersion](#sdkversion)
        - [setPlacementId](#setplacementid)
        - [SDKVersion](#sdkversion)
        - [SupportedOSVersion](#supportedosversion)
        - [isSupprtedOSVersion](#issupportedosversion)
        - [initializeAdnwSDK](#initializeadnwsdk)
        - [getCountryCode](#getcountrycode)
        - [load](#load)
        - [isReady](#isready)
        - [show](#show)
- VAMPDelegate Protocol
    - Callback Methods
        - [vampDidReceive](#vampdidreceive)
        - [vampDidComplete](#vampdidcomplete)
        - [vampDidClose](#vampdidclose)
        - [vampDidFail](#vampdidfail)
        - [vampDidExpired](#vampdidexpired)
- Advanced Listner
    - [vampLoadStart](#vamploadstart)
    - [vampLoadResult](#vamploadresult)

***
### Methods

#### setTestMode
~~~objective-c
+ (void)setTestMode:(BOOL)enableTest;
~~~
収益が発生しないテスト広告が配信されるようになります。

ストアに申請する際はコメントアウトかfalseに設定してください。

各アドネットワークのテストモードと連動します。（対象: AdMob、AppLovin、FAN、maio、nend、UnityAds）

在庫切れにはなりませんが、AppLovin、UnityAdsのみフリクエンシーキャップが掛かります。

デフォルトはNO。RTB案件は配信されません。
***

#### isTestMode
~~~objective-c
+ (BOOL)isTestMode;
~~~
テストモードに設定されているか確認できます。
***

#### setDebugMode
~~~objective-c
+ (void)setDebugMode:(BOOL)enableDebug;
~~~
ログを詳細に出力するデバッグモードを設定します。

各アドネットワークのデバッグモードと連動します。（対象:AppLovin、nend、UnityAds、Tapjoy）

デフォルトはNO。
***

#### isDebugMode
~~~objective-c
+ (BOOL)isDebugMode;
~~~
ログを詳細に出力するデバッグモードがONかOFFかを返却します。
***

#### setMediationTimeout
~~~objective-c
+ (void)setMediationTimeout:(float)timeout;
~~~
アドネットワーク側の広告取得を待つタイムアウト時間を設定します。
秒単位で指定。最小5秒、最大60秒。デフォルトは15秒。
***

#### SDKVersion
~~~objective-c
+ (NSString *)SDKVersion;
~~~
VAMPのSDKバージョンを返却します。例）v1.2.1
***

#### setPlacementId
~~~objective-c
- (void)setPlacementId:(NSString *)placementId;
~~~
アドジェネ広告枠IDをセットします。
***

#### SupportedOSVersion
~~~objective-c
+ (float)SupportedOSVersion;
~~~
対応OSバージョンを返却。返却されたOSバージョン以上で動作します。

例）8.0
***

#### isSupportedOSVersion
~~~objective-c
+ (BOOL)isSupportedOSVersion;
~~~
サポート対象OSか確認できます。  
※ add on v1.2.4

#### initializeAdnwSDK
~~~objective-c
- (void)initializeAdnwSDK:(NSString *)placementId;
~~~
~~~objective-c
- (void)initializeAdnwSDK:(NSString *)placementId 
initializeState:(VAMPInitializeState)initializeState duration:(NSInteger)duration;
~~~
アプリ起動時にアドネットワークのSDKを初期化します。

duration:秒単位で指定。最小4秒、最大60秒。デフォルトは10秒。

（対象:AppLovin、maio、UnityAds、Vungle）

#### VAMPInitializeState
|コード|内容|
|---|---|
|kVAMPInitializeStateAUTO|接続環境によって、WEIGHTとALL設定を自動的に切り替えます（Wi-Fi:ALL、キャリア回線:WEIGHT）|
|kVAMPInitializeStateWEIGHT|配信比率が高いものをひとつ初期化します|
|kVAMPInitializeStateALL|全アドネットワークを初期化します|
|kVAMPInitializeStateWIFIONLY|Wi-Fi接続時のみ全アドネットワークの初期化を実行します。added on 2017-07-27 SDK1.2.2|
※デフォルトはAUTO。
***

#### getCountryCode
~~~objective-c
+ (void)getCountryCode:(void (^)(NSString *countryCode))completionHandler;
~~~
2文字の国コード(JP、USなど)を取得します。IPから国を判別できなかった、リクエストがタイムアウトしたなど、正常に値が返せないケースは"99"が返却されます。  
※ add on v1.2.4

#### load
~~~objective-c
- (void)load;
~~~
再生する動画を準備します。

※各アドネットワークに在庫の確認、動画ファイルやエンドカード素材のダウンロードなど
***

#### isReady
~~~objective-c
- (BOOL)isReady;
~~~
showで広告を表示する前に、load済みかどうかを確認するためのメソッドです。
***

#### show
~~~objective-c
- (BOOL)show;
~~~
広告を表示します。※動画が再生されます。
***

## VAMPDelegate Protocol
#### vampDidReceive
~~~objective-c
- (void)vampDidReceive:(NSString *)placementId adnwName:(NSString *)adnwName;
~~~
広告表示が可能になると通知されます（優先順位よりスピード優位）。
***

#### vampDidComplete
~~~objective-c
- (void)vampDidComplete:(NSString *)placementId response:(NSDictionary *)response;
~~~
動画再生が完了すると通知されます。インセンティブを付与する判定基準となります。

※ユーザが途中で再生をスキップしたり、動画視聴をキャンセルすると発生しません。

アドネットワークによって発生タイミングが異なります。 

動画再生が完了したタイミングで発生：maio、AppVador

エンドカードを閉じた際に発生：AppLovin、UnityAds
***

#### vampDidClose
~~~objective-c
- (void)vampDidClose:(NSString *)placementId response:(NSDictionary *)response;
~~~
動画プレーヤー、エンドカードが閉じられたタイミングで通知されます。

※ユーザキャンセルなども含むので、インセンティブ付与はvampDidCompleteで判定すること
***

#### vampDidFail
~~~objective-c
- (void)vampDidFail:(NSString *)placementId error:(VAMPError *)error;
~~~
広告が表示できないときに通知されます。（全てのアドネットワークの在庫が無い、フリクエンシーキャップにかかるなど）
#### VAMP.VAMPError
|コード|内容|
|---|---|
|VAMPErrorCodeUnknown|不明なエラー（起動元アプリと接続できなくなった場合など）|
|VAMPErrorCodeServerError|サーバー間通信エラー|
|VAMPErrorCodeNoAdnetwork|配信可能なアドネットワークがない|
|VAMPErrorCodeNeedConnection|通信不通|
|VAMPErrorCodeMediationTimeout|タイムアウト|
|VAMPErrorCodeUserCancel|ユーザ都合の途中終了|
|VAMPErrorCodeNoAdStock|広告在庫が無い。またはアドネットワーク側エラー。|
|VAMPErrorCodeAdnetworkError|アドネットワーク側のエラー|
|VAMPErrorCodeNotSupportedOsVersion|非対応OSバージョン。added on 2017-07-27 SDK1.2.2|
***

#### vampDidExpired
~~~objective-c
- (void)vampDidExpired:(NSString *)placementId;
~~~
load完了から１時間以上経つとRTB案件が無効になるので、再度loadを実行してもらうために通知されます。
***

## Advanced Listner
#### vampLoadStart
~~~objective-c
- (void)vampLoadStart:(NSString *)placementId adnwName:(NSString *)adnwName;
~~~
アドネットワークごとの広告取得が開始されたときに通知されます。
***

#### vampLoadResult
~~~objective-c
- (void)vampLoadResult:(NSString *)placementId success:(BOOL)success
 adnwName:(NSString *)adnwName message:(NSString *)message;
~~~
アドネットワークごとの広告取得結果を通知します。（success,failedどちらも通知）

この通知をもとにshowしないようご注意ください。showする判定は、vampDidReceiveを受け取ったタイミングで判断ください。
***
