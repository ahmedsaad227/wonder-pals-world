# Mosha World audio lines

Every child-facing line has an entry in `manifest.json`:

```json
{ "id": "ar-01-correct", "lang": "ar", "key": "correct", "text": "صح!", "file": "audio/ar-01-correct.mp3", "recorded": false }
```

## How to add a human recording

1. Record the line and save it with the exact `file` name from the manifest (mp3, 44.1 kHz mono is plenty).
2. Put it in this `audio/` folder.
3. Set `"recorded": true` for that line in `manifest.json` (or rebuild: the build flips it automatically when the file exists).

The game tries the recorded file first and only falls back to the device's speech synthesis when no recording is marked available. No fake or cloned voices are shipped.
