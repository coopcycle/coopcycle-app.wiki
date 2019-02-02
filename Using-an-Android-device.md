### Filtering log output

You can use [Logcat](https://developer.android.com/studio/command-line/logcat) to view the device logs.

To filter log output, use the following command: 
```
adb logcat ReactNativeJS:D *:S
```

### Testing deep linking

The app is configured to handle [deep links](https://facebook.github.io/react-native/docs/linking), i.e it is able to open some links directly. At the moment, it is configured to open registration confirmation links, but more links may be added in the future. 

```
adb shell am start -W -a android.intent.action.VIEW -d "https://demo.coopcycle.org/register/confirm/abcdef123456" fr.coopcycle
```

[Learn more](https://developer.android.com/training/app-links/deep-linking)