# Extension — ElderEase Chrome extension (Manifest V3)

The floating microphone that helps fill forms on real websites.

| Path | What it does |
| --- | --- |
| `manifest.json` | MV3 manifest (no host permissions until the user allows a site) |
| `src/background.ts` | Service worker: permissions, content-script registration |
| `src/content/index.ts` | Floating Shadow-DOM assistant: mic, transcript, review list, fill, undo |
| `src/content/inspect.ts` | Reads the form fields on the page |
| `src/content/fill.ts` | Fills only the approved values (never submits) |
| `src/lib/` | API calls, settings, browser speech, TTS |
| `src/popup/`, `src/options/` | Popup and settings page |
| `scripts/build.mjs` | Builds into `Extension/dist` |

Build from the project root: `npm run build:extension`, then in Chrome: `chrome://extensions` →
Developer mode → Load unpacked → `Extension/dist`. More: [EXTENSION.md](EXTENSION.md)
