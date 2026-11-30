# Build MMS APK using only an Android phone

1. Extract this folder's contents.
2. Create a GitHub repository named `MMS` (a public repository avoids private-repository Actions minute limits; do not upload personal data or secrets).
3. Upload the contents of this `mms_flutter` folder to the repository root, including the hidden `.github/workflows/build-apk.yml` file. If your file picker hides dot-folders, create the workflow file on GitHub using the path `.github/workflows/build-apk.yml` and paste its contents from this folder.
4. Open the repository's **Actions** tab. Select **Build MMS APK** and tap **Run workflow** if it has not started automatically.
5. Wait for the workflow to finish successfully. Open the completed run, scroll to **Artifacts**, and download `MMS-Android-APK`.
6. Extract the downloaded artifact ZIP. Tap `app-release.apk` and follow Android's install prompts. Only install APKs you built from source you trust.

The workflow generates the missing Android platform folder in the cloud, gets Flutter packages, and builds the release APK. GitHub account setup and interface labels may vary on mobile.
