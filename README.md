# TJCountAI Android
A WebView Android wrapper for the hosted TJCountAI Shiny application.

## Build with GitHub Actions
1. Upload the contents of this folder to the root of the `TJCountAI` repository, including the hidden `.github` folder.
2. Commit the files to `main`.
3. Open the repository's **Actions** tab.
4. Select **Build TJCountAI APK**. It also runs automatically after a push to `main`.
5. Open the completed workflow run and download the `TJCountAI-APK` artifact.
6. Extract the ZIP to get `app-debug.apk`.

The app loads the hosted app; AI inference runs online on Posit Connect Cloud. Internet access is required.
