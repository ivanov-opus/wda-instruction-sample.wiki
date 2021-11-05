# iOS WebDriverAgent connection prerequisites

## **Main prerequisites**

1. MacOS device
2. Node.js (WebDriverAgent's requirement)
3. Apple Developer Program Membership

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
* Mac mini (2018)
  * MacOS Big Sur 11.4
  * 3GHz 6-Core Intel Core i5
  * 32 GB RAM
* WebDriverAgent commit 2a21649
* Xcode 12.5.1

### Configuration 3
* MacBookPro 15-inch Mid 2015
  * MacOS Monterey 12.0.1
  * 2.2GHz 4-core Intel Core i7
  * 16 GB RAM
* iPhone 13 mini iOS 15.1
* WebDriverAgent commit 2a21649
* Xcode 13.1