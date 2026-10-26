# KrishiSense Android app

## Get the APK without installing anything (GitHub does the build)
1. Create a free GitHub account and a new *private* repository (e.g. krishisense-app).
2. Upload everything in this folder (drag and drop in the browser; keep the .github folder).
3. Open the repo's Actions tab > "Build Android APK" > wait ~5 minutes for the green tick.
4. Open that run, download the "KrishiSense-apk" artifact, unzip it to get app-debug.apk.
5. Copy app-debug.apk to your phone, open it, allow "Install unknown apps" when asked.

## Or build it yourself
Needs Node 18+, JDK 17 and Android Studio.
    npm install
    npx cap sync android
    npx cap open android     # Build > Build APK(s)

## Notes
- Your Lambda Function URL must allow CORS from origin https://localhost (allow origin * is simplest), or the app will show "Could not load readings".
- To change the station, API URL etc. edit the settings block at the top of www/technical.html and www/farmer.html, then push again.
- On first launch you pick Farmer or Technical view; tick the box to skip that screen next time. The Home button returns to the choice screen, and the top switch moves between the two views.
- The CSV button (Technical view) opens the Android share sheet (save to Files, Drive, WhatsApp...).
- This is a debug-signed APK, fine for your own phone. Play Store needs a signed release build.
