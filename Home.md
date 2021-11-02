# iOS WebDriverAgent connection prerequisites

1. <a href="#prereq">Main prerequisites</a>'
2. <a href="#required">Required software</a>'
3. <a href="#tested">Tested configurations</a>'
4. <a href="#build">Build preparation</a>'
5. <a href="#testing">iOS testing</a>'

<a name="prereq">

## **Main prerequisites**

1. MacOS device
2. Node.js (WebDriverAgent's requirement)
3. Apple Developer Account (only to build the `.xctestrun` file)

## **Required software** <br>

* Xcode (>= 10.1. Different Xcode versions support different iOS versions)
* Homebrew 
    > `$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
* Appium's fork of WebDriverAgent 
    > https://github.com/appium/WebDriverAgent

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

## **Procedure**

1. Set up WebDriverAgent settings in Xcode
    1. Open `WebDriverAgent.xcodeproject` in Xcode
    2. Select `WebDriverAgentRunner` from the Target list.
    3. legacy build system
    4. developer.apple.com
    5. registration
    6. new profile
    7. provisioning profile
    8. TODO s kartinkami. No chtobi i bez kartinki mojno bilo ponyat'
    9. 
    10. Select `Signing & Capabilities`
    11. Set up according to the Apple Developer Account.
    12. Select `Build Settings`
    13. Change the Product Bundle Identifier according to your preferences.
2. Build a `.xctestrun` file
   1. Run this command in terminal to build a xctestrun file for real devices:
      > xcodebuild \\<br>
      > -project `/Path-to-WebDriverAgent/WebDriverAgent.xcodeproj` \\<br>
      > -scheme WebDriverAgentRunner \\<br>
      > -destination "generic/platform=iOS" \\<br>
      > -allowProvisioningUpdates \\<br>
      > -allowProvisioningDeviceRegistration \\<br>
      > build-for-testing
   2. Run this command in terminal to build a xctestrun file for simulator:
      > xcodebuild \\<br>
      > -project `/Path-to-WebDriverAgent/WebDriverAgent.xcodeproj` \\<br>
      > -scheme WebDriverAgentRunner \\<br>
      > -destination "generic/platform=iOS Simulator" \\<br>
      > -allowProvisioningUpdates \\<br>
      > -allowProvisioningDeviceRegistration \\<br>
      > build-for-testing
3. Save the contents of this folder in a different folder. Contents are `.xctestrun` and `Debug-iphoneos` folder. They are needed to run the WebDriverAgent.
    > ~/Library/Developer/Xcode/DerivedData/WebDriverAgent-gingmlxdcdrzslgvrqvfpkimpowl/Build/Products/ 
4. Set up monoAITester's iOS settings.
   1. Set `.xctestrun` folder.
   2. Set Xcode's folder.

## **Other**
Using a `.xctestrun` file from a different version of Xcode may result in errors. For example, using a `.xctestrun` file built by Xcode 10.1 on Xcode 12.5.1.