# AI Face & Voice Demo — GitHub Pages (₹0 hosting)

This is a static HTML/CSS/JavaScript demo. It does not require Flask, Python hosting, a paid API, a paid domain, or a server.

## Included
- Live face detection using MediaPipe in the browser.
- Speech-to-text language choices: English (India), Kannada, Hindi, Sanskrit (best effort).
- Camera frames are processed in the visitor's browser.
- No backend or database.

## Publish for free
1. Sign in at https://github.com/.
2. Create a **public** repository, for example `ai-face-voice-demo`.
3. Upload `index.html` and the `static` folder (plus this README).
4. Open repository **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then Save.
7. Wait for deployment. GitHub will show a URL like `https://YOUR-USERNAME.github.io/ai-face-voice-demo/`.
8. In Settings → Pages, enable **Enforce HTTPS** if it is not already enabled.

## Costs
GitHub Pages is available with GitHub Free for public repositories. The `github.io` address and HTTPS are included. No card or paid custom domain is needed for this setup. Respect GitHub Pages usage limits and terms.

## Important limitations
- GitHub Pages only serves static files; there is no Python server. The current demo does not need one because camera processing and speech recognition run in the browser.
- Camera access on a public site requires HTTPS and user permission.
- Speech recognition availability depends on browser/provider support. Sanskrit (`sa-IN`) is best effort and may not be available in the speech service. Test each language in Chrome/Edge.
- MediaPipe is loaded from a public CDN, so visitors need internet access.
- Speech providers may process audio externally. Do not use this demo for sensitive conversations without reviewing their privacy terms.
- This detects faces; it does not identify people. Obtain consent before using camera or microphone.
