# Contributing to KeyShot

Thanks for considering a contribution. Bug reports, clear reproduction steps, documentation improvements, accessibility fixes, and focused pull requests are all welcome.

## Before opening an issue

- Search existing issues to avoid duplicates.
- Include your Windows version and the KeyShot version.
- Describe what you expected and what happened.
- For bugs, include reproducible steps and relevant logs or screenshots.
- Do not attach private data, keystroke recordings, or unrelated personal information.

## Development setup

KeyShot is a Windows desktop app built with Tauri 2, Rust, and vanilla JavaScript.

You will need:

- Windows and the Microsoft WebView2 Runtime.
- Node.js and npm.
- Rust with the Windows MSVC target.
- Visual Studio C++ Build Tools and the Windows SDK.
- Python only if you want to regenerate the synthesized WAV effects.

From the repository root:

```powershell
npm install
npm run tauri dev
```

To build the Windows installers:

```powershell
npm run tauri build
```

Build artifacts are written under `src-tauri/target/release/bundle/`.

## Pull request guidelines

1. Open an issue first for substantial changes so the approach can be discussed.
2. Keep pull requests focused and explain the user-visible behavior they change.
3. Update documentation when commands, settings, installation, or behavior changes.
4. Do not add downloaded audio, fonts, icons, or other assets unless their source and redistribution terms are documented.
5. Avoid introducing network access, telemetry, or collection of keyboard data without an explicit design discussion and clear user-facing disclosure.
6. Include manual test steps and the Windows version used. If a change cannot be tested locally, say so.
7. Do not commit build output, `node_modules`, secrets, signing keys, or personal data.

## Testing

There is currently no automated test suite documented in the repository. At minimum, run the app using `npm run tauri dev` and manually test the behavior affected by your change. For keyboard-related changes, verify both focused and background behavior, the enabled/paused toggle, and tray behavior.

## Code style

- Follow the existing Rust and JavaScript conventions in nearby files.
- Prefer small, readable changes over broad refactors.
- Explain non-obvious behavior with concise comments.
- Keep the interface usable with keyboard navigation and assistive technology.

By submitting a contribution, you agree that your contribution may be distributed under the repository's MIT License, subject to any separately licensed third-party materials you include.
