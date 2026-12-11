# Anishba Irfan Frame Maker

A small phone app that makes the 1920×1080 MathsWithHur lesson frame with a green screen. It's a plain static site: no server, no build step, no database.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app |
| `logo.png`, `teacher.jpg` | Drawn into the frame |
| `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` | Let her add it to her home screen like an app |
| `sw.js` | Keeps it working offline after the first visit |

## Deploy (pick one, about 2 minutes)

**Netlify (easiest)**
1. Go to app.netlify.com/drop.
2. Drag the `frame-maker` folder onto the page.
3. Copy the link it gives you.

**Vercel**
1. `npm i -g vercel`
2. In this folder, run `vercel --prod`.

**GitHub Pages**
1. Push this folder to a repo.
2. Settings › Pages › Deploy from branch › `main`, root.

## Put it on her phone

1. Open the link in Safari (iPhone) or Chrome (Android).
2. iPhone: Share › Add to Home Screen. Android: menu › Add to Home screen.

## Saving a frame

- **Phone:** tap Save frame, and the share sheet opens. Tap Save Image to put it in Photos.
- **Computer:** tap Save frame, and the PNG downloads.

## Changing things

- **Teacher photo or logo:** replace `teacher.jpg` (square) or `logo.png` and redeploy.
- **Quick-pick courses:** edit the `presets` list near the top of the script in `index.html`.
- After an update, bump `CACHE` in `sw.js` (for example `frame-maker-v2`) so phones get the new version.
