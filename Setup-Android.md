The process for building and deploying the Android mobile application is outlined on this page.

### Dependencies
* Gradle
* Android platform-tools
* Optional but recommended: Android Studio

### Build
Build with gradle. Sign APK for release.

```bash
cd TreePLE-Android/
gradle build
```

### Deploy
Run deployment script.

```bash
cd deployment/
bash deploy.sh
```

#### or

```bash
cd app/build/outputs/release
```

Copy APK from here and install manually on device.