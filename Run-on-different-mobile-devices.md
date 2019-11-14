![](images/browsers/Overview.png)

To execute each test with choosen connected mobile devices, it is required to use specific arguments in Run configuration. 

Default supported arguments in MrChecker: 
* _deviceUrl_ - http url to Appium Server, default value "http://127.0.0.1:4723"
* _automationName_ - which automation engine to use , default value "Appium"
* _platformName_ - which mobile OS platform to use , default value "Appium"
* _platformVersion_ - mobile OS version , default value ""
* _deviceName_ - the kind of mobile device or emulator to use  , default value "Android Emulator"
* _app_ - the absolute local path or remote http URL to a .ipa file (IOS), .app folder (IOS Simulator), .apk file (Android) or .apks file (Android App Bundle), or a .zip file, default value "."
* _browserName_ - name of mobile web browser to automate. Should be an empty string if automating an app instead, default value ""
* _newCommandTimeout_ - how long (in seconds) Appium will wait for a new command from the client before assuming the client quit and ending the session, default value "4000"
* _deviceOptions_ - any other capabilites not covered in essential ones, default value _none_

Example usage: 

`mvn clean test -Dtest=MyTest -DdeviceUrl="http://192.168.0.1:1234" -DplatformName="iOS" -DdeviceName="iPhone Simulator" -Dapp=".\\Simple_App.ipa"`

`mvn clean test -Dtest=MyTest  -Dapp=".\\Simple_App.apk -DdeviceOptions="orientation=LANDSCAPE;appActivity=MainActivity;chromeOptions=['--disable-popup-blocking']"`



Full list of generic capabilities: [General settings](https://github.com/appium/appium/blob/master/docs/en/writing-running-appium/caps.md#general-capabilities)

List of additionality capabilities for _Android_: [Android settings](https://github.com/appium/appium/blob/master/docs/en/writing-running-appium/caps.md#android-only)

List of additionality capabilities for _iOS_: [iOS settings](https://github.com/appium/appium/blob/master/docs/en/writing-running-appium/caps.md#ios-only)

*-Dbrowser=* with browser parameter name:
* firefox
* ie
* phantomjs
* chrome
* chromeheadless

For example:
*-Dbrowser=ie*