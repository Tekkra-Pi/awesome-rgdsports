# awesome-rgdsports 🍌

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of games, ports, and specialised emulators for the **Anbernic RG DS Plus**, with a focus on **BananaOS**.

The goal is to collect projects that are made for the RG DS Plus, adapted to it, or useful on BananaOS. Projects originally built for other handhelds are welcome when there is a credible route to running them on this device.

> [!NOTE]
> This list is community-maintained. Compatibility can vary by device, OS version, app version, game, settings, and required files. A Reddit report is useful evidence, but it is not the same as repeatable testing.

## Contents

- [Specialised emulators](#specialised-emulators)
- [Ports and games](#ports-and-games)
- [Gaming tools and companion apps](#gaming-tools-and-companion-apps)
- [Experimental and community projects](#experimental-and-community-projects)
- [Compatibility labels](#compatibility-labels)
- [Contributing](#contributing)

## Specialised emulators

Emulators with a particular RG DS / dual-screen focus, or standalone builds specifically adapted for the device.

| Project | System | Compatibility / notes |
|---|---|---|
| [Peel 3DS](https://github.com/ievy3/Peel-3DS) | Nintendo 3DS | **BananaOS / RG DS Plus.** Standalone dual-screen emulator with a custom core and graphics driver tuned for the RG DS series. Community reports confirm installation through the BananaOS Store. See the [r/rgds discussion](https://www.reddit.com/r/rgds/comments/1ym1ml8/peel_keeps_getting_better/). |
| [EasyPSP](https://github.com/artmanul7/EasyPSP) | PlayStation Portable | **BananaOS / RG DS Plus.** PPSSPP-based standalone app by artmanul7; listed in BananaOS documentation and Store release notes. |
| [EasyCast](https://github.com/artmanul7/EasyCast) | Dreamcast | **BananaOS / RG DS Plus.** Flycast-based standalone app by artmanul7; listed in BananaOS documentation and Store release notes. |
| [Pocket Native](https://github.com/whovian64/pocket-native) | Nintendo 3DS | **BananaOS / RG DS Plus.** 3DS games are recompiled for the handheld rather than emulated conventionally. Its project documentation lists the RG DS Plus and BananaOS as supported; community testing is still useful for individual games. |
| [GBA DS](https://github.com/kyannon/gba-ds) | Game Boy Advance | **BananaOS / RG DS Plus tested.** Dual-screen GBA emulator that can show game-specific maps or other information on the second display. The project has a [BananaOS installation guide](https://github.com/kyannon/gba-ds/blob/main/wiki/Install-on-BananaOS.md). |

## Ports and games

| Project | Type | Compatibility / notes |
|---|---|---|
| [Minecraft RG DS Plus Edition](https://github.com/nettoiwa/minecraft-rg-ds-plus) | Game port / adaptation | **Experimental on BananaOS.** Community reports describe a display issue that was worked around by adding `rgds-touch.conf` with `panel=on` in the port's configuration directory. Treat this as a community-reported workaround, not a guarantee. See the [r/rgds thread](https://www.reddit.com/r/rgds/comments/1yole2m/minecraft_rg_ds_plus_edition/). |
| [PortMaster](https://portmaster.games/) | Port collection / launcher | **Community-reported on BananaOS.** RG DS Plus users have reported running ports including Doom, Duke Nukem 3D, and Blood. Individual ports may need extra files, libraries, configuration, or troubleshooting. See the [r/rgds report](https://www.reddit.com/r/rgds/comments/1xkei92/bananaos_for_rg_ds_plus/). |
| [Celeste 64](https://www.reddit.com/r/rgds/comments/1yizbn1/has_anyone_tried_portmaster_games_for_the_rg_ds/) | Game port | **Community-reported.** A user reported getting this running among their PortMaster tests; other reports vary. Verify the exact build and installation instructions before listing it as confirmed. |

## Gaming tools and companion apps

| Project | Purpose | Compatibility / notes |
|---|---|---|
| [Pixelado Party](https://github.com/Bananalinux/BananaLinux/releases) | Local multiplayer for DS and GBA games | **BananaOS Store listing.** BananaOS release notes describe local play over Wi-Fi between 2–4 handhelds, with larger groups experimental. Follow the release notes to the current Store entry. |
| [PokeDaisy](https://pokedaisy.com/) | Pokémon companion | **BananaOS Store listing.** Gaming companion app. Note that the BananaOS issue tracker has a report that the BananaOS version currently uses a single-screen layout; don't assume the second-screen companion layout is implemented. |

## Experimental and community projects

These are worth watching, but should not be presented as stable BananaOS ports until compatibility is established.

| Project | Type | Status / notes |
|---|---|---|
| [ScubaVM](https://www.reddit.com/r/rgds/comments/1yuyusw/scummvm_on_bananaos/) | Dual-screen ScummVM app | **Work in progress.** A community post describes an RG DS Plus-compatible build with a game display on top and touch-control deck below. Add its source repository here once the author publishes or confirms the canonical project link. |
| [PeeledOS](https://www.reddit.com/r/rgds/comments/1ycjpua/i_forked_bananaos_to_run_3ds_games_on_the_rg_ds/) | BananaOS-derived 3DS-focused OS | **Experimental OS fork, not an app/port.** Included as a related project to watch, not in the main emulator list. |
| [Peel Brew 3DS](https://github.com/ievy3/Peel-Brew-3DS) | Homebrew / port catalogue for Peel | **BananaOS / Peel ecosystem.** Community announcement describes an on-device homebrew store with games and ports; many ports require files from a user's own copy of the original game. |

## Compatibility labels

Use these labels consistently when adding or updating entries:

- **Verified** — tested on an RG DS Plus running BananaOS; include OS/app versions and, ideally, a test report.
- **Community-reported** — a credible user report exists, but maintainers of this list have not reproduced it.
- **Experimental** — work in progress, unstable, incomplete, or known to need workarounds.
- **Untested** — plausible candidate, but no reliable RG DS Plus + BananaOS test report yet.
- **Not working** — a reproducible failure is known for the stated device / OS / version combination. Include the affected version and evidence.

Do not use “works” without saying **which device**, **which OS**, and (when known) **which version**.

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

Good submissions include:

- RG DS Plus-native games and applications.
- Ports adapted from other Linux handhelds or platforms that can run on BananaOS.
- Specialised emulators such as Peel 3DS, EasyCast, and EasyPSP.
- Gaming-focused homebrew and useful companion tools.

Out of scope:

- Generic apps with no meaningful gaming or handheld connection.
- Generic emulator lists that are not adapted to, tested on, or particularly useful for the RG DS Plus.
- ROMs, BIOS files, copyrighted game data, or links to unauthorised copies.

## Sources and research

Discovery sources include the [BananaOS repository](https://github.com/Bananalinux/BananaLinux), its [emulator documentation](https://github.com/Bananalinux/BananaLinux/blob/main/docs/EMULATORS.md), and community reports from [r/rgds](https://www.reddit.com/r/rgds/) and [r/ANBERNIC](https://www.reddit.com/r/ANBERNIC/).

Useful starting discussions:

- [Peel 3DS development and BananaOS installation](https://www.reddit.com/r/rgds/comments/1ym1ml8/peel_keeps_getting_better/)
- [RG DS Plus game recommendations](https://www.reddit.com/r/rgds/comments/1yt70hu/rg_ds_plus_game_reccomendations/)
- [PortMaster reports on BananaOS](https://www.reddit.com/r/rgds/comments/1xkei92/bananaos_for_rg_ds_plus/)
- [Minecraft RG DS Plus Edition](https://www.reddit.com/r/rgds/comments/1yole2m/minecraft_rg_ds_plus_edition/)
- [ScubaVM on BananaOS](https://www.reddit.com/r/rgds/comments/1yuyusw/scummvm_on_bananaos/)
- [RG DS Plus + BananaOS discussion on r/ANBERNIC](https://www.reddit.com/r/ANBERNIC/comments/1ylvvx2/bananaos_peel3ds/)

---

Maintained by the community. Not affiliated with Anbernic or the BananaOS developers.
