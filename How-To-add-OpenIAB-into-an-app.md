<!---
Download the latest version of OpenIAB.jar from http://www.onepf.org/openiab and attach it to the project.
-->
1. Clone the library `git clone https://github.com/onepf/OpenIAB.git` and add /library as a Library Project.
Or download the latest release JAR. 

<!--- or grab via Gradle:
   ```groovy
   compile 'org.onepf:openiab:0.9.8'
   ```
   or Maven:
   ```xml
   <dependency>
       <groupId>org.onepf</groupId>
       <artifactId>openiab</artifactId>
       <version>0.9.8</version>
   </dependency>
   ```
-->

2. Map Google Play SKUs to Yandex/Amazon/etc SKUs like this:
https://github.com/onepf/OpenIAB/blob/dev/samples/trivialdrive/src/main/java/org/onepf/sample/trivialdrive/InAppConfig.java#L63

3. Instantiate `new OpenIabHelper` and call `helper.startSetup()`.
When setup is done call `helper.queryInventory()`
    ```java
      helper = new OpenIabHelper(this, options);
      helper.startSetup(new IabHelper.OnIabSetupFinishedListener() {
          public void onIabSetupFinished(IabResult result) {
              if (!result.isSuccess()) {
                  complain("Problem setting up in-app billing: " + result);
                  return;
              }
              Log.d(TAG, "Setup successful. Querying inventory.");
                  helper.queryInventoryAsync(mGotInventoryListener);
              }
      });
    ```
https://github.com/onepf/OpenIAB/blob/dev/samples/trivialdrive/src/main/java/org/onepf/sample/trivialdrive/MainActivity.java#L211

4. Handle the results of `helper.queryInventory()` in an inventory listener and update UI to show what was purchased
https://github.com/onepf/OpenIAB/blob/dev/samples/trivialdrive/src/main/java/org/onepf/sample/trivialdrive/MainActivity.java#L124

5. To process purchases you need to override `onActivityResult()` of your Activity
    ```java
       @Override
       protected void onActivityResult(int requestCode, int resultCode, Intent data) {
           // Pass on the activity result to the helper for handling
           mHelper.handleActivityResult(requestCode, resultCode, data));
       }
    ```
When the user requests purchase of an item, call  `helper.launchPurchaseFlow()`
https://github.com/onepf/OpenIAB/blob/dev/samples/trivialdrive/src/main/java/org/onepf/sample/trivialdrive/MainActivity.java#L263
and handle the results with the listener
https://github.com/onepf/OpenIAB/blob/dev/samples/trivialdrive/src/main/java/org/onepf/sample/trivialdrive/MainActivity.java#L375

6. If the user has purchased a consumable item, call  ``` helper.consume() ```
to remove it from the inventory. If it is not removed from the inventory, 
the store assumes it as a non-consumable item and will not allow it to be purchased more than once.
Also it will be returned by ``` helper.queryInventory() ``` next time
https://github.com/onepf/OpenIAB/blob/dev/samples/trivialdrive/src/main/java/org/onepf/sample/trivialdrive/MainActivity.java#L391

7. Specify keys for different stores like this:
https://github.com/onepf/OpenIAB/blob/dev/samples/trivialdrive/src/main/java/org/onepf/sample/trivialdrive/InAppConfig.java#L52

8. Add the required permissions to the AndroidManifest.xml

    ```xml
    <!--all-->
    <uses-permission android:name="android.permission.INTERNET"/>
    <!--Google Play-->
    <uses-permission android:name="com.android.vending.BILLING" />
    <!--Open Store-->
    <uses-permission android:name="org.onepf.openiab.permission.BILLING" />
    <!--Amazon requires no permissions -->
    <!--Samsung Apps-->
    <uses-permission android:name="com.sec.android.iap.permission.BILLING" />
    <!--Nokia-->
    <uses-permission android:name="com.nokia.payment.BILLING"/>
    <!--Fortumo-->
    <uses-permission android:name="android.permission.RECEIVE_SMS"/>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.SEND_SMS" />
    <!--SlideME-->
    <uses-permission android:name="com.slideme.sam.manager.inapp.permission.BILLING" />
    ```

    Be careful using sms permissions. If you want to support devices without sms functionality, don't forget to add

      ```xml
      <uses-feature android:name="android.hardware.telephony" android:required="false"/>
      ```

9. Edit your proguard config file

    ```
    # GOOGLE
    -keep class com.android.vending.billing.**

    # AMAZON
    -dontwarn com.amazon.**
    -keep class com.amazon.** {*;}
    -keepattributes *Annotation*
    -dontoptimize

    # SAMSUNG
    -keep class com.sec.android.iap.**
    
    # NOKIA
    -keep class com.nokia.payment.iap.aidl.**

    #FORTUMO
    -keep class mp.** { *; }
    ```

10. Troubleshooting: additional logging is very helpful if you are trying to understand what's wrong with configuration or raise an issue:
    ```java
    helper.enableDebugLogging(true);
    ```

