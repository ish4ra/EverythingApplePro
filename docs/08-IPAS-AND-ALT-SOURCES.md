<div align="center">

[🏠 Home](../README.md) · [← 🧩 Tweaks Directory](07-TWEAKS-DIRECTORY.md) · [Next: ⏪ Downgrading & Firmware →](09-DOWNGRADING-AND-FIRMWARE.md) · [📖 Glossary](../GLOSSARY.md)

</div>

# 🎮 Chapter 08 — Curated IPAs, Emulators, Utilities & AltStore / SideStore Sources

A clean directory of the best sideloadable open-source emulators, power-user utilities, DIY tweaked app builders, and verified **AltStore / SideStore JSON sources** that work across **SideStore**, **LiveContainer**, **AltStore**, **TrollStore**, and **Feather**.

---

## 🕹️ Emulators & Gaming

| App | Systems Emulated | JIT Needed? | Official Link | Notes |
|---|---|---|---|---|
| **[Delta](https://github.com/rileytestut/Delta)** | NES, SNES, N64, GBC, GBA, DS, Genesis | ❌ No | [rileytestut/Delta](https://github.com/rileytestut/Delta) | Official App Store + AltStore PAL + AltStore Classic classic console powerhouse. |
| **[RetroArch](https://github.com/libretro/RetroArch)** | 40+ libretro cores (PS1, Saturn, N64, Arcade, PSP, etc.) | Optional (faster cores) | [libretro/RetroArch](https://github.com/libretro/RetroArch) | Most versatile multi-system emulator on iOS (App Store + sideloadable IPA). |
| **[Provenance](https://github.com/Provenance-Emu/Provenance)** | Atari, Sega, Nintendo, Sony PS1/PSP, 3DO, Virtual Boy | Optional | [Provenance-Emu/Provenance](https://github.com/Provenance-Emu/Provenance) | Native iOS/tvOS multi-emulator frontend with official AltSource. |
| **[PPSSPP](https://github.com/hrydgard/ppsspp)** | PlayStation Portable (PSP) | Optional (JIT boosts HD) | [hrydgard/ppsspp](https://github.com/hrydgard/ppsspp) | Gold-standard PSP emulator with Vulkan/MoltenVK Metal rendering. |
| **[DolphiniOS](https://github.com/OatmealDome/dolphin-ios)** | Nintendo GameCube & Wii | ✅ **Yes** (`StikDebug`) | [OatmealDome/dolphin-ios](https://github.com/OatmealDome/dolphin-ios) | Full-speed GameCube & Wii emulation with JIT enabled via StikDebug or TrollStore. |
| **[UTM / UTM SE](https://github.com/utmapp/UTM)** | Full QEMU Virtual Machines (Windows, Linux, macOS, ARM/x86) | ✅ Yes for full UTM (`UTM SE` runs without JIT) | [utmapp/UTM](https://github.com/utmapp/UTM) | Boot real Linux/Windows desktop VMs right on your iPhone or iPad. |
| **[Amethyst-iOS](https://github.com/AngelAuraMC/Amethyst-iOS)** | **Minecraft: Java Edition** (Modded/Fabric/Forge) | ✅ **Yes** (`StikDebug`) | [AngelAuraMC/Amethyst-iOS](https://github.com/AngelAuraMC/Amethyst-iOS) | Official actively maintained successor to the archived [PojavLauncher_iOS](https://github.com/PojavLauncherTeam/PojavLauncher_iOS). |
| **Manic EMU & MeloNX** | Multi-console & modern Switch/3DS emulation | ✅ Yes (MeloNX via `StikDebug`) | Via Official SideStore Trusted Sources below | Distributed through official SideStore/AltStore JSON repositories. |

---

## 🛠️ Power-User Sideloadable Utilities

| App | Platform / Requirement | Official Repo | What It Does |
|---|---|---|---|
| **[LiveContainer](https://github.com/LiveContainer/LiveContainer)** | Jailed (`SideStore` / `AltStore`) | [LiveContainer/LiveContainer](https://github.com/LiveContainer/LiveContainer) | Run unlimited `.ipa` apps inside 1 app slot + tweak injection + StikDebug JIT integration. |
| **[StikDebug](https://github.com/StikDebug/StikDebug)** | Jailed (`iOS 17.4+`) | [StikDebug/StikDebug](https://github.com/StikDebug/StikDebug) | On-device debugger & JIT enabler powered by `idevice` + `LocalDevVPN`. |
| **[Feather](https://github.com/claration/feather)** | Jailed (Apple Dev Cert) | [claration/feather](https://github.com/claration/feather) | Free, open-source on-device `.ipa` signer & AltSource manager with ElleKit tweak injection. |
| **[TrollFools](https://github.com/Lessica/TrollFools)** | TrollStore (`14.0–17.0`) | [Lessica/TrollFools](https://github.com/Lessica/TrollFools) | In-place `.dylib`/`.deb` injection into installed App Store apps. |
| **[TrollSpeed](https://github.com/Lessica/TrollSpeed)** | TrollStore | [Lessica/TrollSpeed](https://github.com/Lessica/TrollSpeed) | Live floating upload/download network speed indicator right below the status bar. |
| **[iTorrent](https://github.com/XITRIX/iTorrent)** | Jailed / TrollStore (`iOS 16+`) | [XITRIX/iTorrent](https://github.com/XITRIX/iTorrent) | Native open-source BitTorrent client with background downloads & Files app integration. |
| **[iSH Shell](https://github.com/ish-app/ish)** | App Store / Sideload | [ish-app/ish](https://github.com/ish-app/ish) | Full Alpine Linux x86 usermode shell right inside iOS (`apk`, `git`, `python`, `ssh`). |
| **Filza (TrollStore Edition)** | TrollStore (`14.0–17.0`) | `tigisoftware.com` | Unsandboxed root file manager without needing a full jailbreak. |

---

## 🔧 Open-Source Tweaked App Builders (DIY Injection)

Instead of trusting random pre-modified IPAs from shady websites, power users compile/inject open-source tweaks directly onto their own decrypted/official IPAs (using **GitHub Actions**, **Sideloadly**, **Feather**, or **TrollFools**):

| Project | Target App | Status (Dec 2026) | Official Repo | What It Adds |
|---|---|---|---|---|
| **[YTLite (YouTube Plus)](https://github.com/dayanch96/YTLite)** | YouTube | 🟢 **Active** | [dayanch96/YTLite](https://github.com/dayanch96/YTLite) | Modular YouTube enhancer tweak (100+ options, SponsorBlock, PiP, ad-blocking, UI customization). |
| **[uYouEnhanced](https://github.com/arichornlover/uYouEnhanced)** | YouTube | 🟢 **Active** | [arichornlover/uYouEnhanced](https://github.com/arichornlover/uYouEnhanced) | Popular sideload-focused continuation of uYou+ with SponsorBlock, Return YouTube Dislike, and GitHub Actions DIY IPA builder. |
| **[BHTwitter](https://github.com/BandarHL/BHTwitter)** | X (Twitter) | 🟢 Active | [BandarHL/BHTwitter](https://github.com/BandarHL/BHTwitter) | Media downloads, ad removal, confirmation prompts, custom tabs & themes (`./build.sh --sideloaded`). |
| **[Apollo (ImprovedCustomApi)](https://github.com/Balackburn/Apollo)** | Apollo for Reddit | 🟢 **Active** | [Balackburn/Apollo](https://github.com/Balackburn/Apollo) | Keeps the beloved Apollo Reddit client alive via your own personal Reddit API key + official AltSource. |
| **[YTLitePlus](https://github.com/YTLitePlus/YTLitePlus)** | YouTube | 🔴 **Deprecated (2026)** | [YTLitePlus/YTLitePlus](https://github.com/YTLitePlus/YTLitePlus) | Archived/deprecated in 2026 — use `uYouEnhanced` or upstream `YTLite` builders instead. |
| **[EeveeSpotifyReborn](https://github.com/whoeevee/EeveeSpotifyReborn)** | Spotify | 🟡 Archived (Dec 2025) | [whoeevee/EeveeSpotifyReborn](https://github.com/whoeevee/EeveeSpotifyReborn) | Historical open-source Spotify UI/tweak patcher repo (archived). |

---

## 📡 Verified Official AltStore / SideStore JSON Sources

Copy-paste these directly into **SideStore**, **AltStore**, or **Feather** (`Sources → +`):

| Source Name | Verified JSON URL | Contents |
|---|---|---|
| **SideStore Community Store** | `https://community-apps.sidestore.io/sidecommunity.json` | Curated community sideloadable apps |
| **LiveContainer Official** | `https://github.com/LiveContainer/LiveContainer/releases/download/1.0/apps.json` | LiveContainer & LiveContainer+SideStore |
| **StikDebug Official** | `https://stikdebug.xyz/index.json` | StikDebug on-device JIT debugger |
| **UTM Official** | `https://alt.getutm.app` | UTM & UTM SE virtual machines |
| **OatmealDome (DolphiniOS)** | `https://altstore.oatmealdome.me` | DolphiniOS GameCube & Wii emulator |
| **Provenance Official** | `https://provenance-emu.com/apps.json` | Provenance multi-system emulator |
| **Manic EMU** | `https://apps.manicemu.site/altstore` | Manic EMU multi-console emulator |
| **MeloNX** | `https://git.ryujinx.app/melonx/emu/-/raw/XC-ios-ht/source.json` | MeloNX emulator |
| **Flycast iOS** | `https://github.com/chachillie/Flycast-iOS/raw/refs/heads/main/flycast-ios.json` | Sega Dreamcast / Naomi emulator |
| **Odyssey / Taurine Official** | `https://theodyssey.dev/altstore/odysseysource.json` | Official Odyssey & Taurine jailbreaks |
| **Yattee Official** | `https://repos.yattee.stream/alt/apps.json` | Privacy-focused video player (Invidious/Piped) |
| **Geode SDK (Geometry Dash)** | `https://ios-repo.geode-sdk.org/altsource/main.json` | Geode mod loader for iOS |
| **SideStore Default Sources Index** | [SideStore/default-sources](https://github.com/SideStore/default-sources) | Canonical upstream list audited by the SideStore team |

---

<div align="center">

[🏠 Home](../README.md) · [← 🧩 Tweaks Directory](07-TWEAKS-DIRECTORY.md) · [Next: ⏪ Downgrading & Firmware →](09-DOWNGRADING-AND-FIRMWARE.md)

</div>
