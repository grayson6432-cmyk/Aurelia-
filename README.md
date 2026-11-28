# Aurelia — Browser-first companion

A mobile-first Progressive Web App foundation for Aurelia. It is designed to be hosted as a static site and opened in Chrome on Android.

## Current features
- Responsive dark companion interface
- Local chat history and user-approved memory phrase (`remember that ...`) using browser localStorage
- Browser speech synthesis and speech recognition where supported
- PWA manifest and service worker for install/offline app shell
- Companion, assistant, and memory navigation

## Important limitations
This is an early prototype, not a finished AI companion. Chat replies are local demo responses. No real AI model, secure backend, cloud memory sync, calendar/device actions, wake word, or full 3D humanoid avatar is connected. Voice recognition depends on browser support and may require an internet connection. Never put API keys in `app.js` or any browser-delivered file.

## Publish with GitHub Pages from an Android phone
1. Create/open your GitHub repository.
2. Extract this ZIP on your phone using Files or another archive app.
3. In GitHub's mobile website, open the repository and choose **Add file → Upload files**. If the option is hidden, use Chrome's **Desktop site**.
4. Upload the *contents* of this folder (index.html, styles.css, app.js, manifest.webmanifest, sw.js, README.md, and assets folder) to the repository root. Do not upload only the ZIP.
5. Commit the files to the `main` branch.
6. In repository **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
7. Wait for the Pages deployment to finish. Open the Pages URL shown there in Chrome on your phone.
8. In Chrome, use **⋮ → Add to Home screen** or **Install app**.

GitHub Pages normally serves a repository site at `https://YOUR-USER.github.io/YOUR-REPOSITORY/`. Use the exact URL shown by GitHub.

## Next engineering steps
1. Add a small authenticated backend for AI inference; keep provider keys server-side.
2. Add explicit consent and controls for any remote memory sync.
3. Integrate a real 3D character asset and renderer (e.g. Three.js + a licensed VRM/GLB model), expressions, animation and lip sync.
4. Add reliable voice input/output controls and permission explanations.
5. Add tests, privacy policy, accessibility checks, and Android Chrome testing.
