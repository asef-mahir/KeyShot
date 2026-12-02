# KeyShot

**Turn every keystroke into an arcade sound effect.**

KeyShot is a lightweight Windows desktop sound-effects app built with Tauri 2. It plays a selected effect when a key is pressed, including while the app is unfocused or hidden in the system tray. Tauri uses Windows' WebView2 to render the interface instead of bundling a separate browser engine. The project combines a small native Rust layer with a vanilla HTML, CSS, and JavaScript frontend—no React or Electron.

## Features

- Global keyboard triggers on Windows, including while KeyShot is in the background.
- Eleven selectable effects: Machine Gun, Shotgun 1, Shotgun 2, Suppressed Pistol, Sword Slash, Laser Blaster, Coin Pickup, Power-Up, Cartoon Boing, Mechanical Keyboard, and 8-Bit Jump.
- **Arcade Shuffle** selects among Laser Blaster, Coin Pickup, Power-Up, Cartoon Boing, and 8-Bit Jump. It does not repeat the same effect twice in a row.
- Adjustable volume and an enable/pause control for keyboard-triggered playback.
- Overlapping playback for fast or repeated key presses.
- Settings saved locally between launches.
- Local sound and font assets for offline playback and display.
- System-tray controls for showing or quitting the app.

## Technology stack

| Technology | Role in KeyShot |
| --- | --- |
| **Tauri 2** | Packages the desktop app, creates its window and system tray, and connects the frontend with native functionality. |
| **Rust** | Runs the native application and Windows global keyboard listener. |
| **`rdev`** | Receives global key-press events. The current native listener emits a keypress notification without including the key identity in that frontend event. |
| **HTML and CSS** | Define and style the user interface. |
| **Vanilla JavaScript (ES modules)** | Controls sound selection, volume, saved preferences, and local/global keyboard event handling. |
| **WebView2** | Renders the frontend in the Windows desktop window. |
| **Node.js and npm** | Install frontend development tools and run the Tauri CLI. |
| **Python standard library** | Optionally regenerates the original synthesized WAV effects. |

## Download and install

**Download KeyShot from [GitHub Releases](https://github.com/asef-mahir/KeyShot/releases).** Open the latest release and download the Windows **NSIS setup `.exe`** asset (the filename ends in `-setup.exe`).

1. Download the NSIS setup file from the release assets.
2. (Optional) Verify its SHA-256 checksum against the `SHA256SUMS.txt` file attached to releases published after this checksum workflow is enabled. See [Verify a download](#verify-a-download) below.
3. Double-click the installer and follow the setup prompts.
4. Launch KeyShot from the Windows Start menu.

To uninstall KeyShot, open **Settings → Apps → Installed apps**, find **KeyShot**, and select **Uninstall**.

### Verify a download

For releases published after the checksum workflow is enabled, a `SHA256SUMS.txt` file is attached automatically. To check the installer in PowerShell, open PowerShell in the folder containing the downloaded installer and run:

```powershell
Get-FileHash .\KeyShot_*_x64-setup.exe -Algorithm SHA256
```

Compare the displayed hash with the matching filename in `SHA256SUMS.txt`. A matching hash confirms the downloaded file matches the file whose checksum was published with that release.

### Tray behavior

Clicking the window’s **X** hides KeyShot in the system tray; it does not exit the app. Choose **Show KeyShot** to reopen the window or **Quit KeyShot** to exit completely.

## Using KeyShot

1. Choose an individual sound or **Arcade Shuffle** from the sound-effect selector.
2. Adjust the output volume and enable keyboard sounds.
3. Press **TEST SOUND** to check the current selection. This button also works while keyboard sounds are paused.
4. Press any key to play the selected effect. Global keyboard triggers continue while KeyShot is unfocused or hidden in the tray.

### Keyboard-event handling and privacy

Global keyboard monitoring is necessary for the background-trigger feature. In the current implementation, the Rust listener reacts to key-press events and emits a notification to the frontend without including the pressed key's identity in that notification. The frontend uses the notification to play the selected sound. Settings are stored in the local WebView storage.

This describes the code path inspected for this release; it is not a formal security audit or a guarantee about every dependency, build, or future version. If you have privacy or security concerns, review the source before running the app.

## Run from source

### Development requirements

- Windows with the Microsoft WebView2 Runtime.
- Node.js and npm.
- Rust with the Windows MSVC target.
- Visual Studio C++ Build Tools and the Windows SDK.
- Python is optional and only needed to regenerate synthesized sounds.

From the project root, install the npm dependencies and run the development app:

```powershell
npm install
npm run tauri dev
```

Build Windows MSI and NSIS installers with:

```powershell
npm run tauri build
```

Build output is written under `src-tauri/target/release/bundle/`.

## Sound assets and font

Run the sound generator from the project root to regenerate the synthesized game-style WAV files:

```powershell
python scripts/generate_sound_effects.py
```

Generated WAV files are written to `src/assets/sounds/`. Some bundled sound files are downloaded assets rather than outputs of the generator. Retain any attribution or license notices required by their original sources.

KeyShot bundles the Orbitron font for offline use. Its SIL Open Font License is included at `src/assets/fonts/OFL.txt`.

## Contributing

Bug reports, usability feedback, and pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a contribution.

## License

The project source code is offered under the MIT License; see [LICENSE](LICENSE). Third-party assets, including downloaded audio and fonts, may have separate terms and are not relicensed by the project's MIT License. Check each asset's notice before copying or redistributing it.
