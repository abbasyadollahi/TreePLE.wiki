The process for building and deploying the Android mobile application is outlined on this page.

### Dependencies
* [Gradle](https://gradle.org/)
* [Android Platform-tools](https://developer.android.com/studio/releases/platform-tools)
* [Android Studio](https://developer.android.com/studio/) (optional)

### Build
Build with gradle. Sign APK for release.

```bash
cd TreePLE-Android/
gradle build
```

### Deploy
Run deployment [script](../blob/master/TreePLE-Android/deployment/deploy.sh).

```bash
cd deployment/
bash deploy.sh
```

#### or

Copy APK from the path `TreePLE-Android/app/build/outputs/release` and install manually on device.

```bash
cd app/build/outputs/release
```
