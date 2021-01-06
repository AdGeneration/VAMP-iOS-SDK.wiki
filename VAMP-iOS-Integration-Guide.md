
<!-- TOC -->

- [Integration Guide](#integration-guide)
    - [SDKの動作確認環境](#sdkの動作確認環境)
- [SDKインストール手順](#sdkインストール手順)
  - [1. 動画リワード用SDKのインストール](#1-動画リワード用sdkのインストール)
  - [2. 接続先アドネットワークSDKのインストール](#2-接続先アドネットワークsdkのインストール)
  - [2.1 手動でインストール](#21-手動でインストール)
  - [2.2 CocoaPodsでインストール](#22-cocoapodsでインストール)
    - [Podfileの生成](#podfileの生成)
    - [Podfileを編集](#podfileを編集)
    - [ライブラリのインストール](#ライブラリのインストール)
    - [動作確認](#動作確認)
  - [3. その他frameworkの追加](#3-その他frameworkの追加)
    - [VAMP.framework](#vampframework)
    - [AppLovinSDK.framework](#applovinsdkframework)
    - [FBAudienceNetwork.framework](#fbaudiencenetworkframework)
    - [FBSDKCoreKit.framework](#fbsdkcorekitframework)
    - [Maio.framework](#maioframework)
    - [NendAd.framework](#nendadframework)
    - [Tapjoy.framework](#tapjoyframework)
    - [UnityAds.framework](#unityadsframework)
    - [BUAdSDK.framework](#buadsdkframework)
    - [FiveAd.framework](#fiveadframework)
    - [Build Settingsの修正](#build-settingsの修正)
    - [info.plistの設定](#infoplistの設定)
    - [AdMobの設定](#admobの設定)
    - [Pangle(TikTok Audience Network)の設定](#pangletiktok-audience-networkの設定)
  - [Swiftでの実装](#swiftでの実装)
    - [4-1. 広告表示の実装](#4-1-広告表示の実装)
    - [5-1. 実装方法](#5-1-実装方法)
      - [初期設定](#初期設定)
      - [広告の読み込み](#広告の読み込み)
      - [表示（再生）](#表示再生)
      - [広告枠ID](#広告枠id)
  - [Objective-Cでの実装](#objective-cでの実装)
    - [4-2. 広告表示の実装](#4-2-広告表示の実装)
    - [5-2. 実装方法](#5-2-実装方法)
      - [初期設定](#初期設定-1)
      - [広告の読み込み](#広告の読み込み-1)
      - [表示（再生）](#表示再生-1)
      - [広告枠ID](#広告枠id-1)
  - [デリゲート](#デリゲート)
    - [広告表示準備完了](#広告表示準備完了)
    - [失敗](#失敗)
    - [広告を閉じる](#広告を閉じる)
    - [インセンティブ付与通知](#インセンティブ付与通知)
    - [アドネットワーク毎の広告取得 開始](#アドネットワーク毎の広告取得-開始)
    - [アドネットワーク毎の広告取得 結果](#アドネットワーク毎の広告取得-結果)
    - [期限切れ](#期限切れ)
  - [6. テストモード](#6-テストモード)
    - [Objective-C](#objective-c)
    - [Swift](#swift)
  - [7. デバッグモード](#7-デバッグモード)
    - [Objective-C](#objective-c-1)
    - [Swift](#swift-1)
  - [8. 注意事項](#8-注意事項)
  - [9. FAQ](#9-faq)

<!-- /TOC -->
<a id="markdown-integration-guide" name="integration-guide"></a>
## Integration Guide
* [最新ReleaseNote](https://github.com/AdGeneration/VAMP-iOS-SDK/releases)
* 対象OSバージョン：iOS 9.0以降
* 対象Xcodeバージョン：Xcode 9.2以降

<a id="markdown-sdkの動作確認環境" name="sdkの動作確認環境"></a>
#### SDKの動作確認環境

|             |ver.          |
|:-----------:|:------------:|
|Xcode        |12.0   |

<a id="markdown-sdkインストール手順" name="sdkインストール手順"></a>
## SDKインストール手順

開発環境としてXcodeを利用し、iOSアプリケーション開発に必要な環境がインストールされていることを前提としています。

<a id="markdown-1-動画リワード用sdkのインストール" name="1-動画リワード用sdkのインストール"></a>
### 1. 動画リワード用SDKのインストール
SDKを以下よりダウンロードしてください。  
https://github.com/AdGeneration/VAMP-iOS-SDK/releases  

※**アドネットワーク各社のSDK**も併せてダウンロードしてください。  
※`AdMob`を使用される場合は`VAMP_iOS_v[VERSION].zip`、使用されない場合は`VAMP_iOS_v[VERSION]_no_admob.zip`をご使用ください。

ダウンロードした`VAMP.embeddedframework`とアドネットワーク各社のSDKをXcodeのプロジェクトナビゲータにドラッグ＆ドロップします。  
"Copy items if needed"にチェックがついていることを確認して、Finishを押します。  

<a href="images/man_copy_items_if_needed.png" target="ios_man"><kbd><img src="images/man_copy_items_if_needed.png" width="600" alt="SDKのインポート"></kbd></a>

<a id="markdown-2-接続先アドネットワークsdkのインストール" name="2-接続先アドネットワークsdkのインストール"></a>
### 2. 接続先アドネットワークSDKのインストール
<a id="markdown-21-手動でインストール" name="21-手動でインストール"></a>
### 2.1 手動でインストール
VAMP以外に以下のアドネットワークはCocoaPodsでのインストールがサポートされていないため、手動でインストールする必要があります。
* LINEAds (FIVE)
  * FiveAd.framework

<a id="markdown-22-cocoapodsでインストール" name="22-cocoapodsでインストール"></a>
### 2.2 CocoaPodsでインストール
<a id="markdown-podfileの生成" name="podfileの生成"></a>
#### Podfileの生成
プロジェクト([プロジェクト名].xcodeproj)のあるディレクトリで以下のコマンドを実行します。
```
$ pod init
```
このコマンドでPodfileが生成されます。  
<a id="markdown-podfileを編集" name="podfileを編集"></a>
#### Podfileを編集
各アドネットワークSDKのバージョンについては[リリースノート](https://github.com/AdGeneration/VAMP-iOS-SDK/releases/)をご確認ください。

* AppLovin
```
pod 'AppLovinSDK', '[VERSION]'
```

* AdMob
```
pod 'Google-Mobile-Ads-SDK', '[VERSION]'
```

* Facebook Audience Network

```
pod 'FBAudienceNetwork', '[VERSION]'
```

* maio
```
pod 'MaioSDK', '[VERSION]'
```

* nend
```
pod 'NendSDK_iOS', '[VERSION]'
```

* Tapjoy
```
pod 'TapjoySDK', '[VERSION]'
```

* UnityAds
```
pod 'UnityAds', '[VERSION]'
```

* Pangle (TikTok Audience Network)
```
pod 'Bytedance-UnionAD', '[VERSION]'
```

<a id="markdown-ライブラリのインストール" name="ライブラリのインストール"></a>
#### ライブラリのインストール
  - 初回のインストール
    ```
    $ pod install
    ```
  
  - Podsファイルの更新(ライブラリの追加、更新)
    ```
    $ pod update
    ```
    
<a id="markdown-動作確認" name="動作確認"></a>
#### 動作確認
podのコマンドを実行したディレクトリ配下に[プロジェクト名].xcworkspaceというファイルが生成されます。
[プロジェクト名].xcodeprojを開くのではなく、[プロジェクト名].xcworkspaceというファイルを開いて実行します。

<a id="markdown-3-その他frameworkの追加" name="3-その他frameworkの追加"></a>
### 3. その他frameworkの追加

Xcodeのプロジェクトナビゲータからプロジェクトファイルを選択し、<br>
"TARGETS" > アプリケーションスキーマ > "General"タブ > "Linked Frameworks and Libraries"
の+ボタンから、各SDKが使用するframeworkの追加をしてください。

"（Optional）"と記載しているものは、StatusをOptionalにしてください。

<a id="markdown-vampframework" name="vampframework"></a>
#### VAMP.framework

* AdSupport.framework
* AVFoundation.framework
* CoreMedia.framework
* CoreTelephony.framework
* MediaPlayer.framework
* SafariServices.framework
* StoreKit.framework
* SystemConfiguration.framework
* UIKit.framework
* WebKit.framework

上記frameworkに加え、以下の各接続先アドネットワークに必要なframeworkを追加してください。

<a id="markdown-applovinsdkframework" name="applovinsdkframework"></a>
#### AppLovinSDK.framework

- AdSupport.framework
- Audiotoolbox.framework
- AVFoundation.framework
- CoreGraphics.framework
- CoreMedia.framework
- CoreTelephony.framework
- SafariServices.framework
- StoreKit.framework
- SystemConfiguration.framework
- SafariServices.framework
- UIKit.framework
- WebKit.framework
- libz.tbd

<a id="markdown-fbaudiencenetworkframework" name="fbaudiencenetworkframework"></a>
#### FBAudienceNetwork.framework
※ FBAudienceNetwork.framework(v5.0.0以降)では以下のframeworkを追加しないとクラッシュします
- CoreFoundation.framework(Optional)

<a id="markdown-fbsdkcorekitframework" name="fbsdkcorekitframework"></a>
#### FBSDKCoreKit.framework
- Accelerate.framework
- Accounts.framework
- CoreLocation.framework
- Social.framework
- Security.framework
- QuartzCore.framework
- CoreGraphics.framework
- UIKit.framework
- Foundation.framework
- AudioToolbox.framework

<a id="markdown-maioframework" name="maioframework"></a>
#### Maio.framework

なし

<a id="markdown-nendadframework" name="nendadframework"></a>
#### NendAd.framework
- AdSupport.framework
- Security.framework
- ImageIO.framework
- AVFoundation.framework
- CoreMedia.framework
- SystemConfiguration.framework
- WebKit.framework
- AVKit.framework
- libxml2.tbd
- CoreLocation.framework(Optional)
- CoreMotion.framework(Optional)
- CoreTelephony.framework(Optional)

<a id="markdown-tapjoyframework" name="tapjoyframework"></a>
#### Tapjoy.framework

- AdSupport.framework
- CFNetwork.framework
- CoreData.framework
- CoreGraphics.framework
- CoreLocation.framework (SDK 11.9.0 以降ではオプション)
- CoreMotion.framework
- CoreTelephony.framework (古いバージョンのiOSと互換性が必要な場合はオプション)
- Foundation.framework
- ImageIO.framework (SDK 11.10 以降)
- libc++
- libsqlite3.0
- libxml2
- libz
- MapKit.framework
- MediaPlayer.framework
- MobileCoreServices.framework
- PassKit.framework(古いバージョンのiOSと互換性が必要な場合はオプション)
- QuartzCore.framework
- Security.framework
- StoreKit.framework (古いバージョンのiOSと互換性が必要な場合はオプション)
- SystemConfiguration.framework
- UIKit.framework
- WebKit.framework

<a id="markdown-unityadsframework" name="unityadsframework"></a>
#### UnityAds.framework

なし

<a id="markdown-buadsdkframework" name="buadsdkframework"></a>
#### BUAdSDK.framework
- StoreKit.framework
- MobileCoreServices.framework
- WebKit.framework
- MediaPlayer.framework
- CoreMedia.framework
- CoreLocation.framework
- AVFoundation.framework
- CoreTelephony.framework
- SystemConfiguration.framework
- AdSupport.framework
- CoreMotion.framework
- Accelerate.framework
- libresolv.9.tbd
- libc++.tbd
- libz.tbd
- libsqlite3.tbd
- libbz2.tbd
- libxml2.tbd
- Detailed Steps:
- Add the imageio. framework if the above dependency library is still reporting errors.

<a id="markdown-fiveadframework" name="fiveadframework"></a>
#### FiveAd.framework
- AdSupport.framework
- AVFoundation.framework
- CoreMedia.framework
- CoreTelephony.framework
- SystemConfiguration.framework
- AudioToolbox.framework
- WebKit.framework
- StoreKit.framework
<a id="markdown-build-settingsの修正" name="build-settingsの修正"></a>
#### Build Settingsの修正

Build SettingsのLinking > Other Linker Flagsに"-ObjC"を指定してください。

<a href="images/man_objective_c_bridging_header.png" target="ios_man"><kbd><img src="images/man_objective_c_bridging_header.png" width="600" alt="Other Linker Flagsの設定"></kbd></a>

<a id="markdown-infoplistの設定" name="infoplistの設定"></a>
#### info.plistの設定
iOS14でデフォルトのブラウザAppをChromeに切り替えた際に正しく遷移できなくなるケースがあるため、info.plistに↓追記必須となります
```xml
<key>LSApplicationQueriesSchemes</key>
    <array>
        <string>http</string>
        <string>https</string>
    </array>
```

<a id="markdown-admobの設定" name="admobの設定"></a>
#### AdMobの設定
AdMob v7.42.0からはAdMobのapp IDをInfo.plistに追加する必要があります。  
```xml
<key>GADApplicationIdentifier</key>
<string>ca-app-pub-3940256099942544~1458002511</string>
```

<a href="images/man_admob_info_plist.png" target="ios_man"><kbd><img src="images/man_admob_info_plist.png" width="600" alt="AdMobのAppIDの設定"></kbd></a>

※上記のIDはTest IDなので実際のapp IDを使用してください。
もし追加していない場合は以下のメッセージがログに出力され、クラッシュします。  
"The Google Mobile Ads SDK was initialized incorrectly."  

※使用されない場合は`VAMP_iOS_v[VERSION]_no_admob.zip`をご使用ください。

<a id="markdown-pangletiktok-audience-networkの設定" name="pangletiktok-audience-networkの設定"></a>
#### Pangle(TikTok Audience Network)の設定
プロジェクトplistファイルでApp Transport Security Settingsを追加するには、まず左側の展開矢印をクリックし、さらに右側のプラスマークをクリックすると、自動的にAllow Arbitrary Loadsオプションが追加され、値がYESに変更されます。  
Pangle SDK APIは全HTTPSをサポートしていますが、広告主のクリエイティブが非HTTPSの場合もあります。

```xml
<key>NSAppTransportSecurity</key>
<dict>
<key>NSAllowsArbitraryLoads</key>
<true/>
</dict>
```

<a id="markdown-swiftでの実装" name="swiftでの実装"></a>
### Swiftでの実装

プロジェクト直下に、以下の一行を追記したhファイルを作成します（例ではHeader.h）。

`#import <VAMP/VAMP.h>`

Build Settingsの「SwiftCompiler-Code Generation」内の「Objective-C Bridging Header」にHeader.hを設定します。

<a href="images/man_objective_c_bridging_header.png" target="ios_man"><kbd><img src="images/man_objective_c_bridging_header.png" width="600" alt="Objective-C Bridging Headerの設定"></kbd></a>

<a id="markdown-4-1-広告表示の実装" name="4-1-広告表示の実装"></a>
#### 4-1. 広告表示の実装

VAMP.frameworkをインポートして、VAMPデリゲートをセットしてください。

```swift
import VAMP

class VideoSingleViewController:UIViewController, VAMPDelegate {
```

<a id="markdown-5-1-実装方法" name="5-1-実装方法"></a>
#### 5-1. 実装方法


<a id="markdown-初期設定" name="初期設定"></a>
##### 初期設定
```swift
    let pubId:String! = "*****" // 広告枠IDを設定してください

    override func viewDidLoad() {
        super.viewDidLoad()
        self.adReward = VAMP()
        self.adReward.setPlacementId(self.pubId)
        self.adReward.delegate = self
    }
```

AdGeneration管理画面で発行された広告枠IDを*****に設定します。

<a id="markdown-広告の読み込み" name="広告の読み込み"></a>
##### 広告の読み込み

```swift
    self.adReward.load()
```

広告の読み込み完了時にはvampDidReceiveが通知されます。

<a id="markdown-表示再生" name="表示再生"></a>
##### 表示（再生）

```swift
    self.adReward.show(from: self)
```

<a id="markdown-広告枠id" name="広告枠id"></a>
##### 広告枠ID

```swift
    self.adReward.setPlacementId(self.pubId)
```

AdGenerationの管理画面から取得してください。

各メソッドの仕様やオプションについては、iOSリファレンスをご参照ください。

https://github.com/AdGeneration/VAMP-iOS-SDK/wiki/VAMP-iOS-API-Reference

<a id="markdown-objective-cでの実装" name="objective-cでの実装"></a>
### Objective-Cでの実装
<a id="markdown-4-2-広告表示の実装" name="4-2-広告表示の実装"></a>
#### 4-2. 広告表示の実装

VAMP.frameworkをインポートして、VAMPデリゲートをセットしてください。

```objc
#import <VAMP/VAMP.h>

@interface VideoSingleViewController : UIViewController<VAMPDelegate>

```

<a id="markdown-5-2-実装方法" name="5-2-実装方法"></a>
#### 5-2. 実装方法


<a id="markdown-初期設定-1" name="初期設定-1"></a>
##### 初期設定
```objc
  static NSString * const pubId = @"*****"; // 広告枠IDを設定してください

  - (void)viewDidLoad {
      [super viewDidLoad];

      self.adReward = [[VAMP alloc] init];
      [self.adReward setPlacementId:pubId];
      self.adReward.delegate = self;
  }
```

AdGeneration管理画面で発行された広告枠IDを*****に設定します。

<a id="markdown-広告の読み込み-1" name="広告の読み込み-1"></a>
##### 広告の読み込み

```objc
    [self.adReward load];
```

広告の読み込み完了時にはvampDidReceiveが通知されます。

<a id="markdown-表示再生-1" name="表示再生-1"></a>
##### 表示（再生）

```objc
    [self.adReward showFromViewController:self];
```

<a id="markdown-広告枠id-1" name="広告枠id-1"></a>
##### 広告枠ID

```objc
    [self.adReward setPlacementId:pubId];
```

AdGenerationの管理画面から取得してください。

各メソッドの仕様やオプションについては、iOSリファレンスをご参照ください。

https://github.com/AdGeneration/VAMP-iOS-SDK/wiki/VAMP-iOS-API-Reference


<a id="markdown-デリゲート" name="デリゲート"></a>
### デリゲート

<a id="markdown-広告表示準備完了" name="広告表示準備完了"></a>
#### 広告表示準備完了

```objc
- (void)vamp:(VAMP *)vamp didReceiveAd:(VAMPAd *)ad;
```
広告のロードが成功したタイミングで呼び出されます。  
※v3.1.6からdidReceiveAdは非推奨です。  

<a id="markdown-失敗" name="失敗"></a>
#### 失敗
vampDidFailはv3.0.0からdeprecated
```objc
// 全アドネットワークにおいて広告が取得できなかったときに通知  
- (void)vamp:(VAMP *)vamp didFailToLoadWithError:(VAMPError *)error withAd:(VAMPAd *)ad;
  

// 広告の表示に失敗したときに通知  
- (void)vamp:(VAMP *)vamp didFailToShowWithError:(VAMPError *)error withAd:(VAMPAd *)ad;

```

失敗した際に呼び出されます。

- VAMPErrorCodeUnknown:不明なエラー（起動元アプリと接続できなくなった場合など）
- VAMPErrorCodeServerError:サーバー間通信エラー
- VAMPErrorCodeNoAdnetwork:配信可能なアドネットワークがない
- VAMPErrorCodeNeedConnection:通信不通
- VAMPErrorCodeMediationTimeout:タイムアウト
- VAMPErrorCodeUserCancel:ユーザ都合の途中終了
- VAMPErrorCodeNoAdStock:広告在庫がない or アドネットワーク側のエラー
- VAMPErrorCodeAdnetworkError:アドネットワーク側のエラー
- VAMPErrorCodeAdnetworkError:アドネットワーク側のエラー
- VAMPErrorCodeNotSupportedOsVersion:非対応OSバージョン
- VAMPErrorCodeInvalidParameter:パラメーターが不正
- VAMPErrorCodeFrequencyCapped:キャップにかかっている

<a id="markdown-広告を閉じる" name="広告を閉じる"></a>
#### 広告を閉じる

```objc
- (void)vamp:(VAMP *)vamp didCloseAd:(VAMPAd *)ad adClicked:(BOOL)adClicked;
```
広告を閉じたタイミングで呼び出されます。

<a id="markdown-インセンティブ付与通知" name="インセンティブ付与通知"></a>
#### インセンティブ付与通知

```objc
- (void)vamp:(VAMP *)vamp didCompleteAd:(VAMPAd *)ad;
```

動画再生完了時、または広告が閉じられた際にインセンティブ付与が可能な状態であれば呼び出されます。  
動画の再生を途中でキャンセルした場合は、本デリゲートは呼び出されません。

<a id="markdown-アドネットワーク毎の広告取得-開始" name="アドネットワーク毎の広告取得-開始"></a>
#### アドネットワーク毎の広告取得 開始

```objc
- (void)vamp:(VAMP *)vamp loadStartAd:(VAMPAd *)ad;
```

アドネットワーク毎の広告取得が開始されたときに通知します。


<a id="markdown-アドネットワーク毎の広告取得-結果" name="アドネットワーク毎の広告取得-結果"></a>
#### アドネットワーク毎の広告取得 結果

```objc
- (void)vamp:(VAMP *)vamp loadResultAd:(VAMPAd *)ad success:(BOOL)success message:(nullable NSString *)message;
```

アドネットワーク毎の広告取得結果を、success,failedのどちらの場合でも通知します。  
失敗しても次のアドネットワークがある場合、広告取得を実行します。  
最終的に全てのアドネットワークの広告在庫がない場合は、  
vampDidFailedToLoadのNO_ADSTOCKが通知されるため、ここで処理を止めないでください。  
~~この通知をもとにshowしないようご注意ください。showする判定は、onReceiveを受け取ったタイミングで判断ください。~~

<a id="markdown-期限切れ" name="期限切れ"></a>
#### 期限切れ
```objc
- (void)vamp:(VAMP *)vamp didExpireWithPlacementId:(NSString *)placementId;
```

didReceiveAdを受けてからの有効期限（55分）が切れた際に通知されます。  
広告を表示するためには、再度ロードを行う必要があります。

<a id="markdown-6-テストモード" name="6-テストモード"></a>
### 6. テストモード

テストモードをONにすることで、テスト広告による表示確認が可能です。  
（アプリをリリースするときは必ず本コードは削除してください）

<a id="markdown-objective-c" name="objective-c"></a>
#### Objective-C
```objc
[VAMP setTestMode:YES];
```

<a id="markdown-swift" name="swift"></a>
#### Swift
```swift
VAMP.setTestMode(true);
```

<a id="markdown-7-デバッグモード" name="7-デバッグモード"></a>
### 7. デバッグモード

デバッグモードをONにすることで、詳細なログが出力されます。  
（アプリをリリースするときは必ず本コードは削除してください）

<a id="markdown-objective-c-1" name="objective-c-1"></a>
#### Objective-C
```objc
[VAMP setDebugMode:YES];
```

<a id="markdown-swift-1" name="swift-1"></a>
#### Swift
```swift
VAMP.setDebugMode(true)
```

<a id="markdown-8-注意事項" name="8-注意事項"></a>
### 8. 注意事項

- 通信状況や動画広告によってはロードに時間がかかる場合があります。特に各アドネットワークの初回のロードは時間がかかる傾向にありますのでご注意ください。
- 自社広告・純広告でLINEスタンプ、LINE着せかえ機能を使う場合は、info.plistに以下を追記する必要があります。  

```xml
<key>LSApplicationQueriesSchemes</key>
<array>
    <string>line</string>
</array>
```

- iOS14でデフォルトのブラウザAppをChromeに切り替えた際に正しく遷移できなくなるケースがあります。以下をinfo.plistに追記することで回避することができます。
```xml
　<key>LSApplicationQueriesSchemes</key>
　　<array>
　　　<string>http</string>
　　　<string>https</string>
　　</array>
```

<a id="markdown-9-faq" name="9-faq"></a>
### 9. FAQ
その他不明点や、各アドネットワークの最新の対応OSバージョンは下記からご確認ください。  
https://ad-generation.jp/support/adg-help/ad-type/rewarded-video-ad
