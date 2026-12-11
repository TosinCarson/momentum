# Momentum — Personal Growth OS

A mobile-first personal dashboard for daily check-ins, goals, income tracking, habits and weekly reviews.

## Run locally

This is a static app with no build step. Open `index.html` in a browser. For PWA/offline support, serve it over localhost or HTTPS.

## Publish with GitHub Pages

1. Create a new GitHub repository, e.g. `momentum`.
2. Upload the contents of this folder to the repository root (make sure `index.html` is at the root).
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Open the provided HTTPS URL on your phone.
7. Use your browser's **Add to Home Screen** / **Install app** option.

## Data and privacy

- Data is stored locally in the browser using `localStorage`.
- There is no account, server, analytics or cloud sync in this version.
- Data does not automatically move between your phone and computer.
- Use **Settings → Export backup** regularly. Keep the JSON backup somewhere safe.
- Use **Settings → Import backup** to restore it in another browser/device.

## Notes

- The initial monthly income goal is a placeholder of $2,500. Change it in Goals.
- Log income only after payment has actually been received.
- The app starts with four suggested habits and a 90-day roadmap; both can be adjusted as you use it.
- For a future cloud-sync version, add authentication and a database such as Supabase.
