# Video Studio — known limitations & next features

## Known limitations

- **Prototype, not a renderer:** the phone preview uses CSS/SVG placeholders. It does not generate or export MP4/WebM video, real character art, music or SFX audio.
- **No AI/API calls:** the AI prompt is generated and copied for Claude/ChatGPT/Arena. Gemini, ElevenLabs and Cartesia key fields are optional local storage only; generation is not connected. No paid API is called.
- **Browser TTS is preview-only:** voice availability and Bangla/Hindi/Urdu quality depend on installed browser/OS voices. It cannot be downloaded as a voice file from this prototype.
- **Microphone permissions:** MediaRecorder needs browser support and permission. Use HTTPS or localhost for reliable access; file URLs may work on desktop but can be restricted on Android. File upload remains available.
- **Local storage limits:** localStorage is browser/device/origin-specific. Clearing browser data can erase projects. Audio is limited to 1.5 MB per file and 2.5 MB total per project; browser quotas can be lower. Export backups regularly. If storage fails, the app warns rather than claiming it saved.
- **Snapshots:** the last 12 versions are retained. Audio assets referenced by snapshots are retained to preserve restore; they still count toward storage.
- **No cloud sync or login:** projects do not sync between devices automatically. Use project JSON export/import.
- **Manual publishing/analytics:** the schedule tracker does not post videos or fetch analytics. ET uses `America/New_York` and adjusts for DST; Dhaka is UTC+6. Video links and views/subs are manual.
- **QC is manual:** loudness, caption accuracy, cover readability and factual claims are not analyzed automatically. The Target seed is explicitly illustrative, not a verified offer.
- **Timing model:** subtitle start/end values are scene-relative. The preview timeline is sequential from scene durations; changing a duration shifts later global offsets but does not mutate other scenes. Auto-split uses the spoken line, with caption as fallback.
- **Reordering:** up/down buttons are provided; drag-and-drop is not. Undo/redo is not implemented; use snapshots before large edits.
- **Import scope:** header import accepts Video Studio project JSON. AI plan JSON belongs in Step 2’s paste/parse box. The tolerant parser handles fenced/messy text and trailing commas, but cannot repair arbitrary invalid JSON.
- **Language:** UI is a simple Bangla/English mix. Language selection does not translate all UI labels. The embedded Bengali subset covers the app’s text and common Bengali glyphs; system fallback handles other glyphs.
- **Security:** optional API keys are stored in plaintext in localStorage, never exported/transmitted. Do not store sensitive keys on shared devices. Imported audio is restricted to data URLs with audio MIME types.
- **Testing scope:** Chromium desktop and mobile viewport tests were run, including file and local HTTP hosting, fake-microphone recording and mocked TTS invocation. Real Android hardware, microphone capture quality and installed TTS voices were not physically tested.

## Suggested next features (prioritized)

1. **Client-side video export:** WebCodecs or ffmpeg.wasm to render scenes, captions and audio to MP4/WebM without a backend.
2. **Real asset library:** upload/replace per-scene images, SVGs, character sprites and backgrounds; crop/position controls.
3. **SRT/VTT export/import:** subtitle files with global timeline offsets and word-level timing.
4. **Timeline editor:** drag/drop reordering, trim handles, waveform view and snapping; per-scene undo/redo.
5. **Audio tools:** waveform preview, volume normalization/loudness meter, fades, music/SFX upload and mixing.
6. **Offline PWA:** installable Android app, service worker and explicit storage usage/cleanup controls.
7. **Optional AI/TTS connectors:** opt-in free/local models or user-supplied providers; never silently call or charge an API.
8. **Encrypted backups:** password-encrypted project export and optional user-controlled cloud sync.
9. **Publishing helpers:** platform-specific title limits, hashtag presets, calendar export and analytics CSV import.
10. **Accessibility and collaboration:** keyboard shortcuts, improved screen-reader labels, high-contrast mode and shareable read-only project snapshots.
