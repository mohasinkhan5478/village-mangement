# Village Management

## GitHub upload structure

Upload the files and folders while keeping these paths:

- `package.json`
- `capacitor.config.json`
- `README.md`
- `www/index.html`
- `www/style.css`
- `www/app.js`
- `www/manifest.json`
- `www/sw.js`
- `.github/workflows/build-apk.yml`

## Build the APK

1. Upload/commit all files to the repository's `main` branch.
2. Open the repository's **Actions** tab.
3. Open **Build Village Management APK** and wait for the workflow to finish.
4. Open the successful workflow run and download the **Village-Management-APK** artifact.
5. Extract the downloaded artifact ZIP on your phone; install `app-debug.apk`.

The app currently stores records locally on the device. Export a backup regularly. It does not yet sync data between multiple users or phones.
