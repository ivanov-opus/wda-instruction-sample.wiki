### WebDriverAgentをダウンロード
1. 以下のリポジトリをCloneする
https://github.com/appium/WebDriverAgent
または、リリースページからダウンロードする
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

参照：[Build-preparation](Build-preparation)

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
4. `Show in Finder`を選択する
※ ビルドフォルダーをFinderで開く
<p align="center"><img src="images/xctestrun-1.png" width="500"></p>

5. 親フォルダーに移動 (`cmd + up`).
6. フォルダーの中身をMonoAITesterのioswdarunner/binフォルダーに移動する
※ フォルダーの中に`.xctestrun`ファイルと`Debug-iphoneos`フォルダーがあるはず。デバイス上にWebDriverAgentを起動するために必要なファイルです
   1. ビルドフォルダに手動でアクセスすることもできる:
        > ~/Library/Developer/Xcode/DerivedData/WebDriverAgent.../Build/Products/ 

#### Simulator用のビルド

1. Run this command in terminal to build a xctestrun file for simulator:
      > xcodebuild \\<br>
      > -project `/Path-to-WebDriverAgent/WebDriverAgent.xcodeproj` \\<br>
      > -scheme WebDriverAgentRunner \\<br>
      > -destination "generic/platform=iOS Simulator" \\<br>
      > -allowProvisioningUpdates \\<br>
      > -allowProvisioningDeviceRegistration \\<br>
      > build-for-testing
2. In Xcode open the `Product` folder and right click on the `WebDriverAgentLib.framework`
3. Select `Show in Finder`. This will open the contents of the folder inside of the build folder.
<p align="center"><img src="images/xctestrun-1.png" width="500"></p>

4. Navigate upward of this folder (cmd + up).
5. Save the contents of build folder in your preferred location. Contents are `.xctestrun` and `Debug-iphonesimulator` folder. They are needed to run the WebDriverAgent.
   1. You can also access the build folder manually:
        > ~/Library/Developer/Xcode/DerivedData/WebDriverAgent.../Build/Products/