# MonoAITesterのiOSデバイスに接続処理

## 概要

MonoAITesterのiOSデバイスの接続とリモートコントロール機能にWebDriverAgentという[WebDriverサーバー](https://w3c.github.io/webdriver/webdriver-spec.html)のiOS用の実装が使用される。<br>
※　現在、Appiumの実装が使用されている：
> https://github.com/appium/WebDriverAgent

<p align="center"><img src="images/MonoAI_WDA_Connection.png"></p>

MonoAITesterでWebDriverAgentを使用するためにWebDriverAgentをダウンロードしてビルドし、ビルドされたファイルをMonoAITesterの実行ファイルと一緒に配置する必要ある

<a href="images//monoai_wda_use_process.png">[[images/monoai_wda_use_process.png]]</a>

## 要件

iOSデバイスに接続処理の要件と動作環境について<br>
[iOSのWebDriverAgent接続処理の要件](iOSのWebDriverAgent接続処理の要件)

## ビルド手順

1. Provisioning Profileを作成する<br>
[Provisioning-Profileを作成する](Provisioning-Profileを作成する)
2. WebDriverAgentをビルド<br>
[WebDriverAgentをビルドする](WebDriverAgentをビルドする)

## MonoAITesterの設定

1. MonoAITesterの設定<br>
[MonoAITesterのiOSを設定する](MonoAITesterのiOSを設定する)

## その他
[その他](その他)