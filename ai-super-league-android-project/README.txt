AI Super League - Android app project
=====================================
GitHub builds the APK for you in the cloud. You do not need Android Studio.

1. Create a repository on GitHub (it can be PRIVATE; GitHub gives free build minutes).
2. Upload everything in this folder, keeping the folders: package.json, capacitor.config.json, debug.keystore,
   .gitignore, the www folder (with index.html) and the .github/workflows folder (with build-apk.yml).
   If your computer hides the .github folder, use Add file > Create new file on GitHub, type
   .github/workflows/build-apk.yml as the name and paste the contents of build-apk.yml.
3. Open the Actions tab. The "Build APK" run starts by itself (or choose Build APK > Run workflow).
4. When it shows a green tick (about 5 minutes), open the run and download ai-super-league-apk from Artifacts.
   Unzip it to get app-debug.apk, copy it to your phone and install it (allow "install unknown apps").

Updating the app later: replace www/index.html on GitHub. The build runs again and gives a new APK.
The signing key is fixed (debug.keystore), so the new APK installs over the old one and keeps your data.

Backups: inside the app, use Setup > Copy backup text and keep the text in a note. Downloads can be blocked inside an app.
