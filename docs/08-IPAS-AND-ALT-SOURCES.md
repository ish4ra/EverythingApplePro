<div align="center">

[Home](../README.md) · [← 07 Tweaks Directory](07-TWEAKS-DIRECTORY.md) · **08 IPAs & Alt Sources** · [09 Downgrading & Firmware →](09-DOWNGRADING-AND-FIRMWARE.md) · [Glossary](../GLOSSARY.md)

</div>

# Chapter 08 — Curated IPAs, Emulators, Power Utilities, DIY Builders & Verified AltStore / SideStore Sources

A complete directory of open-source sideloadable applications, high-performance emulators, CLI/GUI `.dylib` IPA injectors, DIY tweaked-app builders, and **verified official AltStore / SideStore JSON sources** that work cleanly across **SideStore**, **LiveContainer**, **AltStore**, **TrollStore**, and **Feather**.

---

## 1. Emulators & Game Engines (Complete 2026 Lineup)

| Emulator | Systems Supported | JIT Required? | iOS 26 TXM JIT (`StikDebug`)? | Official Link | Notes |
|---|---|---|---|---|---|
| <img src="../assets/icons/delta.png" width="18" height="18" valign="middle" /> &nbsp;**[Delta](https://github.com/rileytestut/Delta)** | NES, SNES, N64, GBC, GBA, DS, Genesis | No | Not needed | [rileytestut/Delta](https://github.com/rileytestut/Delta) | Official App Store + AltStore PAL + AltStore Classic gold standard. |
| <img src="../assets/icons/retroarch.png" width="18" height="18" valign="middle" /> &nbsp;**[RetroArch](https://github.com/libretro/RetroArch)** | 40+ libretro cores (PS1, Saturn, N64, Arcade, GBA, PSP, etc.) | Optional | Optional | [libretro/RetroArch](https://github.com/libretro/RetroArch) | Most comprehensive multi-core emulator (App Store + sideload IPA). |
| <img src="../assets/icons/provenance.png" width="18" height="18" valign="middle" /> &nbsp;**[Provenance](https://github.com/Provenance-Emu/Provenance)** | Atari, Sega, Nintendo, PS1, PSP, 3DO, Virtual Boy | Optional | Optional | [Provenance-Emu/Provenance](https://github.com/Provenance-Emu/Provenance) | Native iOS & tvOS frontend with official AltSource. |
| <img src="../assets/icons/ppsspp.png" width="18" height="18" valign="middle" /> &nbsp;**[PPSSPP](https://github.com/hrydgard/ppsspp)** | PlayStation Portable (PSP) | Optional (boosts HD) | Optional | [hrydgard/ppsspp](https://github.com/hrydgard/ppsspp) | Gold-standard PSP emulator with MoltenVK Metal renderer. |
| <img src="../assets/icons/dolphin.png" width="18" height="18" valign="middle" /> &nbsp;**[DolphiniOS](https://github.com/OatmealDome/dolphin-ios)** | Nintendo GameCube & Wii | **Yes** | Supported (up to `26.6`) | [OatmealDome/dolphin-ios](https://github.com/OatmealDome/dolphin-ios) | Full-speed GC/Wii emulation via `StikDebug` or TrollStore. |
| **[Play!](https://github.com/jpd002/Play-)** | PlayStation 2 (PS2) | **Yes** | Via JIT | [jpd002/Play-](https://github.com/jpd002/Play-) | Open-source PS2 emulator (also see **ARMSX2** for iOS 26 TXM JIT). |
| <img src="../assets/icons/utm.png" width="18" height="18" valign="middle" /> &nbsp;**[UTM / UTM SE](https://github.com/utmapp/UTM)** | Full QEMU Virtual Machines (Windows, Linux, macOS, ARM/x86) | **Yes** for full UTM (`UTM SE` = JIT-less) | **Yes** | [utmapp/UTM](https://github.com/utmapp/UTM) | Boot real desktop operating systems on iPhone & iPad. |
| <img src="../assets/icons/amethyst.png" width="18" height="18" valign="middle" /> &nbsp;**[Amethyst-iOS](https://github.com/AngelAuraMC/Amethyst-iOS)** | **Minecraft: Java Edition** (Fabric / Forge / Mods) | **Yes** | **Yes** | [AngelAuraMC/Amethyst-iOS](https://github.com/AngelAuraMC/Amethyst-iOS) | Official actively maintained successor to archived [PojavLauncher_iOS](https://github.com/PojavLauncherTeam/PojavLauncher_iOS). |
| **[iDOS 3 (`dospad`)](https://github.com/litchie/dospad)** | MS-DOS / Windows 3.1 / 95 retro PC games | No | Not needed | [litchie/dospad](https://github.com/litchie/dospad) | Polished DOSBox port for iPhone and iPad. |
| **Manic EMU** | Multi-console handheld & retro systems | Optional | **Yes** | Via SideStore Default Source below | Actively updated multi-system emulator with official AltSource. |
| **MeloNX** | Nintendo Switch emulation | **Yes** | **Yes** | Via SideStore Default Source below | High-performance Switch emulator supporting `StikDebug` TXM JIT. |
| **Flycast (iOS 26 Fork)** | Sega Dreamcast & NAOMI | **Yes** | **Yes** | Via SideStore Default Source below | Smooth 60 FPS Dreamcast emulation with official AltSource. |
| **Geode SDK** | Geometry Dash Mod Loader | Optional | **Yes** | Via SideStore Default Source below | Official mod ecosystem for Geometry Dash on iOS. |

---

## 2. Power-User Utilities, Terminals, Readers & Media Clients

| App | Category | Requirement | Official Repo | What It Does |
|---|---|---|---|---|
| <img src="../assets/icons/livecontainer.png" width="18" height="18" valign="middle" /> &nbsp;**[LiveContainer](https://github.com/LiveContainer/LiveContainer)** | Sideloading | Jailed (`SideStore`/`AltStore`) | [LiveContainer/LiveContainer](https://github.com/LiveContainer/LiveContainer) | Run unlimited `.ipa` apps inside 1 signed app slot + built-in `.dylib` injection & `LiveContainer2`. |
| <img src="../assets/icons/stikdebug.png" width="18" height="18" valign="middle" /> &nbsp;**[StikDebug](https://github.com/StikDebug/StikDebug)** | JIT / Debug | Jailed (`iOS 17.4+`) | [StikDebug/StikDebug](https://github.com/StikDebug/StikDebug) | On-device JIT enabler & debugger powered by `LocalDevVPN`. |
| <img src="../assets/icons/feather.png" width="18" height="18" valign="middle" /> &nbsp;**[Feather](https://github.com/claration/feather)** | Signer | Jailed (Apple Dev `.p12`) | [claration/feather](https://github.com/claration/feather) | Open-source zero-telemetry on-device IPA signer with ElleKit tweak injection. |
| <img src="../assets/icons/ksign.png" width="18" height="18" valign="middle" /> &nbsp;**[KSign](https://github.com/Nyasami/Ksign)** | Signer | Jailed (Cert) | [Nyasami/Ksign](https://github.com/Nyasami/Ksign) | Open-source cleaner alternative to ESign. |
| <img src="../assets/icons/trollfools.png" width="18" height="18" valign="middle" /> &nbsp;**[TrollFools](https://github.com/Lessica/TrollFools)** | Injector | TrollStore (`14.0–17.0`) | [Lessica/TrollFools](https://github.com/Lessica/TrollFools) | In-place `.dylib`/`.deb` injection directly into official App Store apps. |
| <img src="../assets/icons/geranium.png" width="18" height="18" valign="middle" /> &nbsp;**[Geranium](https://github.com/c22dev/Geranium)** | System Utility | TrollStore | [c22dev/Geranium](https://github.com/c22dev/Geranium) | GPS spoofing (`LocSim`), Daemon Manager, Cleaner, ScreenTime remover & Supervisor. |
| **[TrollSpeed](https://github.com/Lessica/TrollSpeed)** | Network HUD | TrollStore | [Lessica/TrollSpeed](https://github.com/Lessica/TrollSpeed) | Live floating upload/download speed indicator below status bar. |
| <img src="../assets/icons/itorrent.png" width="18" height="18" valign="middle" /> &nbsp;**[iTorrent](https://github.com/XITRIX/iTorrent)** | Torrent Client | Jailed / TrollStore (`iOS 16+`) | [XITRIX/iTorrent](https://github.com/XITRIX/iTorrent) | Native BitTorrent client with background transfers, magnet links & Files integration. |
| <img src="../assets/icons/ish.png" width="18" height="18" valign="middle" /> &nbsp;**[iSH Shell](https://github.com/ish-app/ish)** | Linux Shell | App Store / Sideload | [ish-app/ish](https://github.com/ish-app/ish) | Full Alpine Linux x86 usermode shell (`apk`, `python`, `git`, `ssh`, `vim`) on iOS. |
| **[a-Shell](https://github.com/holzschu/a-shell)** | Local Terminal | App Store / Sideload | [holzschu/a-shell](https://github.com/holzschu/a-shell) | Fast native multi-window terminal with Python, Lua, C/C++ (clang), `ffmpeg`, `yt-dlp`, and TeX! |
| **[Blink Shell](https://github.com/blinksh/blink)** | SSH / Mosh | App Store / Open Source | [blinksh/blink](https://github.com/blinksh/blink) | Pro-grade Mosh & SSH mobile shell with hardware keyboard support and VS Code remote integration. |
| <img src="../assets/icons/aidoku.png" width="18" height="18" valign="middle" /> &nbsp;**[Aidoku](https://github.com/Aidoku/Aidoku)** | Manga Reader | Sideload / TestFlight | [Aidoku/Aidoku](https://github.com/Aidoku/Aidoku) | Clean, blazing-fast native Swift manga reader with modular WASM sources. |
| **[Suwatte](https://github.com/Suwatte/Suwatte)** | Manga / Comics | App Store / Sideload | [Suwatte/Suwatte](https://github.com/Suwatte/Suwatte) | Modern iOS/iPadOS comic & manga reader supporting OPDS, local CBZ/CBR, and community runners. |
| **[Paperback](https://github.com/Paperback-iOS/app)** | Manga Reader | App Store / Sideload | [Paperback-iOS/app](https://github.com/Paperback-iOS/app) | Ad-free open-source manga reader with external source extensions. |
| **[Swiftfin](https://github.com/jellyfin/Swiftfin)** | Media Client | App Store / Open Source | [jellyfin/Swiftfin](https://github.com/jellyfin/Swiftfin) | Native SwiftUI Jellyfin client for iPhone, iPad, and Apple TV with VLCKit playback. |
| **[Moonlight iOS](https://github.com/moonlight-stream/moonlight-ios)** | Game Streaming | App Store / Sideload | [moonlight-stream/moonlight-ios](https://github.com/moonlight-stream/moonlight-ios) | Low-latency 120Hz PC game streaming client for **Sunshine / Apollo** hosts (see [ish4ra's Apollo + Artemis guide](https://github.com/ish4ra/apollo-artemis-game-streaming-guide)). |
| **[LocalSend](https://github.com/localsend/localsend)** | File Transfer | App Store / Open Source | [localsend/localsend](https://github.com/localsend/localsend) | Open-source cross-platform AirDrop alternative across iOS, Windows, Linux, Android, and macOS. |
| **[Tailscale](https://github.com/tailscale/tailscale)** | Mesh VPN | App Store / Open Source | [tailscale/tailscale](https://github.com/tailscale/tailscale) | Zero-config WireGuard mesh VPN for private homelab & remote self-hosted services. |
| **[ProxyPin](https://github.com/wanghongenpin/proxypin)** | HTTP(S) Proxy | Sideload / App Store | [wanghongenpin/proxypin](https://github.com/wanghongenpin/proxypin) | Open-source on-device HTTP(S) traffic capture & API debugger. |
| **[Userscripts](https://github.com/quoid/userscripts)** | Safari Extension | App Store / Open Source | [quoid/userscripts](https://github.com/quoid/userscripts) | Open-source Tampermonkey/Violentmonkey-compatible userscript manager for Safari. |
| **[MuffinStore](https://github.com/mineek/MuffinStore)** | App Downgrader | TrollStore / Jailbreak | [mineek/MuffinStore](https://github.com/mineek/MuffinStore) | Downgrade App Store apps cleanly to older builds directly on-device. |
| **[Mlem](https://github.com/mlemgroup/mlem)** | Social (Lemmy) | App Store / Sideload | [mlemgroup/mlem](https://github.com/mlemgroup/mlem) | Polished native SwiftUI Lemmy client inspired by Apollo. |
| **[Winston](https://github.com/lo-cafe/winston)** | Social (Reddit) | Sideload (BYO API key) | [lo-cafe/winston](https://github.com/lo-cafe/winston) | Open-source native SwiftUI Reddit client using your own Reddit API key. |

---

## 3. Open-Source DIY Tweaked App Builders & IPA Patchers

Power users avoid untrusted random pre-built IPAs from shady sites by compiling or injecting open-source tweaks directly into their own clean IPAs:

### Active Open-Source Enhancers & Client Mods

| Project | Target App | Status (Dec 2026) | Official Repo | Highlights |
|---|---|---|---|---|
| **[YTLite (YouTube Plus)](https://github.com/dayanch96/YTLite)** | YouTube | **Active** | [dayanch96/YTLite](https://github.com/dayanch96/YTLite) | 100+ YouTube tweaks (SponsorBlock, PiP, ad-blocking, background play, UI polish). |
| **[uYouEnhanced](https://github.com/arichornlover/uYouEnhanced)** | YouTube | **Active** | [arichornlover/uYouEnhanced](https://github.com/arichornlover/uYouEnhanced) | Sideload-focused continuation of uYou+ with GitHub Actions DIY build workflow. |
| **[BHTwitter](https://github.com/BandarHL/BHTwitter)** | X (Twitter) | **Active** | [BandarHL/BHTwitter](https://github.com/BandarHL/BHTwitter) | Media downloads, ad removal, confirmation prompts, custom tabs (`./build.sh --sideloaded`). |
| **[BHInstagram](https://github.com/BandarHL/BHInstagram)** | Instagram | **Active** | [BandarHL/BHInstagram](https://github.com/BandarHL/BHInstagram) | Open-source Instagram tweak adding media saving, ad hiding, and confirmation prompts. |
| **[Apollo (ImprovedCustomApi)](https://github.com/Balackburn/Apollo)** | Apollo for Reddit | **Active** | [Balackburn/Apollo](https://github.com/Balackburn/Apollo) | Keeps Apollo alive using your personal Reddit API key + official AltStore JSON source. |
| **[Watusi 3](https://github.com/FouadRaheb/Watusi-for-WhatsApp)** | WhatsApp | **Active** | [FouadRaheb/Watusi-for-WhatsApp](https://github.com/FouadRaheb/Watusi-for-WhatsApp) | Full WhatsApp privacy, scheduling, and customization suite (jailbroken & sideloaded builds). |
| **[Revenge](https://github.com/revenge-mod/revenge-bundle)** | Discord Mobile | **Active** | [revenge-mod/revenge-bundle](https://github.com/revenge-mod/revenge-bundle) | Modern open-source Discord mobile client mod (plugins & themes; active successor to archived [Bunny](https://github.com/bunny-mod/Bunny) & [Enmity](https://github.com/enmity-mod/enmity)). |
| **[YTLitePlus](https://github.com/YTLitePlus/YTLitePlus)** | YouTube | **Deprecated (2026)** | [YTLitePlus/YTLitePlus](https://github.com/YTLitePlus/YTLitePlus) | Archived — use `uYouEnhanced` or upstream `YTLite` instead. |
| **[EeveeSpotifyReborn](https://github.com/whoeevee/EeveeSpotifyReborn)** | Spotify | **Archived (Dec 2025)** | [whoeevee/EeveeSpotifyReborn](https://github.com/whoeevee/EeveeSpotifyReborn) | Historical open-source Spotify tweak patcher repository. |

### How to Inject `.dylib` / `.deb` Tweaks Into Any `.ipa` Yourself
- **CLI (macOS / Linux / GitHub Actions):**
  - **[pyzule-rw](https://github.com/asdfzxcvbn/pyzule-rw)** — Fast Python iOS IPA injector supporting `.deb`, `.dylib`, `.framework`, custom icons, Bundle ID spoofing, and minimum iOS patching.
  - **[Azule](https://github.com/mpelteshki/Azule)** *(archived May 2026)* — Classic bash-based CLI IPA tweak injector still widely referenced in GitHub Actions workflows.
- **Desktop GUI:** **[Sideloadly](https://sideloadly.io/)** → `Advanced Options` → `Inject dylibs/frameworks` → add `.deb`/`.dylib` before signing.
- **On-Device:** **[Feather](https://github.com/claration/feather)** (injects via ElleKit during signing), **[LiveContainer](https://github.com/LiveContainer/LiveContainer)** (injects at runtime!), or **[TrollFools](https://github.com/Lessica/TrollFools)** (injects in-place on TrollStore).

---

## 4. Verified Official AltStore / SideStore JSON Sources

Paste these directly into **SideStore**, **AltStore**, or **Feather** (`Sources → +`):

| Source Name | Verified JSON URL | What's Hosted |
|---|---|---|
| **SideStore Community Store** | `https://community-apps.sidestore.io/sidecommunity.json` | Curated community sideloadable apps |
| **LiveContainer Official** | `https://github.com/LiveContainer/LiveContainer/releases/download/1.0/apps.json` | LiveContainer & `LiveContainer+SideStore` |
| **StikDebug Official** | `https://stikdebug.xyz/index.json` | StikDebug on-device JIT debugger |
| **UTM Official** | `https://alt.getutm.app` | UTM & UTM SE QEMU virtual machines |
| **OatmealDome (DolphiniOS)** | `https://altstore.oatmealdome.me` | DolphiniOS GameCube & Wii emulator |
| **Provenance Official** | `https://provenance-emu.com/apps.json` | Provenance multi-system emulator |
| **Manic EMU** | `https://apps.manicemu.site/altstore` | Manic EMU multi-console emulator |
| **MeloNX** | `https://git.ryujinx.app/melonx/emu/-/raw/XC-ios-ht/source.json` | MeloNX Switch emulator |
| **Flycast iOS** | `https://github.com/chachillie/Flycast-iOS/raw/refs/heads/main/flycast-ios.json` | Sega Dreamcast & NAOMI emulator |
| **Odyssey / Taurine Official** | `https://theodyssey.dev/altstore/odysseysource.json` | Official Odyssey & Taurine jailbreaks |
| **Yattee Official** | `https://repos.yattee.stream/alt/apps.json` | Privacy-focused video client (Invidious / Piped) |
| **Geode SDK (Geometry Dash)** | `https://ios-repo.geode-sdk.org/altsource/main.json` | Geode mod loader for Geometry Dash |
| **LitSource (Ignited)** | `https://altstore.ignitedemulator.com/` | Ignited fork of Delta emulator |
| **Crystall1ne AltSource** | `https://alt.crystall1ne.dev` | Community utilities & tweaks |
| **SideStore Default Sources Master Index** | [SideStore/default-sources](https://github.com/SideStore/default-sources) | Canonical upstream trusted-sources JSON audited by SideStore |

---

<div align="center">

[Home](../README.md) · [← 07 Tweaks Directory](07-TWEAKS-DIRECTORY.md) · [Next: 09 Downgrading & Firmware →](09-DOWNGRADING-AND-FIRMWARE.md)

</div>
