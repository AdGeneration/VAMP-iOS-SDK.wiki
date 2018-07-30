Version： v3.0.4

対応OS： 8.0以降
## API Reference
- [VAMP Class](#vamp-class)
    - Methods  
        [+ setTestMode](#settestmode)  
        [+ isTestMode](#istestmode)  
        [+ setDebugMode](#setdebugmode)  
        [+ isDebugMode](#isdebugmode)  
        [+ isEUAccess](#iseuaccess)  
        [+ setMediationTimeout](#setmediationtimeout)  
        [+ setGender](#setgender)  
        [+ setBirthday](#setbirthday)  
        [+ setUserConsent](#setuserconsent)  
        [+ SDKVersion](#sdkversion)  
        [- setPlacementId](#setplacementid)  
        [+ SupportedOSVersion](#supportedosversion)  
        [+ isSupprtedOSVersion](#issupportedosversion)  
        [- initializeAdnwSDK](#initializeadnwsdk)  
        [+ getCountryCode](#getcountrycode)  
        [+ setFrequencyCap](#setfrequencycap)  
        [+ clearFrequencyCap](#clearfrequencycap)  
        [+ isFrequencyCapped](#isfrequencycapped)  
        [+ getFrequencyCappedStatus](#getfrequencycappedstatus)  
        [+ resetFrequencyCap](#resetfrequencycap)  
        [+ resetFrequencyCapAll](#resetfrequencycapall)  
        [- load](#load)  
        [- preload](#preload)  
        [- isReady](#isready)  
        [- show](#show)  
        [- clearLoaded (deprecated)](#clearloadeddeprecated)
- Enumerations
    - [VAMPError](#vamperror)
    - [VAMPGender](#vampgender)
    - [VAMPInitializeState](#vampinitializestate)
    - [VAMPState](#vampstate)
    - [VAMPConsentStatus](#vampconsentstatus)
- [VAMPDelegate Protocol](#vampdelegate-protocol)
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
        [- vampDidChangeState](#vampdidchangestate)
- [VAMPConfiguration Class](#vampconfiguration-class)
    - Methods  
        [+ defaultConfiguration](#defaultconfiguration)  
    - Properties  
        [- playercancelable](#playercancelable)  
        [- playerAlertTitleText](#playeralerttitletext)  
        [- playerAlertBodyText](#playeralertbodytext)  
        [- playerAlertCloseButtonText](#playeralertclosebuttontext)  
        [- playerAlertContinueButtonText](#playeralertcontinuebuttontext)  
- [VAMPFrequencyCappedStatus Class](#vampfrequencycappedstatus-class)
    - Properties  
        [capped](#capped)  
        [impressionLimit](#impressionlimit)  
        [timeLimit](#timelimit)  
        [impressions](#impressions)  
        [remainingTime](#remainingtime)  

***
## VAMP Class

### Methods

#### setTestMode
~~~objective-c
+ (void)setTestMode:(BOOL)enableTest;
~~~
収益が発生しないテスト広告が配信されるようになります。  
ストアに申請する際は**コメントアウト**か**NO**に設定してください。  
各アドネットワークのテストモードと連動します。  
対象: AdMob、AppLovin、FAN、maio、nend、UnityAds、Mintegral、MoPub  
デフォルトはNO。テストモードの場合はRTB案件は配信されません。


##### パラメーター
|名前|内容|
|---|---|
|enableTest|テストモードを有効にするかどうか|
***

#### isTestMode
~~~objective-c
+ (BOOL)isTestMode;
~~~
テストモードに設定されているか確認できます。

##### 戻り値
テストモードが有効になっていれば**YES**、そうでなければ**NO**
***

#### setDebugMode
~~~objective-c
+ (void)setDebugMode:(BOOL)enableDebug;
~~~
ログを詳細に出力するデバッグモードを設定します。  
各アドネットワークのデバッグモードと連動します。  
対象:RTB、AppLovin、FAN、nend、UnityAds、Vungle、Tapjoy、MoPub  
デフォルトはNO。

##### パラメーター
|名前|内容|
|---|---|
|enableDebug|デバッグモードを有効にするかどうか|
***

#### isDebugMode
~~~objective-c
+ (BOOL)isDebugMode;
~~~
ログを詳細に出力するデバッグモードが設定状況を返却します。

##### 戻り値
デバッグモードが有効なら**YES**、無効なら**NO**
***

#### isEUAccess
~~~objective-c
+ (void)isEUAccess:(void (^)(BOOL access))completionHandler;
~~~
EU圏アクセス判定をします（YESならEU圏からのアクセス）。  
IPを元に以下の国からのアクセスかを判定します。  
ベルギーBE, ブルガリアBG, チェコCZ, デンマークDK,ドイツDE, エストニアEE, アイルランドIE, ギリシャGR, スペインES, フランスFR, クロアチアHR, イタリアIT, キプロスCY, ラトビアLV, リトアニアLT, ルクセンブルクLU, ハンガリーHU, マルタMT, オランダNL, オーストリアAT, ポーランドPL, ポルトガルPT, ルーマニアRO, スロベニアSI, スロバキアSK, フィンランドFI, スウェーデンSE, イギリスGB、アイスランドIS、リヒテンシュタインLI、ノルウエーNO、ギアナGF、ポリネシアPF、フランス領南方・南極地域TF、サン・マルタン（フランス領）MF、シント・マールテン（オランダ領）SX、イギリス領ヴァージン諸島VG、イギリス領インド洋地域IO  
※IPから国が判別できなかった場合もYESに判定されます。

##### パラメーター
|名前|内容|
|---|---|
|completionHandler|通知を受け取るためのハンドラー。accessがYESならEU圏からのアクセス|
***

#### setMediationTimeout
~~~objective-c
+ (void)setMediationTimeout:(float)timeout;
~~~
アドネットワーク側の広告取得を待つタイムアウト時間を設定します。

##### パラメーター
|名前|内容|
|---|---|
|timeout|アドネットワーク側の広告取得を待つタイムアウト時間(秒)。最小5秒、最大60秒。デフォルトは15秒。|
***

#### setGender
~~~objective-c
+ (void)setGender:(VAMPGender)gender;
~~~
アドネットワークSDKのユーザー属性ターゲティング機能に性別を設定します。  
対応アドネットワーク：~~AdMob~~（v7.31.0でdeprecated）、nend、Mintegral

##### パラメーター
|名前|内容|
|---|---|
|gender|設定する性別([VAMPGender](#vampgender))|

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

##### パラメーター
|名前|内容|
|---|---|
|birthday|設定する誕生日|
***

#### setUserConsent
~~~objective-c
+ (void)setUserConsent:(VAMPConsentStatus)consentStatus;
~~~
ユーザの同意ステータスを設定します。  
ユーザの同意がある場合はkVAMPConsentStatusAcceptedを設定します。

##### パラメーター
|名前|内容|
|---|---|
|consentStatus|同意ステータス([VAMPConsentStatus](#vampconsentstatus))|
***

#### SDKVersion
~~~objective-c
+ (NSString *)SDKVersion;
~~~
VAMPのSDKバージョンを返却します。例）v1.2.1

##### 戻り値
VAMPのSDKバージョン
***

#### setPlacementId
~~~objective-c
- (void)setPlacementId:(NSString *)placementId;
~~~
アドジェネ広告枠IDをセットします。

##### パラメーター
|名前|内容|
|---|---|
|placementId|広告枠ID|
***

#### SupportedOSVersion
~~~objective-c
+ (float)SupportedOSVersion;
~~~
対応OSバージョンを返却。返却されたOSバージョン以上で動作します。  
例）8.0

##### 戻り値
対応OSバージョン
***

#### isSupportedOSVersion
~~~objective-c
+ (BOOL)isSupportedOSVersion;
~~~
サポートされる対象OSが確認できます。
※ added on v1.2.4

##### 戻り値
サポート対象OSなら**YES**、対象外なら**NO**
***

#### initializeAdnwSDK
~~~objective-c
- (void)initializeAdnwSDK:(NSString *)placementId;
~~~
~~~objective-c
- (void)initializeAdnwSDK:(NSString *)placementId
initializeState:(VAMPInitializeState)initializeState duration:(NSInteger)duration;
~~~
アプリ起動時にアドネットワークのSDKを初期化します。

対象:AppLovin、maio、nend、UnityAds、Vungle、Tapjoy、MoPub  
1アプリに複数枠ある場合、広告枠の数ぶんinitializeAdnwSDKを実行する必要はありません。  
1アプリにつき1回だけ実行してください。

##### パラメーター
|名前|内容|
|---|---|
|placementId|広告枠ID|
|initializeState|[VAMPInitializeState](#vampinitializestate)|
|duration|アドネットワークSDKを呼び出す間隔（秒単位で指定）。最小4秒、最大60秒。デフォルトは10秒。 |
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

##### パラメーター
|名前|内容|
|---|---|
|completionHandler|国コードを取得するためのハンドラー|
***

#### setFrequencyCap
~~~objective-c
+ (void)setFrequencyCap:(NSString *)placementId; impressions:(NSUInteger)impressions minutes:(NSUInteger)minutes
~~~
特定の広告枠IDに対してフリークエンシーキャップの設定をします。  
impressionsは視聴制限回数です。その回数視聴を行うとshowを呼んだ時に[didFailToShowWithError](#didfailtoshowwitherror)でVAMPErrorCodeFrequencyCappedエラーが通知されます。  
minutesは制限時間です。キャップ解除後最初の視聴からこの時間経過すると視聴回数がリセットされ、キャップにかかっていた場合はキャップが解除されます。  
一度設定済みの場合には設定を上書きしません。  
ここで設定した値はアプリ再起動後も保持され続けるため、値を書き換えたい場合は[clearFrequencyCap](#clearfrequencycap)を呼んでから[setFrequencyCap](#setfrequencycap)を呼んでください。

##### パラメーター
|名前|内容|
|---|---|
|placementId|フリークエンシーキャップを設定する広告枠ID|
|impressions|視聴制限回数（1以上の値で設定可能) |
|minutes|視聴回数がリセットされるまでの制限時間（1分〜1440分の間で設定可能）|
***

#### clearFrequencyCap
~~~objective-c
+ (void)clearFrequencyCap:(NSString *)placementId;
~~~
特定の広告枠IDの現在の視聴回数をリセットします。  
[setFrequencyCap](#setfrequencycap)でフリークエンシーキャップの設定をしており、キャップにかかった場合はこのメソッドを呼ぶことでキャップを解除できます。  
値を書き換えたい場合はこのメソッドを呼んでから[setFrequencyCap](#setfrequencycap)を呼んでください。

##### パラメーター
|名前|内容|
|---|---|
|placementId|視聴回数をリセットする広告枠ID|
|impressions|視聴制限回数（1以上の値で設定可能) |
|minutes|視聴回数がリセットされるまでの制限時間（1分〜1440分の間で設定可能）|
***

#### isFrequencyCapped
~~~objective-c
+ (BOOL)isFrequencyCapped:(NSString *)placementId;
~~~
特定の広告枠IDにおいて現在キャップにかかっている状態かどうか確認することができます。  

##### 戻り値
キャップにかかっていれば**YES**、かかっていなければ**NO**

***

#### getFrequencyCappedStatus
~~~objective-c
+ ((VAMPFrequencyCappedStatus) *)getFrequencyCappedStatus:(NSString *)placementId;
~~~
特定の広告枠IDの現在のフリークエンシーキャップの状態([VAMPFrequencyCappedStatus](#vampfrequencycappedstatus-class))を取得します。

##### パラメーター
|名前|内容|
|---|---|
|placementId|フリークエンシーキャップの状態を取得する広告枠ID|

##### 戻り値
[VAMPFrequencyCappedStatus](#vampfrequencycappedstatus-class)インスタンス
***

#### resetFrequencyCap
~~~objective-c
+ (void)resetFrequencyCap:(NSString *)placementId;
~~~
特定の広告枠IDのフリークエンシーキャップ機能を無効にします。  
再度フリークエンシーキャップ機能を利用する場合は[setFrequencyCap](#setfrequencycap)を呼んでください。

##### パラメーター
|名前|内容|
|---|---|
|placementId|フリークエンシーキャップ機能を無効にする広告枠ID|

***

#### resetFrequencyCapAll
~~~objective-c
+ (void)resetFrequencyCapAll;
~~~
全ての広告枠IDのフリークエンシーキャップ機能を無効にします。
***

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
※[load](#load)との違いとして、preloadを実行した結果（[vampLoadResult](#vamploadresult)、[vampFailedToLoad](#vampfailedtoload)など）はリスナーで受け取ることはできません。
***

#### isReady
~~~objective-c
- (BOOL)isReady;
~~~
広告表示する準備が完了しているか確認します。  
[show](#show)で広告を表示する前に、load済みかどうかを確認するためのメソッドです。

##### 戻り値
広告表示をする準備が完了していれば**YES**、そうでなければ**NO**
***

#### show
~~~objective-c
- (BOOL)show;
~~~
広告を表示します。※動画が再生されます。  
※showを実行すると、[vampDidClose](#vampdidclose)を受け取るまでは[load](#load)を実行しないでください。

##### 戻り値
広告の表示開始に成功すれば**YES**、失敗すれば**NO**
***

#### clearLoaded(deprecated)
~~~objective-c
- (void)clearLoaded;
~~~
準備済みの広告を破棄します。  
~~clearLoadedを実行した後、再度loadをしなければshowはできません。~~  
※ v3.0以降では、クリアせずに再load可能になったので廃止（deprecated）。

## Enumerations
#### VAMPError
[[エラーコード一覧|VAMP-iOS-API-Errors]]
***

#### VAMPGender
|名前|内容|
|---|---|
|kVAMPGenderUnknown|不明|
|kVAMPGenderMale|男性|
|kVAMPGenderFemale|女性|
***

#### VAMPInitializeState
|コード|内容|
|---|---|
|kVAMPInitializeStateAUTO|接続環境によって、WEIGHTとALL設定を自動的に切り替えます（Wi-Fi:ALL、キャリア回線:WEIGHT）|
|kVAMPInitializeStateWEIGHT|配信比率が高いものをひとつ初期化します|
|kVAMPInitializeStateALL|全アドネットワークを初期化します|
|kVAMPInitializeStateWIFIONLY|Wi-Fi接続時のみ全アドネットワークの初期化を実行します。<br>added on 2017-07-27 SDK1.2.2|
※デフォルトはAUTO。
***

#### VAMPState
|名前|内容|
|---|---|
|kVAMPStateIdle|初期状態|
|kVAMPStateLoading|広告をロードしている状態|
|kVAMPStateLoaded|広告のロードが完了した状態|
|kVAMPStateShowing|広告を表示している状態|
***

#### VAMPConsentStatus
|名前|内容|
|---|---|
|kVAMPConsentStatusUnknown|不明|
|kVAMPConsentStatusAccepted|ユーザの同意がある場合|
|kVAMPConsentStatusDenied|ユーザが拒否した場合|

***
## VAMPDelegate Protocol
### Callback Methods
#### vampDidReceive
~~~objective-c
- (void)vampDidReceive:(NSString *)placementId adnwName:(NSString *)adnwName;
~~~
広告表示が可能になると通知されます（優先順位よりスピード優位）。

##### パラメーター
|名前|内容|
|---|---|
|placementId|広告枠ID|
|adnwName|アドネットワーク名|
***

#### vampDidComplete
~~~objective-c
- (void)vampDidComplete:(NSString *)placementId adnwName:(NSString *)adnwName;
~~~
インセンティブ付与OK。  
※ユーザが途中で再生をスキップしたり、動画視聴をキャンセルすると発生しません。  
アドネットワークによって発生タイミングが異なります。  
通常は動画再生が完了したタイミングで発生しますが、  
エンドカードを閉じた時に発生するのはUnityAds、Vungleです。

##### パラメーター
|名前|内容|
|---|---|
|placementId|広告枠ID|
|adnwName|アドネットワーク名|
***

#### vampDidClose
~~~objective-c
- (void)vampDidClose:(NSString *)placementId adnwName:(NSString *)adnwName
~~~
広告（動画プレーヤー、エンドカード）が閉じられたタイミングで通知されます。  
※ユーザキャンセルなども含むので、インセンティブ付与は[vampDidComplete](#vampdidcomplete)で判定すること

##### パラメーター
|名前|内容|
|---|---|
|placementId|広告枠ID|
|adnwName|アドネットワーク名|
***

#### didFailToLoadWithError
~~~objective-c
- (void)vamp:(VAMP *)vamp didFailToLoadWithError:(VAMPError *)error withPlacementId:(nullable NSString *)placementId;
~~~
広告の取得に失敗すると通知されます。
広告取得時のタイムアウトや、全てのアドネットワークの在庫が無い(フリクエンシーキャップ含む)。   
EU圏からのアクセスの場合（VAMPErrorCodeNoAdnetwork）が発生します。2018-05-23現在 ※将来変更するかもしれません。  

##### パラメーター
|名前|内容|
|---|---|
|error|[VAMPError](https://github.com/AdGeneration/VAMP-iOS-SDK/wiki/VAMP-iOS-API-Errors)|
|placementId|アドネットワーク名|
***
#### didFailToShowWithError
~~~objective-c
- (void)vamp:(VAMP *)vamp didFailToShowWithError:(VAMPError *)error withPlacementId:(NSString *)placementId;
~~~
広告の表示に失敗すると通知されます。

##### パラメーター
|名前|内容|
|---|---|
|error|[VAMPError](https://github.com/AdGeneration/VAMP-iOS-SDK/wiki/VAMP-iOS-API-Errors)|
|placementId|広告枠ID|

***
#### vampDidFail(deprecated)
~~~objective-c
- (void)vampDidFail:(NSString *)placementId error:(VAMPError *)error;
~~~
広告が表示できないときに通知されます。  
全てのアドネットワークの在庫が無い、フリクエンシーキャップにかかるなど  
v3.0で[didFailToLoadWithError](#didfailtoloadwitherror)と[didFailToShowWithError](#didfailtoshowwitherror)に変更されたので廃止予定。

##### パラメーター
|名前|内容|
|---|---|
|placementId|広告枠ID|
|error|[VAMPError](https://github.com/AdGeneration/VAMP-iOS-SDK/wiki/VAMP-iOS-API-Errors)|
***

#### vampDidExpired
~~~objective-c
- (void)vampDidExpired:(NSString *)placementId;
~~~
[load](#load)完了から１時間以上経つとRTB案件が無効になるので、再度[load](#load)を実行してもらうために通知されます。  
通知を受け取ってからisReadyを実行するとfalseが返却されます。  
通知を受け取ってからshowを実行すると、didFailToShowWithErrorのVAMPErrorCodeNotLoadedAdが返却されます。
***

##### パラメーター
|名前|内容|
|---|---|
|placementId|広告枠ID|
***

#### vampLoadStart
~~~objective-c
- (void)vampLoadStart:(NSString *)placementId adnwName:(NSString *)adnwName;
~~~
アドネットワークごとの広告取得が開始されたときに通知されます。

##### パラメーター
|名前|内容|
|---|---|
|placementId|広告枠ID|
|adnwName|アドネットワーク名|
***

#### vampLoadResult
~~~objective-c
- (void)vampLoadResult:(NSString *)placementId success:(BOOL)success
adnwName:(NSString *)adnwName message:(NSString *)message;
~~~
アドネットワークごとの広告取得結果を通知します。  
~~この通知をもとにshowしないようご注意ください。~~  
~~showする判定は、[vampDidReceive](#vampdidreceive)を受け取ったタイミングで判断ください。~~  
※v3.0以降は[vampLoadResult](#vamploadresult)のsuccessで表示判定可能です。

##### パラメーター
|名前|内容|
|---|---|
|placementId|広告枠ID|
|success|loadに成功したかどうか|
|adnwName|アドネットワーク名|
|message|メッセージ|
***

#### vampDidChangeState
~~~objective-c
- (void)vampDidChangeState:(VAMPState)oldState intoState:(VAMPState)newState
           withPlacementId:(nullable NSString *)placementId;
~~~
VAMPの内部状態が遷移したときに通知されます。

##### パラメーター
|名前|内容|
|---|---|
|oldState|前の[VAMPState](#vampstate)|
|newState|次の[VAMPState](#vampstate)|
|placementId|広告枠ID|
***

## VAMPConfiguration Class

### Methods

#### VAMPConfiguration.defaultConfiguration
~~~objective-c
+ (instancetype)defaultConfiguration
~~~
[VAMPConfiguration](#vampconfiguration-class)インスタンスを取得します。

##### 戻り値
[VAMPConfiguration](#vampconfiguration-class)インスタンス
***

### Properties

#### playerCancelable
~~~objective-c
@property (nonatomic, getter = isPlayerCancelable) BOOL playerCancelable
~~~
動画再生中にキャンセルを可能にするかどうかを設定します。  
※この機能は一部のアドネットワークのみ有効
***

#### playerAlertTitleText
~~~objective-c
@property (nonatomic, copy) NSString *playerAlertTitleText
~~~
キャンセル機能が有効の時に表示するアラートダイアログのタイトルを設定します。  
※この機能は一部のアドネットワークのみ有効
***

#### playerAlertBodyText
~~~objective-c
@property (nonatomic, copy) NSString *playerAlertBodyText
~~~
キャンセル機能が有効の時に表示するアラートダイアログの本文を設定します。  
※この機能は一部のアドネットワークのみ有効
***

#### playerAlertCloseButtonText
~~~objective-c
@property (nonatomic, copy) NSString *playerAlertCloseButtonText
~~~
キャンセル機能が有効の時にアラートダイアログの終了ボタンのテキストを設定します。  
※この機能は一部のアドネットワークのみ有効
***

#### playerAlertContinueButtonText
~~~objective-c
@property (nonatomic, copy) NSString *playerAlertContinueButtonText
~~~
キャンセル機能が有効の時にアラートダイアログの継続視聴ボタンのテキストを設定します。  
※この機能は一部のアドネットワークのみ有効
***

## VAMPFrequencyCappedStatus Class

### Properties

#### capped
~~~objective-c
@property (nonatomic, readonly, getter = isCapped) BOOL capped
~~~
キャップにかかっているかどうかを取得します。
***

#### impressionLimit
~~~objective-c
@property (nonatomic, readonly) NSUInteger impressionLimit
~~~
フリークエンシーキャップ機能が有効である場合、現在設定されている視聴制限回数を取得します。
***

#### timeLimit
~~~objective-c
@property (nonatomic, readonly) NSUInteger timeLimit
~~~
現在設定されているフリークエンシーキャップ機能の視聴回数がリセットされるまでの時間を返します。
***

#### impressions
~~~objective-c
@property (nonatomic, readonly) NSUInteger impressions
~~~
フリークエンシーキャップ機能が有効である場合、現在の視聴回数を返します。
***

#### remainingTime
~~~objective-c
@property (nonatomic, readonly) NSUInteger remainingTime
~~~
フリークエンシーキャップ機能が有効である場合、次に視聴回数がリセットされるまでの残り時間を返します。
***
