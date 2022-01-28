
## SDK

```sh
sudo apt install android-sdk android-sdk-ext4-utils -y
```

https://developer.android.com/studio#downloads

```sh
./sdkmanager --sdk_root=~/android/ --list
./sdkmanager --sdk_root=~/android/ --install "build-tools;29.0.0"
```

```sh
/usr/lib/android-sdk/cmdline-tools/bin/avdmanager list device
/usr/lib/android-sdk/cmdline-tools/bin/avdmanager list avd
```

**太麻煩，直接裝 android studio...**

```sh
/usr/lib/android-sdk/emulator/emulator -avd Pixel_4a_API_30
```

## ARM emulator on Linux

* https://github.com/remote-android/redroid-modules (not working on 20.04)


## DEPRECATED

```
~/android/tools/android list sdk -u -a
```

```
~/android/tools/android update sdk -u -a --filter 1
```
