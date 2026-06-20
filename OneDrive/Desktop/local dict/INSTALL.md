# FlowAI — Installation & Distribution Guide

## For Users (Installing FlowAI)

### Download
Download the latest installer from the [Releases page](https://github.com/your-repo/flowai/releases).

### Install
1. Run `FlowAI_x.x.x_x64-setup.exe`
2. Follow the installer wizard
3. FlowAI starts automatically after installation

### First Launch
- FlowAI loads in the background (system tray)
- The voice model loads in ~15-30 seconds
- Once ready, hold **Ctrl+Shift+Space** and speak

### System Requirements
- Windows 10/11 (64-bit)
- 4 GB RAM minimum
- Microphone
- No internet required after installation

---

## For Developers (Building the Installer)

### Prerequisites
- Rust 1.77+
- Node.js 18+
- Python 3.10+ with PyInstaller
- npm

### Quick Build
```batch
scripts\build-installer.bat
```

### Manual Build Steps

#### 1. Build the whisper sidecar
```bash
cd sidecar
pyinstaller --onefile whisper_sidecar.py -n whisper-sidecar --noconfirm --exclude-module torch --exclude-module transformers --exclude-module IndicTransToolkit
copy dist\whisper-sidecar.exe ..\src-tauri\binaries\whisper-sidecar-x86_64-pc-windows-msvc.exe
```

#### 2. Build frontend
```bash
npm run build
```

#### 3. Build Tauri installer
```bash
npx tauri build
```

#### Output
The installer is at:
```
src-tauri/target/release/bundle/nsis/FlowAI_0.1.0_x64-setup.exe
```

### What's included in the installer
- `flowai.exe` — main app
- `whisper-sidecar.exe` — Whisper transcription engine
- `bundled_models/small.en/` — Faster Whisper model (~464 MB)
- WebView2 bootstrapper (auto-installs if needed)

### Editions

#### FlowAI Basic (~500 MB)
- Offline dictation
- Punctuation & formatting
- Voice commands
- TTS (Windows SAPI)

#### FlowAI Translation Edition (~2.5 GB)
- Everything in Basic
- IndicTrans2 translation (9 Indian languages)
- translate-sidecar.exe
- Translation models

### Distribution Channels
- **GitHub Releases** — upload the .exe installer
- **Website** — direct download link
- **Microsoft Store** — MSIX packaging (future)

### Code Signing (recommended for distribution)
Without code signing, Windows SmartScreen will warn users. To sign:
1. Get a code signing certificate (e.g., from Sectigo, DigiCert)
2. Add the certificate thumbprint to `tauri.conf.json` → `bundle.windows.certificateThumbprint`
3. Rebuild — the installer will be signed
