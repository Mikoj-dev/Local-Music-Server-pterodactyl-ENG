# Local Music

**English | [Polski](README.pl.md)**

A music player and manager: playlists, search, downloading from YouTube and SoundCloud, lyrics (including AI via Whisper). All logic is written in Rust, the interface in HTML/JS. One codebase, several ways to run it.

| Version | Where | Guide |
|---|---|---|
| **Android** (APK) | `android/`, `vps-rs/` | [ANDROID.md](ANDROID.md) |
| **Linux** (Mint, Ubuntu and derivatives) | `desktop/linux/` | [desktop/linux/README.md](desktop/linux/README.md) |
| **Windows** | `desktop/windows/` | [desktop/windows/README.md](desktop/windows/README.md) |
| **Server / VPS** (Pterodactyl, Linux) | `vps-rs/`, `pterodactyl/` | [pterodactyl/README.md](pterodactyl/README.md), [vps-rs/README.md](vps-rs/README.md) |

## Quick start
- **Linux computer:** `cd desktop/linux && ./install.sh`
- **Windows:** `desktop\windows\install.bat`
- **Phone:** `./build_apk.sh` (Linux) and install `dist/LocalMusic-debug.apk`
- **Server on Pterodactyl:** import an egg from `pterodactyl/`, set the GitHub repository and a password, click Start.

## Repository layout
```
android/                    Java shell for Android
vps-rs/                     server and logic (Rust), also used inside the phone app
desktop/                    Linux and Windows app (Rust) + install scripts
static/, templates/, vps/   interface shared by all versions
pterodactyl/                eggs that download the project from GitHub
build_apk.sh, run.sh        APK build and running the server on Linux
```

## Notes
- Every version has Settings → **Logs** (download diagnostics for failed downloads) and **YouTube cookies** (for when YouTube blocks downloads).
- The Windows version has not been run on Windows yet. Linux, server and Android: the code has been checked by compiling; the APK and Pterodactyl were not run in this environment.
- The app interface and the console messages of the scripts are currently in Polish only. The documentation is available in English and Polish.
- **Never commit** `cookies.txt`, `.lm_token` or signing keys to GitHub (`.gitignore` skips them).
