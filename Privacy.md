# Privacy

SnapMark works offline. There is no account, no ads and no tracking.

- **Captures stay on your PC.** They are saved to `Pictures\SnapMark` and copied to your clipboard, nothing else.
- **Text recognition** (Grab text, Redact private details) uses the OCR built into Windows, on your PC.
- **Background removal** runs an AI model on your PC.

SnapMark uses the network only for:

1. **The update check**, which reads the latest release from GitHub's public API.
2. **Downloading an update**, when you click Update now.
3. **The background removal model**, downloaded once from a fixed address the first time you use Remove background and agree (about 200 MB, checked against a fixed hash).

None of these send captures or personal data.

**Redaction tip:** use the Redact tool with **Solid** for text you must hide. Pixelate and blur can sometimes be reversed on short text. Always look at the final picture before you share it.
