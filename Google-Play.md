## General Info
<table>
<tr>
  <th>Parameter</th>
  <th>Value</th>
</tr>
<tr>
  <td>Registration URL</td>
  <td><a href="https://play.google.com/apps/publish/">https://play.google.com/apps/publish/</a></td>
</tr>
<tr>
  <td>Distribution agreement URL</td>
  <td><a href="http://play.google.com/intl/ALL_en/about/developer-distribution-agreement.html">http://play.google.com/intl/ALL_en/about/developer-distribution-agreement.html</a></td>
</tr>
<tr>
  <td><a href="https://github.com/onepf/AppDF">AppDF</a> ID</td>
  <td>google</td>
</tr>
<tr>
  <td>Registration fee</td>
  <td>$25</td>
</tr>
<tr>
  <td>Content premoderation</td>
  <td>No</td>
</tr>
<tr>
  <td>Client Application</td>
  <td>Yes</td>
</tr>
<tr>
  <td>In-App Purchase Support</td>
  <td>Yes</td>
</tr>
<tr>
  <td>License verification support</td>
  <td>Yes</td>
</tr>
</table>
# Adding In-App Purchases
## In the Code

1. Add the corresponding billing permission

    ```xml
    <uses-permission android:name="com.android.vending.BILLING" />
    ```

2. If you want to delegate purchase verification to the library, set ```verifyMode``` to **VERIFY_EVERYTHING** and add your public key

    ```java
    OpenIabHelper.Options.Builder builder = new OpenIabHelper.Options.Builder();
    builder.setVerifyMode(OpenIabHelper.Options.VERIFY_EVERYTHING);
    builder.addStoreKey(OpenIabHelper.NAME_GOOGLE, googlePlayPublicKey);
    mHelper = new OpenIabHelper(this, builder.build());
    ```

    Or   
if you don't want to keep public keys in the code, we strongly recommend you to verify purchases on a server side using Google Play Developer API.
To do it, create ```OpenIabHelper``` with **VERIFY_SKIP** option and no public key.

    ```java
    OpenIabHelper.Options.Builder builder = new OpenIabHelper.Options.Builder();
    builder.setVerifyMode(OpenIabHelper.Options.VERIFY_SKIP);
    mHelper = new OpenIabHelper(context, builder.build());
    ```

    Then in the callback in case of success, just sent

    ```java
    new IabHelper.OnIabPurchaseFinishedListener() {
        public void onIabPurchaseFinished(IabResult result, Purchase purchase) {
            if(result.isOK)
            if (storeName.equals(OpenIABHelper.NAME_GOOGLE)) {
                youMethodToVerifyPurchaseViaServer(purchase);
            }
        }
    }
    ```

3. Map the SKUs if they are different for the supported stores

    ```java
    OpenIabHelper.mapSku(SKU_PREMIUM, OpenIabHelper.NAME_GOOGLE, "org.onepf.trivialdrive.gp.premium");
    OpenIabHelper.mapSku(SKU_GAS, OpenIabHelper.NAME_GOOGLE, "org.onepf.trivialdrive.gp.gas");
    OpenIabHelper.mapSku(SKU_INFINITE_GAS, OpenIabHelper.NAME_GOOGLE, "org.onepf.trivialdrive.gp.infinite_gas");
    ```

4. In the proguard configuration file add

    ```proguard
     -keep class com.android.vending.billing.**
     ```

## Test

Google instructions https://developer.android.com/google/play/billing/billing_testing.html    

To test .apk, please ensure that 

* for Google Play environment

    - your .apk is submitted to Google Play Developer Console
    - versionCode in AndroidManifest.xml of your .apk is equal to versionCode of .apk submitted to Developer Console

* for OpenIAB 

    ```bash
    # install for Google Play:
    adb install -i com.android.vending /path/to/YourApp.apk
    ```

## Useful Links