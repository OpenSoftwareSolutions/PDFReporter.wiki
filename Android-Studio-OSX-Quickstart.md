# Run PDFReporter sample app Android on OS X
## Prerequisite
* Java 1.7+
* git 2.9.3+

## Installation
* [Clone PDFReporter from GitHub](https://github.com/OpenSoftwareSolutions/PDFReporter)
* mvn clean install
* [Install Android Studio](https://developer.android.com/studio/install.html)
* select existing project `pdfreporter-android`
* follow the instructions to download all dependencies
* run project pdf reporter-android-sample
* install a virtual device (we use **Nexus_5_API_22** in this sample)
* attach device: `hdiutil attach ~/.android/avd/Nexus_5_API_22.avd/sdcard.img`
* generate report on device and see pdf in `/Volumes/SDCARD/Android/data/org.oss.pdfreporter.android/files/`