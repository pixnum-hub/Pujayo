PUJAYO — WINDOWS + PWA PROJECT

Windows desktop:
- Open this folder in a current Node.js/npm-capable build environment.
- Run npm install, then npm run dist:win.
- The x64 NSIS installer is written to the release folder.
- Installer creates Start Menu and Desktop shortcuts using the supplied app artwork.

PWA:
- Publish this folder to an HTTPS web host (or localhost for testing).
- Open index.html from that hosted origin in a supported browser and choose Install app.
- Service worker enables offline app-shell use after the first successful load.

Notes:
- This project targets 64-bit Windows 10/11. Electron bundles Chromium and Node.js.
- No software can guarantee compatibility with every future Windows release for 50 years.
- The installer is unsigned unless the publisher signs it with a trusted code-signing certificate.
- Keep the Node/Electron dependencies updated and rebuild periodically for security and OS compatibility.
- Existing calculator data remains browser/Electron localStorage data on that device.

ALTERNATIVE CLOUD BUILD (NO LOCAL COMMAND LINE):
1. In a web browser, sign in to GitHub and create a new empty repository named Pujayo.
2. Upload the contents of this project ZIP to the repository. Include the hidden .github folder and its workflows/build-windows.yml file.
3. Commit the files to the main branch.
4. Open the repository's Actions tab, select "Build Pujayo Windows installer", and click "Run workflow".
5. Wait for the Windows runner to finish. Open the completed run and download the artifact named "Pujayo-Windows-x64-Setup".
6. Extract that artifact ZIP; it contains the Pujayo Setup .exe installer.

This workflow runs on GitHub's hosted Windows runner; it does not require a Windows PC for compiling.
