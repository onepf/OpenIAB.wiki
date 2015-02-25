##Known issues
**Amazon IAP SDK doesn't work on Android 5.0+ due to technical issues of Amazon IAP SDK**

## In the Code

1. In the AndroidManifest.xml declare the receiver

    ```xml
    <receiver android:name="com.amazon.device.iap.ResponseReceiver">
        <intent-filter>
            <action
                android:name="com.amazon.inapp.purchasing.NOTIFY"
                android:permission="com.amazon.inapp.purchasing.Permission.NOTIFY"
            />
        </intent-filter>
    </receiver>
    ```

2. Map the SKUs if required.
Remember, the SKUs must be unique across your Amazon developer account.

    ```java
    OpenIabHelper.mapSku(SKU_PREMIUM, OpenIabHelper.NAME_AMAZON, "org.onepf.trivialdrive.amazon.premium");
    OpenIabHelper.mapSku(SKU_GAS, OpenIabHelper.NAME_AMAZON, "org.onepf.trivialdrive.amazon.gas");
    OpenIabHelper.mapSku(SKU_INFINITE_GAS, OpenIabHelper.NAME_AMAZON, "org.onepf.trivialdrive.amazon.infinite_gas");
    ```

3. In the proguard config file add

    ```proguard
     # AMAZON
    -dontwarn com.amazon.**
    -keep class com.amazon.** {*;}
    -keepattributes *Annotation*
    -dontoptimize
    ```

4. If OpenIAB is added as library project, the build path should contain Amazon SDK in-app-purchasing-2.0.0.jar.

## Test

To test .apk with Amazon App Tester

* for Amazond Tester environment

    - Download and install Amazon App Tester from Amazon website
    - Download JSON with in-app products from Amazon Developer Console and put JSON with in-app products to /mnt/sdcard

* for OpenIAB

    ```bash
    # install for Amazon
    adb install -i com.amazon.venezia /path/to/YourApp.apk
    ```

We also recommend you to read [Amazon instructions](https://developer.amazon.com/public/apis/earn/in-app-purchasing/docs-v2/testing-iap-2.0).

## Issues related to Amazon Appstore
* [OpenIAB open issues](https://github.com/onepf/OpenIAB/issues?q=is%3Aissue+is%3Aopen+amazon)
* [OpenIAB closed issues](https://github.com/onepf/OpenIAB/issues?q=is%3Aissue+amazon+is%3Aclosed)
* [OpenIAB Unity open issues](https://github.com/onepf/OpenIAB-Unity-Plugin/issues?q=is%3Aissue+is%3Aopen+amazon)
* [OpenIAB Unity closed issues](https://github.com/onepf/OpenIAB-Unity-Plugin/issues?q=is%3Aissue+amazon+is%3Aclosed)

## Useful Links
* https://developer.amazon.com/public/apis/earn/in-app-purchasing/docs-v2/understanding-in-app-purchasing
* https://developer.amazon.com/public/apis/earn/in-app-purchasing/docs-v2/verifying-receipts-in-iap-2.0
* https://developer.amazon.com/public/resources/development-tools/live-app-testing