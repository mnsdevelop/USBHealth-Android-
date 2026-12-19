# USB Health (Stage 1)

Android app (Kotlin, Jetpack Compose) for testing USB drives over OTG, no root needed.

Stage 1 includes: USB mass-storage detection, permission flow, raw SCSI read access (USB Bulk-Only Transport),
drive info (name, capacity, sector size) and a read-only speed test, plus the six-tab shell.

Open the folder in Android Studio (Koala or newer) and let Gradle sync. Run on a phone with USB OTG.

Planned: F3 test, flaky sector scan, FAT32/exFAT/NTFS format, bad sector marking, in-app reports, tools.

License: this project is meant to be GPL v3, because later stages port code from f3, flakyflash and dosfstools (all GPL).
Add a LICENSE file with the GPL v3 text before sharing.

## Getting the APK without Android Studio
1. Create a new GitHub repository and upload the contents of this folder (including the hidden .github folder).
2. Open the Actions tab, run "Build APK" (it also runs on every push).
3. When it finishes, download the USBHealth-debug-apk artifact. Install the .apk on your phone (allow installs from unknown sources).
