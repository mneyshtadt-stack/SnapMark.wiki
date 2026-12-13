# Build from source

Requires Windows and Node.js 20 or newer. The hotkey helper is compiled with the C# compiler that ships with Windows, so no Visual Studio is needed.

```powershell
git clone https://github.com/mneyshtadt-stack/SnapMark.git
cd SnapMark
npm install
npm test        # unit tests (vitest)
npm run dev     # run with hot reload
npm run dist    # -> dist\SnapMark-Setup-<version>.exe
```

If `npm install` finishes but Electron won't start, its download may have failed silently. Run `node node_modules\electron\install.js`.

## How it fits together

| Part | Folder | Role |
|---|---|---|
| Main process | `src/main/` | Tray, widget, hotkeys, capture, updates, windows |
| Preload | `src/preload/` | The safe bridge between the main process and the pages |
| Pages | `src/renderer/src/` | React pages: capture overlay, SnapForge editor, settings, thumbnail, pin, tray menu, widget |
| Shared | `src/shared/` | Code used by both sides, such as hotkey names |
| Hotkey helper | `native/hotkey-helper.cs` | Small C# program: keyboard hook, window detection, scrolling and exact screenshots |

Built with Electron, React, TypeScript, Tailwind CSS, electron-vite and electron-builder.

## Releases

Pushing a `v*` tag runs the [release workflow](https://github.com/mneyshtadt-stack/SnapMark/actions/workflows/release.yml), which builds and publishes:

- `SnapMark-Setup-<version>.exe`, the full installer
- `SnapMark-code-<version>.asar` and `.json`, the quick update (about 1 MB) that installed copies download when only the app code changed

## Contributing

Bug reports and ideas are welcome in [Issues](https://github.com/mneyshtadt-stack/SnapMark/issues). For a code change, open a pull request with a short description and make sure `npm test` passes. SnapMark is [MIT licensed](https://github.com/mneyshtadt-stack/SnapMark/blob/main/LICENSE).
