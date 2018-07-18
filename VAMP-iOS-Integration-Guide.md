* [最新ReleaseNote](https://github.com/AdGeneration/VAMP-iOS-SDK/releases)
* 対象OSバージョン：iOS 8.0以降
* 対象Xcodeバージョン：Xcode 9以降

## SDKインストール手順

開発環境としてXcodeを利用し、iOSアプリケーション開発に必要な環境がインストールされていることを前提としています。

### 1. 動画リワード用SDKのインストール
SDKを以下よりダウンロードしてください。  
https://github.com/AdGeneration/VAMP-iOS-SDK/releases

※**アドネットワーク各社のSDK**も併せてダウンロードしてください。

※MoPub SDKを使用する場合は[こちら](#10-mopub-sdkのインストール手順)をご覧ください。
ダウンロードしたVAMP.frameworkとアドネットワーク各社のSDKをXcodeのプロジェクトナビゲータにドラッグ＆ドロップします。

"Copy items if needed"にチェックがついていることを確認して、Finishを押します。

### 2. 接続先アドネットワークSDKのインストール
* AppLovin
	* AppLovinSDK.framework
* AdMob
	* GoogleMobileAds.framework
* Facebook Audience Network
	* FBAudienceNetwork.framework
* maio
	* Maio.framework
* nend
	* NendAd.embeddedframework
* Tapjoy
	* Tapjoy.embeddedframework
* UnityAds
	* UnityAds.framework
* Vungle
	* VungleSDK.framework
* Mintegral
  * MVSDK.framework
  * MVSDKReward.framework

### ~~2-1. RTB配信Player~~
~~* ADGPlayer~~
	~~* ADGPlayer.framework~~

~~※ADGPlayerはVAMP SDK v1.0.3から追加されました。RTB配信のために必要となります。~~
※ADGPlayerはVAMP SDK v2.0.0からVAMP SDKにソースコードがマージされたので不要となります。

### 3. その他frameworkの追加

Xcodeのプロジェクトナビゲータからプロジェクトファイルを選択し、
"TARGETS" > アプリケーションスキーマ > "General"タブ > "Linked Frameworks and Libraries"
の+ボタンから、各SDKが使用するframeworkの追加をしてください。

"（Optional）"と記載しているものは、StatusをOptionalにしてください。

#### VAMP.framework

* AdSupport.framework（Optional）
* SystemConfiguration.framework
* CoreTelephony.framework
* MediaPlayer.framework
* Security.framework
* QuartzCore.framework
* CoreGraphics.framework

上記frameworkに加え、以下の各接続先アドネットワークに必要なframeworkを追加してください。

#### AppLovinSDK.framework

- AdSupport
- AVFoundation
- CoreGraphics
- CoreMedia
- CoreTelephony
- StoreKit
- SystemConfiguration
- UIKit
- WebKit (Optional)

#### FBAudienceNetwork.framework

- AdSupport
- StoreKit
- CoreMotion

#### Maio.framework

なし

#### NendAd.framework

- AdSupport.framework
- Security.framework
- ImageIO.framework
- AVFoundation.framework
- CoreMedia.framework
- SystemConfiguration.framework
- WebKit.framework

#### Tapjoy.framework

- AdSupport
- CFNetwork
- CoreData
- CoreGraphics
- CoreLocation (SDK 11.9.0 以降ではオプション)
- CoreMotion
- CoreTelephony (古いバージョンのiOSと互換性が必要な場合はオプション)
- Foundation
- ImageIO.framework (SDK 11.10 以降)
- libc++
- libsqlite3.0
- libxml2
- libz
- MapKit
- MediaPlayer
- MessageUI (SDK 11.9.0 以降では不要)
- MobileCoreServices
- PassKit (古いバージョンのiOSと互換性が必要な場合はオプション)
- QuartzCore
- Security
- StoreKit (古いバージョンのiOSと互換性が必要な場合はオプション)
- SystemConfiguration
- UIKit
- WebKit

#### UnityAds.framework

なし

#### VungleSDK.framework

* AdSupport.framework
* AudioToolbox.framework
* AVFoundation.framework
* CFNetwork.framework
* CoreGraphics.framework
* CoreMedia.framework
* Foundation.framework
* libz.dylib or libz.tbd
* libsqlite3.dylib or libsqlite3.tbd
* MediaPlayer.framework
* QuartzCore.framework
* StoreKit.framework
* SystemConfiguration.framework
* UIKit.framework
* WebKit.framework

#### MVSDK.framework
* CoreGraphics.framework
* Foundation.framework
* UIKit.framework
* libsqlite3.tbd or libsqlite3.dylib
* libz.tbd or libz.dylib
* AdSupport.framwork
* StoreKit.framewrok
* QuartzCore.framework
* CoreLocation.framework
* CoreTelephony.framework
* MobileCoreServices.framework
* Accelerate.framework
* AVFoundation.framework
* WebKit.framework

#### MoPub
* AdSupport.framework
* AVFoundation.framework
* CoreGraphics.framework
* CoreLocation.framework
* CoreMedia.framework
* CoreTelephony.framework
* Foundation.framework
* MediaPlayer.framework
* MessageUI.framework
* QuartzCore.framework
* SafariServices.framework
* StoreKit.framework
* SystemConfiguration.framework
* UIKit.framework
* WebKit.framework

#### Build Settingsの修正

Build SettiongsのLinking > Other Linker Flagsに"-ObjC"を指定してください。

### Swiftでの実装

プロジェクト直下に以下の一行を書いたhファイルを作成します（ここでは名前をHeader.hとする）。

`#import <VAMP/VAMP.h>`

Build Settingsの「SwiftCompiler-Code Generation」内の「Objective-C Bridging Header」にHeader.hを設定します。

### 4-1. 広告表示の実装

VAMPフレームワークをインポートして、VAMPデリゲートをセットしてください。

```
import VAMP

class VideoSingleViewController:UIViewController, VAMPDelegate {
```

### 5-1. 実装方法


#### 初期設定
```
    let pubId:String! = "*****" // 広告枠IDを設定してください

    override func viewDidLoad() {
        super.viewDidLoad()
        self.adReward = VAMP()       
        self.adReward.setPlacementId(self.pubId)
        self.adReward.delegate = self
        self.adReward.setRootViewController(self)
    }
```

アドジェネ管理画面で発行された広告枠IDを*****に設定

#### 広告の読み込み

```
    self.adReward.load()
```

広告の読み込み完了時にはvampDidReceiveが通知されます。

#### 表示（再生）

```
    self.adReward.show()
```

##### 広告枠ID

```
    self.adReward.setPlacementId(self.pubId)
```

AdGenerationの管理画面から取得してください。

各メソッドの仕様やオプションについて

iOSリファレンスをご参照ください。

https://github.com/AdGeneration/VAMP-iOS-SDK/wiki/VAMP-iOS-API-Reference

### Objective-Cでの実装
### 4-2. 広告表示の実装

VAMPフレームワークをインポートして、VAMPデリゲートをセットしてください。

```
i#import <VAMP/VAMP.h>

@interface VideoSingleViewController : UIViewController<VAMPDelegate>

```

### 5-2. 実装方法


#### 初期設定
```
  static NSString * const pubId = @"*****"; // 広告枠IDを設定してください

  - (void)viewDidLoad {
      [super viewDidLoad];

      self.adReward = [[VAMP alloc] init];
      [self.adReward setPlacementId:pubId];
      self.adReward.delegate = self;
      [self.adReward setRootViewController:self];
  }
```

アドジェネ管理画面で発行された広告枠IDを*****に設定

#### 広告の読み込み

```
    [self.adReward load]
```

広告の読み込み完了時にはvampDidReceiveが通知されます。

#### 表示（再生）

```
    [self.adReward show]
```

##### 広告枠ID

```
    [self.adReward setPlacementId:pubId]
```

AdGenerationの管理画面から取得してください。

各メソッドの仕様やオプションについて

iOSリファレンスをご参照ください。

https://github.com/AdGeneration/VAMP-iOS-SDK/wiki/VAMP-iOS-API-Reference


### デリゲート

#### 広告表示準備完了

```
- (void)vampDidReceive:(NSString *)placementId adnwName:(NSString *)adnwName;
```

広告のロードが成功したタイミングで呼び出されます。

#### 失敗
vampDidFailはv3.0.0からdeprecated
```
~~ - (void)vampDidFail:(NSString *)placementId error:(VAMPError *)error;~~
// 全アドネットワークにおいて広告が取得できなかったときに通知  
- (void)vamp:(VAMP *)vamp didFailToLoadWithError:(VAMPError *)error withPlacementId:(NSString *)placementId  

// 広告の表示に失敗したときに通知  
- (void)vamp:(VAMP *)vamp didFailToShowWithError:(VAMPError *)error withPlacementId:(NSString *)placementId
```

失敗した際に呼び出されます。

- VAMPErrorCodeUnknown:不明なエラー（起動元アプリと接続できなくなった場合など）
- VAMPErrorCodeServerError:サーバー間通信エラー
- VAMPErrorCodeNoAdnetwork:配信可能なアドネットワークがない
- VAMPErrorCodeNeedConnection:通信不通
- VAMPErrorCodeMediationTimeout:タイムアウト
- VAMPErrorCodeUserCancel:ユーザ都合の途中終了
- VAMPErrorCodeNoAdStock:広告在庫が無い。またはアドネットワーク側エラー。
- VAMPErrorCodeAdnetworkError:アドネットワーク側のエラー
- VAMPErrorCodeAdnetworkError:アドネットワーク側のエラー
- VAMPErrorCodeNotSupportedOsVersion:非対応OSバージョン
- VAMPErrorCodeInvalidParameter:パラメーターが不正
- VAMPErrorCodeFrequencyCapped:キャップにかかっている

#### 広告を閉じる

```
- (void)vampDidClose:(NSString *)placementId adnwName:(NSString *)adnwName;
```
広告を閉じたタイミングで呼び出されます。

#### インセンティブ付与通知

```
- (void)vampDidComplete:(NSString *)placementId adnwName:(NSString *)adnwName;
```

動画再生完了時、または広告が閉じられた時にインセンティブが付与してOKな状態であれば呼び出されます。
動画の再生を途中でやめた場合は本Delegateは呼び出されません。

#### アドネットワーク毎の広告取得 開始

```
- (void)vampLoadStart:(NSString *)placementId adnwName:(NSString *)adnwName;
```

アドネットワーク毎の広告取得が開始されたときに通知する。


#### アドネットワーク毎の広告取得 結果

```
- (void)vampLoadResult:(NSString *)placementId success:(BOOL)success
adnwName:(NSString *)adnwName message:(NSString *)message;
```

アドネットワーク毎の広告取得結果を通知。（success,failedどちらも通知）  
失敗しても、次のアドネットワークがあれば、広告取得を試みます。  
最終的に全てのアドネットワークの広告在庫が無ければ  
vampDidFailedToLoadのNO_ADSTOCKが通知されるので、ここで処理を止めないでください。  
~~この通知をもとにshowしないようご注意ください。showする判定は、onReceiveを受け取ったタイミングで判断ください。~~

#### 期限切れ
`- (void)vampDidExpired:(NSString *)placementId;`

vampDidReceiveを受けてからの有効期限（55分）が切れました。showするには再度loadを行う必要が有ります

### 6. テストモード

テストモードをONにすることで、テスト広告による表示確認が可能です。  
（アプリをリリースするときは必ず本コードは削除してください）

```
VAMP.setTestMode(true)
```

### 7. デバッグモード

デバッグモードをONにすることで、詳細なログが出力されます。  
（アプリをリリースするときは必ず本コードは削除してください）

```
VAMP.setDebugMode(true)
```

### 8. 初期化メディエーション
アドネットワークのSDKを初期化します。

```
// 全てデフォルト値（initializeState:AUTO、duration:10）
- (void)initializeAdnwSDK:(NSString *)placementId;
```
```
self.adReward.initializeAdnwSDK("{広告枠ID}", initializeState:VAMPInitializeState.AUTO, duration:10)
```

4つのモードがあり、ALLは全てのアドネットワークを初期化。WEIGHTは配信比率が高いものを１つ初期化。AUTOはネット接続環境がWi-FiならALL、それ以外ならWEIGTHになります。WIFI_ONLYは接続環境がキャリア回線の時はアドネットワークを初期化せず、WiFi環境時のみアドネットワーク全てを初期化します。

durationは複数のアドネットワークSDKを初期化する際の実行する間隔を指定できます。間隔は4秒〜60秒で設定できます。デフォルトは10秒です。

### 9. 注意事項

- 通信状況や動画広告によってはロードに時間がかかる場合があります。特に各アドネットワークの初回のロードは時間がかかる傾向にありますのでご注意ください。
- 自社広告・純広告でLINEスタンプ、LINE着せかえ機能を使う場合は、info.plistに以下を追記する必要があります。  

```
<key>LSApplicationQueriesSchemes</key>
<array>
    <string>line</string>
</array>
```

### 10. MoPub SDKのインストール手順
MoPub SDKを利用する場合は以下のいずれかの方法によりインストールを行なってください。
インストールを行なったら[必要なフレームワーク](#mopub)を追加してください。
#### 1.MoPub SDKのインストール
※ MoPubは以下の**Download the MoPub iOS SDK**の**MoPub Base SDK.zip**もしくは**MoPub Base SDK Excluding Native.zip**をダウンロードしてください。
https://developers.mopub.com/docs/ios/getting-started/  

MoPubの全ての機能を利用する場合は**MoPub Base SDK.zip**、ネイティブ広告を利用しない場合は**MoPub Base SDK Excluding Native.zip**をご利用ください。
MoPubSDKフォルダをXcodeのプロジェクトナビゲータにドラッグ&ドロップします（ "Copy items into destination group’s folder"のチェックをオンにしてください）。

#### 2.Gitを使う
以下のコマンドでMoPub SDKをクローンしてください。
~~~
git clone git://github.com/mopub/mopub-ios-sdk.git
~~~

#### 3.CocoaPodsを使う
CocoaPodsを使用してプロジェクトにMoPub SDKをダウンロードして組み込むには、プロジェクトのpodfileに次の行を追加します。
~~~
pod 'mopub-ios-sdk'
~~~
pod installまたはpod updateを実行するとMoPub SDKを使用できるようになります。
### 11. FAQ
その他不明点や各アドネットワークの最新の対応OSバージョンは下記からご確認ください。
https://ad-generation.jp/support/help/faqs/rewardedvideoad#q9
