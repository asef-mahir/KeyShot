# Microsoft Store distribution (MSIX)

This guide is the planned free Store distribution path for KeyShot. The existing GitHub NSIS installer remains available as a direct-download option.

## Why MSIX

KeyShot currently builds a Tauri 2 NSIS setup executable. Unsigned direct-download EXE installers can trigger Microsoft Defender SmartScreen because new files have no established publisher/file reputation.

For an MSIX submitted to the Microsoft Store, Microsoft signs the package after certification and hosts it. This avoids asking users to install a self-signed certificate and is the zero-certificate-cost route. Individual Microsoft Store developer registration is currently free, subject to identity verification and market eligibility.

Official references:
- [Microsoft: Tauri + winapp CLI MSIX guide](https://learn.microsoft.com/en-us/windows/apps/dev-tools/winapp-cli/guides/tauri)
- [Microsoft: code-signing options](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options)
- [Microsoft: free individual developer registration](https://learn.microsoft.com/en-us/windows/apps/publish/whats-new-individual-developer)

## Important distinction

Do not submit the existing unsigned NSIS EXE through the Store's EXE/MSI listing route expecting Microsoft to sign it. For that route, the publisher must sign the installer and its PE files with a certificate chaining to the Microsoft Trusted Root Program.

The intended route is **MSIX package submission**, not the Store's external EXE installer listing. Tauri's own Store page also documents the alternative EXE/MSI listing route; that route requires a CA-trusted signature on the installer and its PE files, so it does not meet the no-certificate-cost goal. Microsoft now documents packaging Tauri apps as MSIX with its WinApp CLI.

## 1. Create the free Store developer account

1. Open [Microsoft Store developer onboarding](https://storedeveloper.microsoft.com/).
2. Register as an **Individual** developer.
3. Complete Microsoft's identity verification.
4. Open Partner Center and create a new app reservation for KeyShot.
5. Record the exact publisher identity/name and package identity values shown by Partner Center. Do not guess or substitute these values; the MSIX manifest must match the Store reservation.

Microsoft's current onboarding page states that individual registration has no fee. Availability is subject to the onboarding markets and identity checks.

## 2. Prepare a Windows 11 packaging machine

Install/update:
- Node.js and npm
- Rust toolchain
- Microsoft WinApp CLI: `winget install microsoft.winappcli --source winget`

Run these from the repository root:

```powershell
npm install
npm run tauri build
```

The Rust package is named `keyshot-desktop`; confirm the exact release executable name under `src-tauri/target/release/` before using it in the package manifest.

## 3. Create the MSIX manifest and assets

Follow Microsoft's [Tauri + winapp CLI guide](https://learn.microsoft.com/en-us/windows/apps/dev-tools/winapp-cli/guides/tauri):

```powershell
winapp init
```

Use the exact package identity and publisher value from Partner Center. Set the entry point to the actual release executable produced by this repository (expected to be `keyshot-desktop.exe`, but verify the output). Keep the generated `Package.appxmanifest` and `Assets` in the repository after checking the values. Tauri also requires its configured bundle publisher to be set to the Store publisher identity; the publisher display name must not be identical to the product name `KeyShot`. Do not guess either value.

The manifest and visual assets are Store-specific. Do not copy placeholder publisher values into a production package.

## 4. Build and test a local MSIX

For local testing only, generate and trust a development certificate as described in Microsoft's guide:

```powershell
winapp cert generate --if-exists skip
```

Build the Tauri app and stage the release executable in a clean `dist` folder, then package it:

```powershell
npm run tauri build
New-Item -ItemType Directory -Force dist | Out-Null
Copy-Item .\src-tauri\target\release\keyshot-desktop.exe .\dist\
winapp pack .\\dist --cert .\\devcert.pfx
```

The exact output executable path/name must be confirmed on the build machine. Install the development certificate only on your own test machine, then install the generated MSIX and test:
- first launch and clean uninstall/reinstall
- global keyboard-triggered sounds while the window is unfocused and hidden
- system-tray show/quit behavior
- settings persistence and sound playback
- operation on a clean Windows 11 machine

**Do not distribute a development-signed MSIX to the public.** The self-signed certificate is only for local testing.

## 5. Submit the Store package

Once the MSIX works correctly and its manifest matches the reserved Store identity:
1. Build the production MSIX using Microsoft's documented `winapp pack` workflow.
2. Upload the MSIX in Partner Center and complete the Store listing, age rating, privacy declarations, screenshots, and certification questionnaire.
3. Explain accurately that KeyShot listens for global key-press events to trigger sounds; the current native event forwarded to the frontend does not include the key identity. Do not describe it as a keylogger or claim a formal security audit.
4. Submit for certification. Microsoft signs the accepted Store package. Bangladesh is listed among Microsoft Store consumer markets, but account onboarding and app certification still need to be completed.

## Distribution plan

- **Primary for ordinary users:** Microsoft Store MSIX, once certified.
- **Secondary for developers/testers:** GitHub Releases NSIS installer.
- Keep the GitHub NSIS build working; the Store packaging is an additional distribution target, not a replacement until the MSIX has passed real-device testing and Store certification.

## Current status

This repository has not yet been configured with a production Store publisher identity or validated MSIX. Those values must come from the owner's Partner Center account. The free individual developer onboarding is intended for non-commercial hobby projects and requires government-ID/selfie verification. The first implementation milestone is account registration, app reservation, and local MSIX packaging/testing; only then should we automate Store packaging in GitHub Actions. Store certification is not guaranteed, and the app's global keyboard listener and tray behavior must be tested in the packaged build.
