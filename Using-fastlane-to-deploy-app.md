# Using fastlane to deploy app

**Android**

- Increase version in `android/app/src/build.gradle`
- Build appbundle.

```
$ flutter build appbundle --release
```

File `.aab` will be generated at `build/app/outputs/bundle/release/app.aab`

- Execute fastlane beta to publish .aab file to play store beta channel.

```
$ cd ./android && fastlane beta
```

**ios**

WIP