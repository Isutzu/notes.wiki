## Android certification notes

![](https://github.com/Isutzu/notes/blob/master/images/android-logo.png?raw=true)


**Important points of consideration for making  apps**
- Build apps with multiscreen support.
- Performance (code optimization).
- Security (ex. ProGuard is a tool provided by Android Studio that removed)
unused classes, functions, etc and encrypts your app code and resources
while packaging the app).
- Compatibility with older versions(Use Android support library which allows you to use the features of recent platform API's on older devices).
- Market and user understanding.

**AndroidManifest.xml**
--
Contains the declarations of all your app components(activities, services, content providers, notification). Before the Android system start a component it checks in the manifest file what components you are using. They must be specified in the manifest file so your app can start them.

**default attributes**
1. ``android:allowBackup="true"``

2. ``android:icon="@mipmap/ic_luncher" ``

3. ``android:label="@string/app_name" ``

4. ``android:theme=@style/AppTheme""  ``


1. It makes a backup of the app user settings . For example when the user switch to a new phone it will keep the configuration. By default is set to true on Api level 23 (Android 6.0) and higher.

2. the app icon that shows in the launcher.

3. the app name.

4. the appearance of the user interface. text, etc.

**Declaring Android version**:
This values will be overwritten if they are specified in the gradle file.

``<uses-sdk
    android:minSdkVersion="14"
    android:targetSdkVersion="19"/>``
