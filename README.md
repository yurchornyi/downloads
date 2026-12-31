# downloads

Ready files only, no source code. The apps' source lives in private repositories.

| App | Folder | Files |
|---|---|---|
| **KIK** for Android TV | `kik/` | [KIK.apk](https://raw.githubusercontent.com/yurchornyi/downloads/main/kik/KIK.apk) |
| **HataTV**, a home screen for Google TV | `tv-launcher/` | [tv-launcher.apk](https://raw.githubusercontent.com/yurchornyi/downloads/main/tv-launcher/tv-launcher.apk) |
| **Lobby** for the ROG Xbox Ally X on Windows | `lobby/` | [Lobby-Setup.exe](https://raw.githubusercontent.com/yurchornyi/downloads/main/lobby/Lobby-Setup.exe) (installer), `Lobby.zip` (updates) |

Each app checks the `update.json` in its folder and updates itself. Its CI replaces only that folder; only the latest version is kept.

Release [`pulseos-models`](https://github.com/yurchornyi/downloads/releases/tag/pulseos-models): sound models Lobby downloads. PulseOS is Lobby's old name; the tag and the folder names stay, because installed apps look for them.
