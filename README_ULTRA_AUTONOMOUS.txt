ULTRA AI OS — LOCAL-AI DEVELOPER + OFFLINE PACKAGE

Files:
- ULTRA_AI_OS_GAMES.html : main OS
- games.html : Games app (Pixel Beasts + RoyalRacer)
- sw.js : service worker; install at same root as the site page
- manifest.json : optional PWA manifest

GitHub Pages setup:
1. Upload all files to the SAME published folder/root.
2. Rename ULTRA_AI_OS_GAMES.html to index.html (or replace your current index.html contents).
3. Confirm games.html, sw.js and manifest.json are beside index.html.
4. Open the site over HTTPS, connect online, load ULTRA, and wait for it to finish. Reload once so the service worker can install and cache same-origin pages plus best-effort CDN libraries.
5. Test offline after the first online visit. Offline support is best-effort; some opaque CDN responses or browser features may not work offline. Local AI models are managed separately and are not cached by sw.js.

LOCAL AI ONLY FOR SELF-MODIFICATION:
- Developer Agent task execution and code review require the built-in local model loaded and ready.
- App Factory create/refine operations require the built-in local model.
- No cloud fallback is allowed for these code-editing operations. If local AI isn't loaded, tasks stop and ask you to load it.
- Ordinary chat and other assistant functions may still use your chosen provider/mode.

How to use:
1. Open ULTRA Local AI and load a model. Enable the local model.
2. Open App Factory / Developer Agent.
3. Load/create a project in the editor, enter a task, and Execute.
4. Review the preview and static check report. It does not claim runtime tests it hasn't run.
5. Save and Deploy manually after approval.

Limitations:
- This is not fully autonomous at OS level. Browser sandbox restrictions prevent unrestricted access to local files, other apps, and background services.
- It edits the project loaded in its editor and returns whole-file replacements. Large projects may exceed model context/output limits; use focused tasks.
- Snapshots use browser localStorage and can hit quota; export backups regularly.
- Offline support depends on HTTPS, initial online caching, cache quota and browser support; service-worker caching is not a guarantee of complete offline use.
