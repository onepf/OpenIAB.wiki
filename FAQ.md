# Common issues

## 1. SecurityException during a connection attempt
### Explanation
Almost every store requires a certain permission to work with it. If the corresponding permission is not granted, a security exception is thrown by a store. E.g if you don't have a granted pemission for Yandex.Store, the log will show something like
`` java.lang.SecurityException: Not allowed to bind to service Intent { act=org.onepf.oms.openappstore.BIND cmp=com.yandex.store/.service.YandexStoreService }
             at android.app.ContextImpl.bindService(ContextImpl.java:1508)
             at android.app.ContextImpl.bindService(ContextImpl.java:1479)``
Do not worry about crashes, the library handles such cases for you, preventing an application to stop, but the library will not be able to work with the store without the granted permission.
### Fix
1. If the app manifest doesn't use the required permission, just add it.
2. If your app was installed before the target store, and the permission, declared by the store, was not granted, then uninstall your app and install it again. Do not use ``-r`` adb option. 