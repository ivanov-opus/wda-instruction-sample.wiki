### Set up WebDriverAgent settings in Xcode

1. Open `WebDriverAgent.xcodeproject` in Xcode.
2. `File` > `Project` `Settings` > `Build System`: `Legacy Build System`
<a href="images//xcode-legacy-1.png">[[images/xcode-legacy-1.png]]</a>
<a href="images//xcode-legacy-2.png">[[images/xcode-legacy-2.png]]</a>
3. Select `WebDriverAgentRunner` from the Target list.
4. Select `Build Settings`
5. Change the `Product Bundle Identifier` according to your app identifier.
<a href="images//xcode-bundle.png">[[images/xcode-bundle.png]]</a>
<a href="images//xcode-bundle-2.png">[[images/xcode-bundle-2.png]]</a>
6. Select `Signing & Capabilities`
7. Uncheck the `Automatically manage signing` button
8. Click on `Provisioning profile` and select `Download profile...`
<a href="images//provisioning-8.png">[[images/provisioning-8.png]]</a>
9. Select your provisioning profile and click `Select profile`
<a href="images//provisioning-9.png">[[images/provisioning-9.png]]</a>


### Build and save `.xctestrun` file

#### Real device

1. Select `WebDriverAgentRunner` scheme and `Any iOS Device (arm64, armv7)` build target.
<a href="images//xcode-buildtarget.png">[[images/xcode-buildtarget.png]]</a>
<a href="images//xcode-buildintegrated.png">[[images/xcode-buildintegrated.png]]</a>
2. Select `Product` > `Build For` > `Testing`.
<a href="images//xcode-build.png">[[images/xcode-build.png]]</a>
   * Alternatively run this command in terminal to build a xctestrun file for real devices:
      > xcodebuild \\<br>
      > -project `/Path-to-WebDriverAgent/WebDriverAgent.xcodeproj` \\<br>
      > -scheme WebDriverAgentRunner \\<br>
      > -destination "generic/platform=iOS" \\<br>
      > -allowProvisioningUpdates \\<br>
      > -allowProvisioningDeviceRegistration \\<br>
      > build-for-testing
3. In Xcode open the `Product` folder and right click on the `WebDriverAgentLib.framework`
4. Select `Show in Finder`. This will open the contents of the folder inside of the build folder.
<a href="images//xctestrun-1.png">[[images/xctestrun-1.png]]</a>
5. Navigate upward of this folder (`cmd + up`).
6. Save the contents of build folder in your preferred location. Contents are `.xctestrun` and `Debug-iphoneos` folder. They are needed to run the WebDriverAgent.
   1. You can also access the build folder manually:
        > ~/Library/Developer/Xcode/DerivedData/WebDriverAgent.../Build/Products/ 

#### Simulator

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
<a href="images//xctestrun-1.png">[[images/xctestrun-1.png]]</a>
4. Navigate upward of this folder (cmd + up).
5. Save the contents of build folder in your preferred location. Contents are `.xctestrun` and `Debug-iphonesimulator` folder. They are needed to run the WebDriverAgent.
   1. You can also access the build folder manually:
        > ~/Library/Developer/Xcode/DerivedData/WebDriverAgent.../Build/Products/