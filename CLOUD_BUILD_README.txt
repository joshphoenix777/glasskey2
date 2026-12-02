GLASSKEY - BUILD THE APK ONLINE (NO LOCAL ANDROID SDK OR GRADLE NEEDED)

1. Sign in to GitHub in your browser: https://github.com
2. Create a new repository. Name it glasskey-android. Choose Private.
3. Open the new repository and choose Add file > Upload files.
4. Extract this ZIP. Drag the CONTENTS of the GLASSKEY folder (including the .github folder) into GitHub's upload area.
   Do not upload the ZIP file itself and do not create an extra nested GLASSKEY folder inside the repository.
5. Enter the commit message: Add GLASSKEY project. Click Commit changes.
6. Open the Actions tab in the repository.
7. Select Build GLASSKEY APK in the left sidebar.
8. Click Run workflow, then the green Run workflow button.
9. Wait for the workflow to finish with a green check.
10. Open the completed run. Under Artifacts, download GLASSKEY-debug-apk.
11. Extract the downloaded artifact ZIP. It contains app-debug.apk.
12. Transfer app-debug.apk to your Android phone and install it.

This uses GitHub's online runner. Gradle, Java, and Android SDK are installed on the runner, not on your PC.
Keep the repository Private so the source code is not publicly visible. Do not upload passwords, tokens, or other private information.

If the workflow fails, open the failed run, expand the red step, and share the error text (not any secrets).
