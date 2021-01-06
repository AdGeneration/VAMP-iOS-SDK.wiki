iOS14からはApp Tracking Transparencyを使って、アプリトラッキングの承認リクエストをするためのダイアログを表示しユーザが許可するまでIDFAを取得できなくなりました。   
このダイアログを提示しない場合、IDFAは0となり、広告収入の損失に繋がる可能性があります。

このドキュメントでは、iOS14をサポートするために必要な対応について説明します。

※AppleはApp Tracking Transparencyを使ってアプリトラッキングの承認リクエストをする対応を来年まで延期し、それまでは、アプリトラッキングの承認リクエストがなくてもIDFAを取得できます。  
詳しくは[こちら](https://developer.apple.com/news/?id=hx9s63c5)をご覧ください。

# App Tracking Transparencyでユーザの許諾をリクエスト
## 1. Info.plistにNSUserTrackingUsageDescriptionを追加する
IDFAを取得するためにApp Tracking Transparencyでユーザの許諾をリクエストするためにはInfo.plistに**NSUserTrackingUsageDescription**をキーに使用方法の説明を追加する必要があります。

※説明を追加せずにユーザの許諾をリクエストしようとするとアプリがクラッシュします。  
※以下は説明文のサンプルです。

```xml
<key>NSUserTrackingUsageDescription</key>
<string>App would like to access IDFA for tracking purpose</string>
```

この説明文は以下のようにダイアログ内で表示されます。

<a href="images/man_att_description_in_dialog.png" target="ios_man"><kbd><img src="images/man_att_description_in_dialog.png" width="354" alt="ATTダイアログ内でのDescriptionの表示"></kbd></a>

このダイアログを表示するには、`ATTrackingManager`の`requestTrackingAuthorizationWithCompletionHandler`を実装します。

完了コールバックを取得してから広告をロードすることをお勧めします。

```objc
#import <AppTrackingTransparency/AppTrackingTransparency.h>
...

- (void)requestIDFA {
  [ATTrackingManager requestTrackingAuthorizationWithCompletionHandler:^(ATTrackingManagerAuthorizationStatus status) {
  }];
}
```

# SKAdNetworkの設定
IDFAの取得が困難になったこともあり、多くのアドネットワークはAppleが提供する[SKAdNetwork](https://developer.apple.com/documentation/storekit/skadnetwork)を使用してアプリのインストールをアトリビューションしています。  

SKAdNetworkを有効にするには`SKAdnetworkItems`をキーにして各アドネットワークのIDを`SKAdNetworkIdentifier`をキーにして追加します。  

```xml
<key>SKAdNetworkItems</key>
  <array>
    <dict>
      <key>SKAdNetworkIdentifier</key>
      <string>348L86ZLVX.skadnetwork</string>
    </dict>
  </array>
```

<a href="images/man_sk_adnnetwork_items_inf_info.png" target="ios_man"><kbd><img src="images/man_sk_adnnetwork_items_inf_info.png" width="600" alt="SKAdNetworkItemsの設定"></kbd></a>

各社のSKAdNetworkIdentifierの一覧は[こちら](https://ad-generation.jp/support/adg-help/Implementation-guide/skadnetworkid)からご覧になれます。

※SKAdNetworkIdentifierは将来追加される可能性があります。
