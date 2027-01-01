# Yeet

[Download the latest release](https://github.com/jmaaarcus/yeet-releases/releases/latest)

Yeet is a free LaTeX editor for Mac and Windows. You can write, save and browse a project before installing TeX.

| Platform | Install | Compile |
| --- | --- | --- |
| macOS 13 or later on Apple silicon or Intel | Open the DMG and drag Yeet to Applications. | Install MacTeX and press ⌘ Return. |
| Windows 10 or 11 x64 | Run the per-user setup EXE. | Install TeX Live with latexmk on PATH, restart Yeet and press Ctrl Enter. |

Open **Settings → LaTeX distribution** to choose an installation and check which tools are available. If Yeet cannot find one, select **Unavailable** for installation instructions.

## Updates

Yeet checks for updates daily. Open Settings to check manually. Downloads are verified against the updater key built into the app.

Each release includes the Mac disk image, the Mac updater archive, the Windows installer, detached updater signatures and SHA-256 checksums. [latest.json](./latest.json) tells Yeet which update to download for each platform. The Windows updater signature is separate from Authenticode. Windows may warn about an unknown publisher.
