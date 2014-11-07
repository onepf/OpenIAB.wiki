# In the Code

1. Add the corresponding billing permission

    ```xml
    <uses-permission android:name="com.android.vending.BILLING" />
    ```

2. If you want to delegate purchase verification to the library, set ```VERIFY_EVERYTHING``` and add your public key

    ```java
    OpenIabHelper.Options.Builder builder = new OpenIabHelper.Options.Builder();
    builder.setVerifyMode(OpenIabHelper.Options.VERIFY_EVERYTHING);
    builder.addStoreKey(OpenIabHelper.NAME_GOOGLE, googlePlayPublicKey);
    mHelper = new OpenIabHelper(this, builder.build());
    ```

    Or   
if you don't want to, we strongly recommend you to verify purchases on a server side. 
To do it, create ```OpenIabHelper``` with Skip signature verification" option and no public key. If you specify no public keys and forget VERIFY_SKIP option, an IllegalArgumentException will be thrown

    ```java
    OpenIabHelper.Options.Builder builder = new OpenIabHelper.Options.Builder();
    builder.setVerifyMode(OpenIabHelper.Options.VERIFY_SKIP);
    mHelper = new OpenIabHelper(context, builder.build());
    ```

    Then get receipt data and signature from Purchase object and send it to your server

    ```java
    new IabHelper.OnIabPurchaseFinishedListener() {
        public void onIabPurchaseFinished(IabResult result, Purchase purchase) {
            // … different result checks ...
            String receiptData = purchase.getOriginalJson();
            String receiptSignature = purchase.getSignature();
            String storeName = purchase.getAppstoreName();
            String urlToContent  = yourRequestReceiptVerificationOnServer(receiptData, receiptSignature, storeName);
            // … further code ...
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

# How To test
To test .apk, please ensure

    - your .apk is submitted to Google Play Developer Console
    - your .apk is signed by the production key
    - versionCode in AndroidManifest.xml of your .apk is equal to versionCode of .apk submitted to Developer Console