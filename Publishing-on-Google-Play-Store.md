In order to publish Ona Collect on Google Play Store, you need to sign the APK using Ona's signing key. You can get the keystore file from Ona's #ona_collect Slack channel.

Here are instructions on building, and signing the release APK:

 - Make sure the `local.properties` file is in the project's root directory on your build machine
 - Add the following lines in the `local.properties` file, if they don't already exist:

```
store_file=[absolute path to Ona's keystore file on your build system]
store_password=[the store password]
key_alias=release
key_password=[release's password]
```

 - Build and sign release APK by running the following commands while in the project's root directory

```
./gradlew clean
./gradlew assembleRelease
```

 - If the project successfully builds, the signed release APK (`collect_app/build/outputs/apk/collect_app-release.apk`) should be created


Signed APKs can be published by any authorised account on Ona Collect's [Google Play Console page](https://play.google.com/apps/publish/?dev_acc=06424110431834240482#ApkPlace:p=io.ona.collect.android)