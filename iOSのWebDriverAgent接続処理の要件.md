# iOSのWebDriverAgent接続処理の要件

## **要件：**

### ビルド環境：
1. MacOSデバイス
2. Node.js (WebDriverAgentの要件)
3. Apple Developer Program Membership
4. Xcode (>= 10.1. Xcodeバージョンによって対応するiOSバージョンが異なる)
5. Homebrew
    > `$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
6. AppiumのWebDriverAgent 
    > https://github.com/appium/WebDriverAgent

### テスト環境
1. MacOSデバイス
2. Apple Developer Program Membership（ビルドした方と同じグループ）
3. Xcode (>= 10.1. Xcodeバージョンによって対応するiOSバージョンが異なる)
※　MonoAITesterの接続処理がXcodeのCLI版をWebDriverAgentを起動するために使用する
4. Homebrew
※　iProxyを起動するために使用される
    > `$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
5. ビルドされたWebDriverAgent<br>
[xctestrun-file-preparation](xctestrun-file-preparation)

## **動作確認済み環境：**

### 環境１：
* MacBookPro 13-inch 2017
  * MacOS Big Sur 11.5.2
  * 2.3GHz 2-core Intel Core i5
  * 8 GB RAM
* iPhone 8 iOS 14.6
* Node.js v16.8.0
* WebDriverAgent commit 3a4e847
* Xcode 12.5.1
* Xcode 10.1

### 環境２：
* Mac mini (2018)
  * MacOS Big Sur 11.4
  * 3GHz 6-Core Intel Core i5
  * 32 GB RAM
* WebDriverAgent commit 2a21649
* Xcode 12.5.1

### 環境３：
* MacBookPro 15-inch Mid 2015
  * MacOS Monterey 12.0.1
  * 2.2GHz 4-core Intel Core i7
  * 16 GB RAM
* iPhone 13 mini iOS 15.1
* WebDriverAgent commit 2a21649
* Xcode 13.1