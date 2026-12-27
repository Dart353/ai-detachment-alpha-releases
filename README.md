# AI Detachment Alpha releases

Installers and the update feed for **AI Detachment Alpha**, a desktop app for
running Claude Code and Codex agents side by side on Windows, macOS and Linux.
This repository holds no source code. It exists so that the app can update
itself without a GitHub token.

Download the newest version from the
[latest release](https://github.com/Dart353/ai-detachment-alpha-releases/releases/latest):

| Computer | File |
| --- | --- |
| Windows | `ai-detachment-alpha-<version>-x64.exe` |
| Mac with Apple Silicon | `ai-detachment-alpha-<version>-arm64.dmg` |
| Mac with Intel | `ai-detachment-alpha-<version>-x64.dmg` |
| Linux | the `.AppImage` file |

- **Windows**: the installer is not signed, so SmartScreen may stop it once:
  click **More info**, then **Run anyway**.
- **macOS**: the app is signed and notarized by Apple.
- **Linux**: make the AppImage executable (`chmod +x`), then run it.

After that the app finds new versions by itself. The `latest*.yml` files on each
release are the feed it reads.

There is one release per version, tagged `v<version>`, with the changelog as its
notes. Source lives in a separate private repository.
