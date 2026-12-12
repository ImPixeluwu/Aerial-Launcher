# Aerial Launcher — Community Fork

A Windows launcher for managing Fortnite Save the World accounts, alerts, and rewards.
This fork is maintained by [Pixel](https://github.com/ImPixeluwu), continuing the
community release by [Xpert420](https://github.com/FIZZCD). It is based on
[Ciensprog/Aerial-Launcher](https://github.com/Ciensprog/Aerial-Launcher), originally
based on Potato Launcher, and is kept in sync with its releases (currently 1.14.3).
It is maintained independently of the original developer and is not affiliated with
Epic Games.

**[Download the latest community release](https://github.com/ImPixeluwu/Aerial-Launcher/releases/latest)**
· **[Report an issue](https://github.com/ImPixeluwu/Aerial-Launcher/issues)**
· **[Changelog](CHANGELOG.md)**

## Version 1.14.3

- **In sync with Ciensprog 1.14.3:**
  - V-Bucks Grind, which replaces the Daily Quests page.
  - The 1.13 Party layout, with the Claim Rewards card.
  - Keyboard Binding and Explorer Profiles.
  - Friends Management actions and a Find player card.
  - Automation, a reworked Auto-Kick with a Helper account, and Taxi Service on
    Epic's current party system.
  - STW Shop, Custom Status, and Account Inspector.
- **Kick, Taxi Service, Kick All Party, and Leave Party** are available.
- **Inventory:** browse the campaign backpack, the Ventures backpack, and storage,
  with item details, stats, perks, filters, and sorting.
- **Schematics:** browse weapon and trap schematics from the campaign profile and
  the collection book, with filters and sorting.

If you are updating from 1.13.2002 or earlier and used Auto Daily Quests, it is now
Auto-Daily on the V-Bucks Grind page (formerly Daily Quests), and it starts turned
off. Turn it on there after updating.

Fork releases use the same version numbers as the original project. Item data comes
from public game data projects credited on the Credits page. See the
[changelog](CHANGELOG.md) for details.

## Install or update

1. Download `Aerial.Launcher-1.14.3.Setup.exe` from this fork's
   [Releases page](https://github.com/ImPixeluwu/Aerial-Launcher/releases).
2. Close the launcher, then run the installer. The installer is unsigned, so
   Windows may display a publisher or SmartScreen warning.
3. Open the launcher and check your accounts and settings.

Existing settings are stored in `%APPDATA%\aerial-launcher-data`. The community
fork retains this path and application identity for compatibility. Back up that
folder before replacing an existing installation. It includes account credentials;
keep the backup private and never attach it to an issue.

Release assets include SHA-256 checksums. To calculate an installer's checksum in
PowerShell, run `Get-FileHash -Algorithm SHA256 -LiteralPath 'path-to-installer.exe'`.

## Build from source

Use Windows, Git, and Node.js 22.22.0:

```powershell
git clone https://github.com/ImPixeluwu/Aerial-Launcher.git
cd Aerial-Launcher
npm ci
npm run lint
npm run typecheck
npm test
npm start
```

Run `npm run make` to build the Windows installer. Output is written to
`out/make/squirrel.windows/x64`. Release maintainers can follow
[the release guide](docs/RELEASING.md).

Lint and the type check run on every pull request. Unit tests, production builds,
and targeted runtime checks are also used for releases.

## Credits and license

Original development, design credits, and history belong to Ciensprog and the
original contributors. The 1.12.4 community release was made by Xpert420. The
[original README](docs/UPSTREAM-README.md) is preserved for attribution and
historical documentation. Its release and support links refer to the upstream
project. Existing sponsor links support the original author.

This modified version remains under [GPL-3.0](LICENSE). Modification dates and
release changes are documented in [CHANGELOG.md](CHANGELOG.md). The source matching
each installer is available from its release tag and GitHub source archives.

Contributions and bug reports for this fork are welcome in
[ImPixeluwu/Aerial-Launcher](https://github.com/ImPixeluwu/Aerial-Launcher).