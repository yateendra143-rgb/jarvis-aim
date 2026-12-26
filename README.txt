JARVIS Android Tablet PWA

IMPORTANT: A Progressive Web App must be served from HTTPS (or localhost) to be installable/offline capable.
Easiest beginner route:
1. Create a free GitHub account.
2. Create a new PUBLIC repository named jarvis-tablet.
3. Upload all files from this folder to the repository root.
4. In repository Settings > Pages, choose Deploy from a branch, branch main, folder /(root), Save.
5. Wait for GitHub Pages to publish the site. Open the published HTTPS URL in Chrome on your Android tablet.
6. Chrome menu (three dots) > Install app or Add to Home screen.

Alternative: deploy the folder to a static HTTPS host such as Netlify. Do not upload an API key in any source file.

Using JARVIS:
- Text chat and basic commands work without an API key.
- Settings > paste a Gemini API key to enable online AI chat. Key is stored in local browser storage.
- Get a key at https://aistudio.google.com/app/apikey. Free tier, model availability and quotas can change.
- Microphone uses browser Web Speech API; Chrome support and Hindi/English recognition depend on device/browser and may require internet.
- Speech output uses Android/browser speech voices.
- Quick actions: time, date, YouTube, Google, search, help.

Android limitations:
- A website/PWA cannot freely open/close arbitrary Android apps or control system settings. This starter does not do that.
- Do not use a shared/public device with a saved API key. Remove it in Settings when finished.
- The API key is used from the browser directly; for a public production app, use a secure backend proxy instead of exposing a key client-side.
