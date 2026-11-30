# AI Super Hub PWA

AI Super Hub is an installable Progressive Web App that helps users discover and launch 50 AI services from one responsive dashboard.

## Features
- Installable PWA for supported Android, iOS, desktop and tablet browsers.
- 50 AI services in six categories, including the featured **Buat Prompt** shortcut.
- Search, category filters, favorites and recent history.
- Responsive dark interface.
- Offline app shell and catalog cache.
- No AI API keys, no AI backend, and no embedded provider iframes.

## Run locally
Serve this folder over HTTPS (or localhost for development). Vercel serves the repository root as a static site; no build command is required.

## Important provider limitation
This PWA is a catalog/launcher. Selecting a provider navigates to its official website in the same browsing context (not a new tab). Because provider sites are on different domains, browsers may hand off the navigation to the normal browser instead of keeping it inside the installed PWA. A pure PWA cannot force a third-party site to render inside its own dashboard when that site blocks framing. This behavior is controlled by the browser and provider.

## Install
- Android/desktop Chrome or Edge: open the deployed site and choose **Install app** / **Install AI Super Hub**.
- iPhone/iPad: open in Safari, tap **Share**, then **Add to Home Screen**.
