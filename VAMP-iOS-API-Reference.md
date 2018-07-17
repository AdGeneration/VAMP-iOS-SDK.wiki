Version： v3.0.3

対応OS： 8.0以降
## API Reference
- VAMP Class
    - Methods  
        [+ setTestMode](#settestmode)  
        [+ isTestMode](#istestmode)  
        [+ setDebugMode](#setdebugmode)  
        [+ isDebugMode](#isdebugmode)  
        [+ isEUAccess](#iseuaccess)  
        [+ setMediationTimeout](#setmediationtimeout)  
        [+ setGender](#setgender)  
        [+ setBirthday](#setbirthday)  
        [+ SDKVersion](#sdkversion)  
        [- setPlacementId](#setplacementid)  
        [+ SupportedOSVersion](#supportedosversion)  
        [+ isSupprtedOSVersion](#issupportedosversion)  
        [- initializeAdnwSDK](#initializeadnwsdk)  
        [+ getCountryCode](#getcountrycode)  
        [- load](#load)  
        [- preload](#preload)  
        [- isReady](#isready)  
        [- show](#show)  
        [- clearLoaded (deprecated)](#clearloadeddeprecated)  
- VAMPDelegate Protocol
    - Callback Methods  
        [- vampDidReceive](#vampdidreceive)  
        [- vampDidComplete](#vampdidcomplete)  
        [- vampDidClose](#vampdidclose)  
        [- vampDidFail (deprecated)](#vampdidfaildeprecated)  
        [- didFailToLoadWithError](#didfailtoloadwitherror)  
        [- didFailToShowWithError](#didfailtoshowwitherror)  
        [- vampDidExpired](#vampdidexpired)  
        [- vampLoadStart](#vamploadstart)  
        [- vampLoadResult](#vamploadresult)  

***
### Methods

#### setTestMode
~~~objective-c
+ (void)setTestMode:(BOOL)enableTest;
~~~
収益が発生しないテスト広告が配信されるようになります。  
ストアに申請する際はコメントアウトかfalseに設定してください。  
各アドネットワークのテストモードと連動します。  
対象: AdMob、AppLovin、FAN、maio、nend、UnityAds、Mintegral  
デフォルトはNO。テストモードの場合はRTB案件は配信されません。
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
各アドネットワークのデバッグモードと連動します。  
対象:RTB、AppLovin、FAN、nend、UnityAds、Vungle、Tapjoy  
デフォルトはNO。
***

#### isDebugMode
~~~objective-c
+ (BOOL)isDebugMode;
~~~
ログを詳細に出力するデバッグモードが設定状況を返却します。
***

#### isEUAccess
~~~objective-c
+ (void)isEUAccess:(void (^)(BOOL access))completionHandler;
~~~
EU圏アクセス判定をします（trueならEU圏からのアクセス）。  
IPを元に以下の国からのアクセスかを判定します。  
ベルギーBE, ブルガリアBG, チェコCZ, デンマークDK,ドイツDE, エストニアEE, アイルランドIE, ギリシャGR, スペインES, フランスFR, クロアチアHR, イタリアIT, キプロスCY, ラトビアLV, リトアニアLT, ルクセンブルクLU, ハンガリーHU, マルタMT, オランダNL, オーストリアAT, ポーランドPL, ポルトガルPT, ルーマニアRO, スロベニアSI, スロバキアSK, フィンランドFI, スウェーデンSE, イギリスGB、アイスランドIS、リヒテンシュタインLI、ノルウエーNO、ギアナGF、ポリネシアPF、フランス領南方・南極地域TF、サン・マルタン（フランス領）MF、シント・マールテン（オランダ領）SX、イギリス領ヴァージン諸島VG、イギリス領インド洋地域IO  
※IPから国が判別できなかった場合もtrueに判定されます。
***

#### setMediationTimeout
~~~objective-c
+ (void)setMediationTimeout:(float)timeout;
~~~
アドネットワーク側の広告取得を待つタイムアウト時間を設定します。
秒単位で指定。最小5秒、最大60秒。デフォルトは15秒。
***

#### setGender
~~~objective-c
+ (void)setGender:(VAMPGender)gender;
~~~
アドネットワークSDKのユーザー属性ターゲティング機能に性別を設定します。  
kVAMPGenderMale：男性、kVAMPGenderFemale：女性  
対応アドネットワーク：~~AdMob~~（v7.31.0でdeprecated）、nend、Mintegral
***

#### setBirthday
~~~objective-c
+ (void)setBirthday:(NSDate *)birthday;
~~~
アドネットワークSDKのユーザー属性ターゲティング機能に設定する誕生日。  
年、月、日で指定。  
~~~objective-c
NSDateComponents *components = [NSDateComponents new];
components.year = 1980;
components.month = 2;
components.day = 20;
NSDate *birthday = [[[NSCalendar alloc] initWithCalendarIdentifier:NSCalendarIdentifierGregorian]
dateFromComponents:components];
[VAMP setBirthday:birthday];
~~~
対応アドネットワーク：~~AdMob~~、nend、Mintegral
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
サポートされる対象OSが確認できます。
※ added on v1.2.4

#### initializeAdnwSDK
~~~objective-c
- (void)initializeAdnwSDK:(NSString *)placementId;
~~~
~~~objective-c
- (void)initializeAdnwSDK:(NSString *)placementId
initializeState:(VAMPInitializeState)initializeState duration:(NSInteger)duration;
~~~
アプリ起動時にアドネットワークのSDKを初期化します。

duration: アドネットワークSDKを呼び出す間隔（秒単位で指定）。最小4秒、最大60秒。デフォルトは10秒。  
対象:AppLovin、maio、nend、UnityAds、Vungle、Tapjoy  
1アプリに複数枠ある場合、広告枠の数ぶんinitializeAdnwSDKを実行する必要はありません。  
1アプリにつき1回だけ実行してください。

#### VAMPInitializeState
|コード|内容|
|---|---|
|kVAMPInitializeStateAUTO|接続環境によって、WEIGHTとALL設定を自動的に切り替えます（Wi-Fi:ALL、キャリア回線:WEIGHT）|
|kVAMPInitializeStateWEIGHT|配信比率が高いものをひとつ初期化します|
|kVAMPInitializeStateALL|全アドネットワークを初期化します|
|kVAMPInitializeStateWIFIONLY|Wi-Fi接続時のみ全アドネットワークの初期化を実行します。<br>added on 2017-07-27 SDK1.2.2|
※デフォルトはAUTO。
***

#### getCountryCode
~~~objective-c
+ (void)getCountryCode:(void (^)(NSString *countryCode))completionHandler;
~~~
2文字の国コード(JP、USなど)を取得します。  
IPから国を判別できなかった、リクエストがタイムアウトしたなど、  
正常に値が返せない場合は"99"が返却されます。  
[UnityPluginで国判定するサンプル](https://gist.github.com/mukae-ss/9131fa350e09db77dbab247500c94750)
※ added on v1.2.4

#### load
~~~objective-c
- (void)load;
~~~
広告の取得を開始します。  
※各アドネットワークに在庫の確認、動画ファイルやエンドカード素材のダウンロードなど
***

#### preload
~~~objective-c
- (void)preload;
~~~
新規追加 v3.0〜   
事前に広告を取得します。
広告を取得するのに時間がかかるため（動画ファイル、プレイアブルのダウンロード）、  
事前に在庫を確保しておき、ユーザーに待ち時間無く広告を表示するための機能です。  
※loadとの違いとして、preloadを実行した結果（vampLoadResult、vampFailedToLoadなど）はリスナーで受け取ることはできません。
***

#### isReady
~~~objective-c
- (BOOL)isReady;
~~~
広告表示する準備が完了しているか確認します。  
showで広告を表示する前に、load済みかどうかを確認するためのメソッドです。
***

#### show
~~~objective-c
- (BOOL)show;
~~~
広告を表示します。※動画が再生されます。  
※showを実行すると、vampDidCloseを受け取るまではloadを実行しないでください。
***

#### clearLoaded(deprecated)
~~~objective-c
- (void)clearLoaded;
~~~
準備済みの広告を破棄します。  
~~clearLoadedを実行した後、再度loadをしなければshowはできません。~~  
※ v3.0以降では、クリアせずに再load可能になったので廃止（deprecated）。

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
インセンティブ付与OK。  
※ユーザが途中で再生をスキップしたり、動画視聴をキャンセルすると発生しません。  
アドネットワークによって発生タイミングが異なります。  
通常は動画再生が完了したタイミングで発生しますが、  
エンドカードを閉じた時に発生するのはUnityAds、Vungleです。
***

#### vampDidClose
~~~objective-c
- (void)vampDidClose:(NSString *)placementId response:(NSDictionary *)response;
~~~
広告（動画プレーヤー、エンドカード）が閉じられたタイミングで通知されます。  
※ユーザキャンセルなども含むので、インセンティブ付与はvampDidCompleteで判定すること
***
#### VAMP.VAMPError
[エラーコード一覧](https://github.com/AdGeneration/VAMP-iOS-SDK/wiki/VAMP-iOS-API-Errors)
***

#### didFailToLoadWithError
~~~objective-c
- (void)vamp:(VAMP *)vamp didFailToLoadWithError:(VAMPError *)error withPlacementId:(nullable NSString *)placementId;
~~~
広告の取得に失敗すると通知されます。
広告取得時のタイムアウトや、全てのアドネットワークの在庫が無い(フリクエンシーキャップ含む)。   
EU圏からのアクセスの場合（VAMPErrorCodeNoAdnetwork）が発生します。2018-05-23現在 ※将来変更するかもしれません。  

#### didFailToShowWithError
~~~objective-c
- (void)vamp:(VAMP *)vamp didFailToShowWithError:(VAMPError *)error withPlacementId:(NSString *)placementId;
~~~
広告の表示に失敗すると通知されます。


#### vampDidFail(deprecated)
~~~objective-c
- (void)vampDidFail:(NSString *)placementId error:(VAMPError *)error;
~~~
広告が表示できないときに通知されます。  
全てのアドネットワークの在庫が無い、フリクエンシーキャップにかかるなど  
v3.0でvampFailedToLoadとvampFailedToShowに変更されたので廃止予定。
#### VAMP.VAMPError
[エラーコード一覧](https://github.com/AdGeneration/VAMP-iOS-SDK/wiki/VAMP-iOS-API-Errors)
***

#### vampDidExpired
~~~objective-c
- (void)vampDidExpired:(NSString *)placementId;
~~~
load完了から１時間以上経つとRTB案件が無効になるので、再度loadを実行してもらうために通知されます。
通知を受け取ってからisReadyを実行するとfalseが返却されます。  
通知を受け取ってからshowを実行すると、didFailToShowWithErrorのVAMPErrorCodeNotLoadedAdが返却されます。
***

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
アドネットワークごとの広告取得結果を通知します。  
~~この通知をもとにshowしないようご注意ください。~~  
~~showする判定は、vampDidReceiveを受け取ったタイミングで判断ください。~~  
※v3.0以降はonLoadResultのsuccessで表示判定可能です。
***
