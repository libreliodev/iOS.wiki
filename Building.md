### Building the app for testing
In order to test, you can use the Wind target.

### Building a customized app
The customized app can be built by replacing the contents of the Wind directory by customized graphic elements and settings.
There are 3 important plist files:
- `Application.plist` is the standard info.plist found in standard projects, as documented in the [Apple Documentation](https://developer.apple.com/library/ios/documentation/general/Reference/InfoPlistKeyReference/Articles/AboutInformationPropertyListFiles.html) . One important thing to mention is that you can disable Newsstand by removing `<key>UINewsstandApp</key><true/>`
- `Application_.plist` is a Librelio specific plist, which can contain the following keys:
 - `AppId`: the ID on the App Store. If this key is present, the "Rate This App" feature will be activated, if the key is omitted, it will not
 - `BarColor`: colors of bar items, separated by `;`, for example `Black;LightGray;White`
 - `CachePrices`: if the value of this key is Yes (string), the app will cache app store prices
 - `DownloadNewstandCovers`: if the value of this key is Yes (string), the app will download Newsstand covers
 - `CodeService` or `UserService`: the code of the service used to manage subscribers. Requires Librelio's Developer or Publisher [plans](http://www.librelio.com/#pricing)
 - `DfpPrefix`: the [DFP](https://github.com/libreliodev/google/wiki/DFP) code of the publisher (or Librelio's), followed by `_[client]_[app]`, for example `/166877488/numero_numero_`
 - `GoogleAnalyticsCode`: the Google Analytics Code used for tracking
 - `Languages`: if the app contains several languages, list of languages separated by comma, for example `gb,fr,it,de,cn,es`
 - `LibrelioClientId` and `LibrelioAppId`: when the app id is not in the standard for com.[client].[app], these keys contain the client id and app id
 - `SpecificAppStoreIDs`: a dictionary containing [properly named issues](https://github.com/libreliodev/php-sdk/wiki/Upload) and their correspondance with legacy names
 - `SharedSecret`: a code that can be generated on iTunes Connect, required for In App subscriptions
 - `Splash`: Deprecated 
- `Tabs.plist` is another Librelio specific plist, that defines the tabs displayed at the root level of the app. You can add as many tabs as you want in the app, by adding items in the root array of this plist, for example
 - `Magazines.plist?waupdate=30`:  displays the magazines grid view 
 - `file://localhost/`: displays the list of downloaded magazines
 - `http://www.mysite.com`: displays mysite.com

It's also possible to override the default translation files by adding `[languagecode].lproj/Application.strings` files to the app's resources (see https://github.com/libreliodev/iOS/issues/72)