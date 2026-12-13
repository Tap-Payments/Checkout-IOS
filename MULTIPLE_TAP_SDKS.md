# Using more than one Tap SDK

If your app also uses Card-iOS or TapApplePayKit-iOS, add all of Tap's SDKs the same way: all with Swift Package Manager, or all with CocoaPods. Checkout-IOS and Card-iOS share four libraries (`TapSwiftEntryKit`, `SharedDataModels-iOS`, `TapCardScannerWebWrapper-iOS` and `TapFontKit-iOS`), and all three use `TapCardVlidatorKit-iOS`. With a mix, the app gets those libraries twice.
