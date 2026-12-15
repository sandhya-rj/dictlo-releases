# Dictlo — Private Beta Releases

Dictlo is a 100% offline desktop voice dictation and bot-free meeting transcription app for macOS (Apple Silicon) and Windows. Speech recognition, context-aware formatting, and speaker diarization run locally on your machine with zero cloud calls and zero telemetry.

> **Testing Build:** This repository hosts early test installers while core workflows are being validated across macOS and Windows.

## Downloads

Download the latest test build for your platform from the **[Releases](https://github.com/sandhya-rj/dictlo-releases/releases)** page:

- **macOS (Apple Silicon, macOS 14+, 8 GB+ RAM):** `Dictlo-0.1.0-arm64.dmg`
- **Windows 10 / 11 (64-bit):** `Dictlo_0.1.0_x64-setup.exe`
- **Checksums:** `SHA256SUMS.txt`

---

## First-Time Install Instructions (Unsigned Beta)

Because these early test builds do not yet use paid Apple Notarization or Windows Authenticode certificates, your OS will show a one-time warning on first launch:

### macOS (Apple Silicon)
1. Open `Dictlo-0.1.0-arm64.dmg` and drag **Dictlo** into **Applications**.
2. Open **Terminal** once and remove the quarantine attribute:

    xattr -cr /Applications/Dictlo.app

3. Launch **Dictlo** from Applications and complete the onboarding steps (Microphone, Accessibility, and shortcut setup).

### Windows 10 / 11 (64-bit)
1. Run `Dictlo_0.1.0_x64-setup.exe`.
2. When Windows Defender SmartScreen appears, click **More info** -> **Run anyway**.
3. Finish the installer and launch **Dictlo**.

---

## Quick Start
1. Open the **Models** tab inside Dictlo and download one Speech model (recommended: **Whisper Small EN**) and one local Language model for AI rewrite modes and meeting summaries.
2. Optionally turn Wi-Fi off to verify 100% offline operation.
3. Hold your dictation hotkey in any app, speak, and release — Dictlo pastes formatted text without overwriting your clipboard.

## Bug Reports & Tester Feedback
Please [open an Issue](https://github.com/sandhya-rj/dictlo-releases/issues/new) with:
- Your OS & hardware (e.g., MacBook Air M3 8 GB, Windows 11 16 GB)
- The Speech / Language model and Mode you used
- What happened vs. what you expected
