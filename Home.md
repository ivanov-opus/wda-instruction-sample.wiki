# iOS WebDriverAgent connection prerequisites

1. <a href="#prereq">Main prerequisites</a>
2. <a href="#required">Required software</a>
3. <a href="#tested">Tested configurations</a>
4. <a href="#buildprep">Build preparation</a>
5. <a href="#testing">iOS testing</a>

<a name="prereq">

## **Main prerequisites**

1. MacOS device
2. Node.js (WebDriverAgent's requirement)
3. Apple Developer Program Membership

<a name="required">

## **Required software** <br>

* Xcode (>= 10.1. Different Xcode versions support different iOS versions)
* Homebrew 
    > `$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
* Appium's fork of WebDriverAgent 
    > https://github.com/appium/WebDriverAgent

<a name="tested">

## **Tested configurations:**

### Configuration 1
* MacBookPro 13-inch 2017
  * MacOS Big Sur 11.5.2
  * 2.3GHz 2-core Intel Core i5
  * 8 GB RAM
* iPhone 8 iOS 14.6
* Node.js v16.8.0
* WebDriverAgent commit 3a4e847
* Xcode 12.5.1
* Xcode 10.1

### Configuration 2

<a name="buildprep">

## **Build preparation**

### Create a provisioning profile

 1. Log in to https://developer.apple.com.
 2. Register the testing devices at https://developer.apple.com/account/resources/devices/list.
 3. Create an app identifier at https://developer.apple.com/account/resources/identifiers/list.
 4. Create and download a provisioning profile at https://developer.apple.com/account/resources/profiles/list.

## **Prepare a `.xctestrun` file**

### Set up WebDriverAgent settings in Xcode

 1. Open `WebDriverAgent.xcodeproject` in Xcode.
 2. `File` > `Project` `Settings` > `Build System`: `Legacy Build System`
  [[images/xcode-legacy-1.png]]
  [[images/xcode-legacy-2.png]]
 3. Select `WebDriverAgentRunner` from the Target list.
 4. Select `Build Settings`
 5. Change the `Product Bundle Identifier` according to your app identifier.
 6. Select `Signing & Capabilities`
 7. Uncheck the `Automatically manage signing` button
 8. Click on `Provisioning profile` and select `Download profile...`
 9. Select your provisioning profile and click `Select profile`

### Build and save `.xctestrun` file

#### Real device

1. Select `WebDriverAgentRunner` scheme and `Any iOS Device (arm64, armv7)` build target.
2. Select `Product` > `Build For` > `Testing`.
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
5. Navigate upward of this folder (cmd + up).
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
4. Navigate upward of this folder (cmd + up).
5. Save the contents of build folder in your preferred location. Contents are `.xctestrun` and `Debug-iphonesimulator` folder. They are needed to run the WebDriverAgent.
   1. You can also access the build folder manually:
        > ~/Library/Developer/Xcode/DerivedData/WebDriverAgent.../Build/Products/ 

<a name="testing">

## Set up monoAITester's iOS settings.
   1. Start monoAITester
   2. Open iOS settings.
   3. Set `.xctestrun` folders for simulator and real device.
   4. Set Xcode's folder (optional).

## **Other**
Using a `.xctestrun` file from a different version of Xcode may result in errors. For example, using a `.xctestrun` file built by Xcode 10.1 on Xcode 12.5.1.