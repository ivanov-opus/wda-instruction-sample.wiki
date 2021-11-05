### WebDriverAgentをダウンロード
1. 以下のリポジトリをCloneする<br>
https://github.com/appium/WebDriverAgent<br>
または、リリースページからダウンロードする<br>
https://github.com/appium/WebDriverAgent/releases

### WebDriverAgentのXcodeプロジェクトをセットアップする

1. Xcodeで`WebDriverAgent.xcodeproject`ファイルを開く
2. `File` > `Project Settings`
<p align="center"><img src="images/xcode-legacy-1.png" height="400"></p>

`Build System`に`Legacy Build System`を設定する
<p align="center"><img src="images/xcode-legacy-2.png" width="500"></p>

3. ターゲット一覧から `WebDriverAgentRunner` を選択する
4. `Build Settings`を選択する
<p align="center"><img src="images/xcode-bundle.png" width="500"></p>

5. `Product Bundle Identifier`にApple Developerページで作成したアプリのidentifierを設定する
<p align="center"><img src="images/xcode-bundle-2.png" width="500"></p>

参照：[Provisioning-Profileを作成する](Provisioning-Profileを作成する)

6. `Signing & Capabilities`を設定する
7. `Automatically manage signing`のチェックを外す
8. `Provisioning profile`に`Download profile...`を選択する
<p align="center"><img src="images/provisioning-8.png" width="500"></p>

9. 表示された画面にApple Developerページで作成したProvisioning Profileを選択して、`Select profile`ボタンを押す
<p align="center"><img src="images/provisioning-9.png" width="500"></p>


### `.xctestrun`ファイルのビルドと保存

#### 実際のデバイス用のビルド

1. Schemeに`WebDriverAgentRunner`を選択し、ターゲットとして`Any iOS Device (arm64, armv7)`を選択する
<p align="center"><img src="images/xcode-buildintegrated.png" width="500"></p>
<p align="center"><img src="images/xcode-buildtarget.png" width="500"></p>

2. `Product` > `Build For` > `Testing`を選択する
<p align="center"><img src="images/xcode-build.png" width="500"></p>

   * 上記の操作をコマンドラインでも実行できる:
      > xcodebuild \\<br>
      > -project `/Path-to-WebDriverAgent/WebDriverAgent.xcodeproj` \\<br>
      > -scheme WebDriverAgentRunner \\<br>
      > -destination "generic/platform=iOS" \\<br>
      > -allowProvisioningUpdates \\<br>
      > -allowProvisioningDeviceRegistration \\<br>
      > build-for-testing
3. Xcodeの`Project Navigator`画面の`Product`フォルダーにある`WebDriverAgentLib.framework`に右クリック
4. `Show in Finder`を選択する</br>
※ ビルドフォルダーをFinderで開く
<p align="center"><img src="images/xctestrun-1.png" width="500"></p>

1. 親フォルダーに移動 (`cmd + up`).
2. フォルダーの中身をMonoAITesterのioswdarunner/bin/iphoneosフォルダーに移動する</br>
※ フォルダーの中に`.xctestrun`ファイルと`Debug-iphoneos`フォルダーがあるはず。デバイス上にWebDriverAgentを起動するために必要なファイルです
   1. ビルドフォルダに手動でアクセスすることもできる:
        > ~/Library/Developer/Xcode/DerivedData/WebDriverAgent.../Build/Products/ 

#### Simulator用のビルド
1. Schemeに`WebDriverAgentRunner`を選択し、ターゲットとして`iOS Simulators`の一つを選択する
<p align="center"><img src="images/xcode-buildintegrated.png" width="500"></p>
<p align="center"><img src="images/xctestrun-2.png" width="500"></p>

2. `Product` > `Build For` > `Testing`を選択する
<p align="center"><img src="images/xcode-build.png" width="500"></p>

   * 上記の操作をコマンドラインでも実行できる:
      > xcodebuild \\<br>
      > -project `/Path-to-WebDriverAgent/WebDriverAgent.xcodeproj` \\<br>
      > -scheme WebDriverAgentRunner \\<br>
      > -destination "generic/platform=iOS Simulator" \\<br>
      > -allowProvisioningUpdates \\<br>
      > -allowProvisioningDeviceRegistration \\<br>
      > build-for-testing
3. Xcodeの`Project Navigator`画面の`Product`フォルダーにある`WebDriverAgentLib.framework`に右クリック
4. `Show in Finder`を選択する</br>
※ ビルドフォルダーをFinderで開く
<p align="center"><img src="images/xctestrun-1.png" width="500"></p>

5. 親フォルダーに移動 (`cmd + up`).
6. フォルダーの中身をMonoAITesterのioswdarunner/bin/iphonesimulatorフォルダーに移動する</br>
※ フォルダーの中に`.xctestrun`ファイルと`Debug-iphonesimulator`フォルダーがあるはず。Simulator上にWebDriverAgentを起動するために必要なファイルです
   1. ビルドフォルダに手動でアクセスすることもできる:
        > ~/Library/Developer/Xcode/DerivedData/WebDriverAgent.../Build/Products/