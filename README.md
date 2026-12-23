# Video Studio

A free, local-first, single-page workspace for **Mr. Coldcase-style explainer Shorts/Reels** and **Bangla cartoon stories**. No backend, login, paid API calls or build step. The app is fully contained in `index.html` (inline CSS, JavaScript, SVG art and a Bengali font subset).

## Open it

1. Download/open `index.html` in a modern Chrome, Edge, Firefox or Safari browser.
2. On Android, use your file manager’s **Open with → Chrome** if it does not open automatically.
3. Start with either example project in the left sidebar, or choose **New project**.

If a mobile browser restricts local file storage or microphone access, use static hosting instead. No installation is needed.

## Host it (optional; not deployed by us)

- **GitHub Pages:** put `index.html` at the repository root, then choose **Settings → Pages → Deploy from a branch → main / root**. The site URL is provided by GitHub.
- **Any static host:** upload `index.html`; no server code, environment variables or API keys are needed.
- **Local test:** run `python3 -m http.server 8000` in this folder and open `http://localhost:8000`.

## Workflow

1. **Type:** choose a mode, target length, format, language, category, look and platform. Mode changes defaults and prompt rules; switching modes keeps your script.
2. **Hook & script:** edit the idea, copy a complete AI prompt, paste/parse a JSON answer, pick or edit one of five hooks, and edit/reorder/duplicate/delete individual scenes. Snapshots are kept as v1, v2, etc.; restoring saves your current edits first.
3. **Voice:** upload a file per scene or one full track; record with MediaRecorder where supported; preview browser TTS; edit scene-relative subtitle timings and auto-split the spoken line by words. Optional Gemini/ElevenLabs/Cartesia key fields are local-only and do not connect to services.
4. **Preview & edit:** play/pause, seek or tap scenes; toggle subtitles; change caption size/color and music mood; save the QC checklist. The phone frame follows 9:16 or 16:9, remembers your position and shows a final black hold when requested in the last scene action.
5. **Publish:** create a PNG thumbnail (max 3 words), copy title/description/tags, track a schedule in Dhaka and ET, and log views/subs manually.

## Saving and exports

- Changes autosave to `localStorage` on this browser/device/origin. The save indicator warns if storage is unavailable or full.
- **Export project** downloads JSON with edits, scenes, history and audio assets. **Import project** adds a copy; it does not overwrite an existing project.
- **Script TXT** and **Scenes CSV** are in Step 5. CSV includes a UTF-8 BOM for Bangla spreadsheet compatibility.
- Audio is embedded in project JSON. Limit: **1.5 MB per file / 2.5 MB total audio per project**. Keep short clips or export backups regularly.
- Optional API keys are stored as plaintext only in localStorage; they are **never exported or transmitted**. Clear them in Step 3 if you do not want them retained.
- The last **12 snapshots** are kept. Assets referenced by snapshots are retained so restore remains possible.

## Seed projects

- **Target's $80 TV plan:** English explainer, 5 hooks, 6 scenes, 60 seconds actual duration. It is an illustrative example, **not a verified Target offer**; replace claims with sourced facts.
- **গ্রামের গল্প: হারানো বাঁশি:** Bangla village cartoon, 5 hooks, 6 scenes, 120 seconds actual duration.

## What is real vs placeholder

- **Working:** editing, independent scenes, snapshots/restore, tolerant JSON parsing and correction prompts, local autosave, JSON import/export, TXT/CSV downloads, audio upload/playback, recording where supported, browser TTS preview, timed preview, QC, canvas PNG downloads, schedule conversion and manual logs.
- **Placeholder:** SVG/CSS visuals, music/SFX cues, AI generation (copy-paste prompts only), API key integration, automatic publishing, analytics APIs and MP4 rendering. Browser TTS is preview-only, not an exported voice file.
- The UI is a Bangla/English mix; the language setting controls project defaults, the AI prompt and browser TTS, not translation of every UI label.

## Testing

Tested with Chromium 155 in headless mode: **55 automated checks** covering seeds, settings and theme persistence, scene independence, hooks, snapshots/restore, tolerant parsing, audio upload/reload, fake-microphone recording, browser TTS invocation, preview controls, QC, PNG/JSON/TXT/CSV downloads, import, new projects, Dhaka→ET conversion, logs, mobile 360/390px overflow, and file/HTTP loading. No JavaScript runtime errors were observed. Real microphone hardware, physical Android devices and installed TTS voices were not physically tested.

## Files / license

- `index.html` — the complete app; open this file directly.
- `README.md` — this guide.
- `LIMITATIONS.md` — known limitations and suggested next features.
- `FONT-LICENSE.txt` — SIL OFL 1.1 license for the embedded Noto Sans Bengali subset. The license is also included in the HTML source.
- `video-studio.zip` — the same files packaged for download.

## Kai merge (24 Dec 2026, overnight)
This final folder = Arena Agent build (multi-project, audio in project
JSON, browser TTS preview, Bangla font) + Kai additions from the
exclusive-model discussion: in-browser MP4/WebM render with scene voice
mixed in (Step 5, keep tab open while rendering) and SRT subtitle export.
Kai's own separate version stays at ../kai-version/. Next from discussion:
IndexedDB media vault, WebCodecs export, character/asset library.
