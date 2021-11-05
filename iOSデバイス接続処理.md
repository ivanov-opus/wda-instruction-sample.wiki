# MonoAITesterのiOSデバイスに接続処理

## 概要

MonoAITesterのiOSデバイスの接続とリモートコントロール機能にWebDriverAgentという[WebDriverサーバー](https://w3c.github.io/webdriver/webdriver-spec.html)のiOS用の実装が使用される。
※　現在、Appiumの実装が使用されている：
> https://github.com/appium/WebDriverAgent

<p align="center"><img src="images/MonoAI_WDA_Connection.png"></p>

MonoAITesterでWebDriverAgentを使用するためにWebDriverAgentをダウンロードしてビルドし、ビルドされたファイルをMonoAITesterの実行ファイルと一緒に配置する必要ある

<a href="images//monoai_wda_use_process.png">[[images/monoai_wda_use_process.png]]</a>

## 要件

iOSデバイスに接続処理の要件と動作環境について
[iOSのWebDriverAgent接続処理の要件](Prerequisites)

## ビルド手順

1. Provisioning Profileを作成する
[Build-preparation](Build-preparation)
2. WebDriverAgentをビルド
[xctestrun-file-preparation](xctestrun-file-preparation)

## MonoAITesterの設定

1. MonoAITesterの設定
[monoAITester's-iOS-settings-set-up](monoAITester's-iOS-settings-set-up)
