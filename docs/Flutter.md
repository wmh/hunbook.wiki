
## Flutter

https://docs.flutter.dev/get-started/install/linux

```
flutter upgrade
flutter pub upgrade
```

## Android Emulator

```
~/Android/Sdk/emulator/emulator -list-avds
```

```
~/Android/Sdk/emulator/emulator -avd Pixel_2_API_29
~/Android/Sdk/emulator/emulator -avd Pixel_4a_API_30
```

## debug.keystore

```sh
cd android
./gradlew signingReport
```

* 加到 firebase 專案
* 下載 google-service.json

