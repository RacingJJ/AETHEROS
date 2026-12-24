# AetherOS

A polished browser-based desktop environment inspired by the usability of Windows 11 and the visual simplicity of macOS.

## Deploy on GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Choose **Deploy from a branch**.
3. Select **main** and **/(root)**, then save.
4. Wait for the Pages deployment to finish.

No build tools are required. The app is a static HTML web app.

## Included in this first build
- Desktop shell, app launcher, dock, desktop shortcuts and clock
- App windows with minimize, maximize and close
- Browser view with external-open fallback for sites that block embedding
- Local file picker, notes, calculator, calendar and simulated terminal
- Settings, light/dark theme, accent color and wallpaper selection
- App Store for bundled mini-apps
- Local games, focus timer, pixel sketch, music player and memory game
- PWA manifest and service worker

## Honest feature status
The assistant is currently a local UI helper, not a connected generative AI service. Cloud sync and online multiplayer are future features and require a secure backend. Do not place private API keys in frontend code. GitHub Pages is static hosting and cannot run server-side code.

## Roadmap
- v0.2: resizable windows, richer widgets, desktop context menu
- v0.3: secure sign-in and cloud sync
- v0.4: AI assistant through a server-side API proxy
- v0.5: online multiplayer rooms
- v1.0: expanded app marketplace and polished mobile experience
