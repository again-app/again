# AGAIN - release files

Update files for the AGAIN Android app.

- `version.json` is the version file the app fetches on launch:
  - `versionCode` (number) - the build number the app compares with the installed one. The app updates only when this is greater.
  - `versionName` (text) - the version name shown to the user.
  - `apk` (text) - absolute https URL of the APK.
  - `notes` (text, optional) - shown in the update prompt.
- The APK is a GitHub release asset named exactly `AGAIN.apk`.

Fixed URLs. They never change between releases:

- version file: https://raw.githubusercontent.com/again-app/again/main/version.json
- APK: https://github.com/again-app/again/releases/latest/download/AGAIN.apk

## Publishing a new version

1. Releases -> "Draft a new release". Tag `v<versionName>` (for example `v1.132`), title `AGAIN <versionName>`.
2. Attach the new APK under the exact file name `AGAIN.apk`. Rename the file before uploading; any other name breaks the APK URL.
3. Publish the release. "Latest" moves to it automatically, so the APK URL serves the new build.
4. Edit `version.json` on `main`: raise `versionCode` and `versionName`, keep the `apk` URL as it is, update `notes`.
5. Allow about 5 minutes for the raw file cache before the app sees the new version.
