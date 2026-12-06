<div align="center">

[Home](../README.md) · [← 01 History](01-HISTORY-AND-TIMELINE.md) · **02 Compatibility Matrix** · [03 Jailbreak Guides →](03-JAILBREAK-GUIDES.md) · [Glossary](../GLOSSARY.md)

</div>

# Chapter 02 — Complete Device × iOS Compatibility Matrix (iPhone 2G → iPhone 17 / M4)

> **Last verified:** December 2026 · Always confirm your exact iOS build number on **[ios.cfw.guide](https://ios.cfw.guide/get-started/)** and **[AppleDB](https://appledb.dev/)** before running any tool.

---

## Quick Decision Flowchart

```mermaid
flowchart TD
    A["Check Your Chip & iOS Version"] --> B{"32-bit Device?\n(S5L8900 – A6X: iPhone 2G–5c, iPad 1–4)"}
    B -- Yes --> C["Legacy iOS Kit / EverPwnage / Carbon\n+ CoolBooter Dualboot (iOS 1.0–10.3.4)"]
    B -- No --> D{"iOS 14.8.1 or Lower?"}
    D -- Yes --> E["Taurine (iOS 14) · Odyssey (iOS 13)\nunc0ver (11–14.8) · checkra1n (A7–A11)"]
    D -- No --> F{"Modern iOS 15 – iOS 26"}
    F --> G{"A8–A11 (arm64)\niOS 15.0 – 18.7.1"}
    F --> H{"A12–A13 (arm64e)\n15.0–18.7.1 or 26.0–26.0.1"}
    F --> I{"A14–A17 Pro / M1–M2\niOS 15.0 – 17.3.1"}
    F --> J{"A14+ on 17.4–26.x\nor A18/A19 / M3–M4"}
    G --> K["Dopamine 3 (Best Daily)\nor palera1n (checkm8)"]
    H --> L["Dopamine 3 (Rootless)\nor Dopamine-roothide"]
    I --> L
    J --> M["No Full JB Yet:\nSideStore + LiveContainer + StikDebug\n+ Nugget / misaka26 (<= 26.1)"]
```

---

## Complete Hardware Compatibility Reference (Every Apple SoC Generation)

### iPhones (2007–2026)

| Chip | Arch | iPhone Models | BootROM Exploit | Shipped → Max iOS | Best Modern / Final Jailbreak | TrollStore 2 | Downgrade Path |
|---|---|---|---|---|---|---|---|
| **S5L8900 / A2 / A3** | `armv6/v7` (32-bit) | iPhone 2G, 3G, 3GS | `24Kpwn` / `alloc8` / `limera1n` | `1.0` → `6.1.6` | [Legacy iOS Kit](https://github.com/LukeZGD/Legacy-iOS-Kit) / `p0sixspwn` | ❌ | Blobless/Tethered via Legacy iOS Kit |
| **A4** | `armv7` (32-bit) | iPhone 4 | **`limera1n`** (unpatchable) | `4.0` → `7.1.2` | [EverPwnage](https://github.com/LukeZGD/EverPwnage) / Legacy iOS Kit | ❌ | Any iOS via `limera1n` / blobs / CoolBooter |
| **A5** | `armv7` (32-bit) | iPhone 4s | **`checkm8`** | `5.0` → `9.3.6` | **[Carbon](https://ios.cfw.guide/using-carbon/) + [iocaste](https://github.com/staturnzz/iocaste)** / EverPwnage | ❌ | **Untethered blobless** to `6.1.3` & `8.4.1` (Legacy iOS Kit) + CoolBooter |
| **A6** | `armv7s` (32-bit) | iPhone 5, iPhone 5c | **`checkm8`** | `6.0` → `10.3.4` | `socket` (`10.x`) · Carbon (`8–9.x`) | ❌ | iPhone 5: **blobless** `8.4.1` + CoolBooter `iOS 6` |
| **A7** | `arm64` | iPhone 5s | **`checkm8`** | `7.0` → `12.5.7` | `Chimera` / `checkra1n` (`12.x`) | ❌ | **Untethered blobless** to `10.3.3` (Legacy iOS Kit) |
| **A8** | `arm64` | iPhone 6, 6 Plus | **`checkm8`** | `8.0` → `12.5.7` | `Chimera` / `unc0ver` / `checkra1n` | ❌ | Blobs w/ compatible SEP |
| **A9** | `arm64` | iPhone 6s, 6s Plus, SE (1st Gen) | **`checkm8`** | `9.0` → `15.8.x` | **[Dopamine 3](https://github.com/opa334/Dopamine)** (`15.0–15.8.8`) / `palera1n` | ✅ `14.0–15.8.x` | **[turdus merula](https://sep.lol/)** — ANY iOS (untethered w/ blobs, tethered w/o!) |
| **A10 Fusion** | `arm64` | iPhone 7, 7 Plus | **`checkm8`** | `10.0` → `15.8.x` | **[Dopamine 3](https://github.com/opa334/Dopamine)** (`15.0–15.8.8`) / `palera1n` | ✅ `14.0–15.8.x` | **[turdus merula](https://sep.lol/)** — ANY iOS (untethered w/ blobs, tethered w/o!) |
| **A11 Bionic** | `arm64` | iPhone 8, 8 Plus, iPhone X | **`checkm8`** | `11.0` → `16.7.x` | **[Dopamine 3](https://github.com/opa334/Dopamine)** (`15.0–16.7.x`) / `palera1n` *(no passcode!)* | ✅ `14.0–16.6.1`, `16.7 RC` | `futurerestore` (limited by SEP) |
| **A12 Bionic** | `arm64e` (PPL) | iPhone XS, XS Max, XR | None | `12.0` → `18.7.x` | **[Dopamine 3](https://github.com/opa334/Dopamine)** (`15.0–18.7.1`) / `Dopamine-roothide` | ✅ `14.0–16.6.1`, `16.7 RC`, `17.0` | Blocked by Cryptex1 (`DelayOTA` upgrade only) |
| **A13 Bionic** | `arm64e` (PPL) | iPhone 11, 11 Pro, 11 Pro Max, SE (2nd Gen) | None | `13.0` → `26.x` | **[Dopamine 3](https://github.com/opa334/Dopamine)** (`15.0–18.7.1` & **`26.0–26.0.1`**) | ✅ `14.0–16.6.1`, `16.7 RC`, `17.0` | Blocked by Cryptex1 (`DelayOTA` upgrade only) |
| **A14 Bionic** | `arm64e` (PPL) | iPhone 12 mini, 12, 12 Pro, 12 Pro Max | None | `14.1` → `26.x` | **[Dopamine 3](https://github.com/opa334/Dopamine)** (`15.0–17.3.1`) / `Taurine` (`14.x`) | ✅ `14.1–16.6.1`, `16.7 RC`, `17.0` | Blocked by Cryptex1 (`DelayOTA` upgrade only) |
| **A15 Bionic** | `arm64e` (SPTM 17+) | iPhone 13 Series, SE (3rd Gen), iPhone 14, 14 Plus | None | `15.0` → `26.x` | **[Dopamine 3](https://github.com/opa334/Dopamine)** (`15.0–17.3.1`) / `Dopamine-roothide` | ✅ `15.0–16.6.1`, `16.7 RC`, `17.0` | Blocked by Cryptex1 (`DelayOTA` upgrade only) |
| **A16 Bionic** | `arm64e` (SPTM 17+) | iPhone 14 Pro/Max, iPhone 15, 15 Plus | None | `16.0` → `26.x` | **[Dopamine 3](https://github.com/opa334/Dopamine)** (`16.0–17.3.1`) / `Dopamine-roothide` | ✅ `16.0–16.6.1`, `16.7 RC`, `17.0` | Blocked by Cryptex1 (`DelayOTA` upgrade only) |
| **A17 Pro** | `arm64e` (SPTM) | iPhone 15 Pro, 15 Pro Max | None | `17.0` → `26.x` | **[Dopamine 3](https://github.com/opa334/Dopamine)** (`17.0–17.3.1`) | ✅ `17.0` ONLY | Blocked by Cryptex1 (`DelayOTA` upgrade only) |
| **A18 / A18 Pro** | `arm64e` (SPTM) | iPhone 16, 16 Plus, 16e, 16 Pro, 16 Pro Max | None | `18.0` → `26.x` | **None yet** — Stay on lowest iOS! (Use SideStore + LiveContainer + Nugget `≤ 26.1`) | ❌ | `DelayOTA` upgrade only |
| **A19 / A19 Pro** | `arm64e` (SPTM) | iPhone 17 Series / iPhone Air | None | `26.0` → `26.x` | **None yet** — Stay on lowest iOS! (Use SideStore + LiveContainer + Nugget `≤ 26.1`) | ❌ | `DelayOTA` upgrade only |

### iPads, iPod touch & Apple TV Highlights

| Device Line | Chip | Jailbreak Highlights (2026) | Special Notes |
|---|---|---|---|
| **iPad 1–4, iPad mini 1** | A4 – A6X (32-bit) | `Legacy iOS Kit` · `Carbon + iocaste` · `EverPwnage` | iPad 2 (`2,1–2,3`) supports blobless `6.1.3` & `8.4.1` + CoolBooter |
| **iPad Air 1, mini 2/3** | A7 (`arm64`) | `Chimera` / `checkra1n` (`12.5.7`) | Blobless OTA downgrade to `iOS 10.3.3` via Legacy iOS Kit |
| **iPad Air 2, mini 4** | A8 / A8X (`arm64`) | `Dopamine 3` (`15.0–15.8.x`) · `palera1n` | Full `checkm8` support |
| **iPad 5, 6, 7 & iPad Pro 1G/2G** | A9 – A10X (`arm64`) | **`Dopamine 3`** (`15.0–18.7.1`) · **`palera1n`** (`15.0+` — iPad 7 runs iPadOS 18!) | **All A9–A10X iPads support [`turdus merula`](https://sep.lol/) downgrades!** |
| **iPad Air 3, mini 5, iPad 8/9** | A12 – A13 (`arm64e`) | **`Dopamine 3`** (`15.0–18.7.1` & **`26.0–26.0.1`**) | Huge win: iPad 9 / Air 3 / mini 5 stay jailbreakable on modern iPadOS |
| **iPad Air 4/5, iPad 10, mini 6, Pro M1/M2** | A14 – A15 / M1 – M2 | **`Dopamine 3`** (`15.0–17.3.1`) · `TrollStore 2` (`≤ 16.6.1, 17.0`) | Desktop-class UTM/DolphiniOS/MeloNX powerhouses with JIT |
| **iPad Air M3 / iPad Pro M4** | M3 / M4 | No full JB yet — use **SideStore + LiveContainer + StikDebug + Nugget (`≤ 26.1`)** | Stay on lowest iPadOS! |
| **iPod touch 7th Gen** | A10 Fusion (`arm64`) | `Dopamine 3` (`15.0–15.8.x`) · `palera1n` · `turdus merula` | Final iPod touch ever made; fully unlocked via checkm8 & sep.lol |
| **Apple TV HD / 4K 1st Gen** | A8 / A10X | `palera1n` (`tvOS 15+`) · `checkra1n` (`tvOS 12–14`) | USB-C (HD) or breakout cable (4K 1G) required |

---

## Complete iOS Version-by-Version Matrix (1.0 → 26.2+)

| iOS Version | Primary Recommended Jailbreak | Secondary / Historical Tools | Type |
|---|---|---|---|
| **1.0 – 3.1.3** | [Legacy iOS Kit](https://github.com/LukeZGD/Legacy-iOS-Kit) | `AppTapp`, `ZiPhone`, `PwnageTool`, `redsn0w`, `blackra1n`, `Spirit` | Untethered |
| **4.0 – 5.1.1** | [Legacy iOS Kit](https://github.com/LukeZGD/Legacy-iOS-Kit) | `JailbreakMe 2/3`, `limera1n`, `greenpois0n`, `sn0wbreeze`, `Absinthe` | Untethered |
| **6.0 – 6.1.6** | [Legacy iOS Kit](https://github.com/LukeZGD/Legacy-iOS-Kit) | `evasi0n` (`6.0–6.1.2`), `p0sixspwn` (`6.1.3–6.1.6`) | Untethered |
| **7.0 – 7.1.2** | [EverPwnage](https://github.com/LukeZGD/EverPwnage) (32-bit) · `Pangu 7` (64-bit) | `evasi0n7` (`7.0–7.0.6`), `Legacy iOS Kit` | Untethered |
| **8.0 – 8.4.1** | [Carbon](https://ios.cfw.guide/using-carbon/) / [EverPwnage](https://github.com/LukeZGD/EverPwnage) (32-bit) · `wtfis` / `TaiG` (64-bit) | `Pangu8`, `EtasonJB` (`8.4.1` 32-bit) | Untethered |
| **9.0 – 9.3.6** | [Carbon](https://ios.cfw.guide/using-carbon/) + [iocaste](https://github.com/staturnzz/iocaste) / [EverPwnage](https://github.com/LukeZGD/EverPwnage) (32-bit) · `Pangu9` / `Kok3shi9` (64-bit) | `Home Depot`, `Phoenix`, `Pangu 9.2–9.3.3` | Untethered (32-bit) / Semi-Untethered |
| **10.0 – 10.3.4** | `socket` (32-bit) · `TotallyNotSpyware` / `Meridian` / `doubleH3lix` (64-bit) | `Yalu`, `h3lix`, `Saïgon`, `g0blin` | Semi-Untethered |
| **11.0 – 11.4.1** | [unc0ver](https://github.com/pwn20wndstuff/Undecimus) | [Electra](https://github.com/coolstar/electra) | Semi-Untethered |
| **12.0 – 12.5.7** | [Chimera](https://ios.cfw.guide/installing-chimera/) (A7–A11) · `unc0ver` (A7–A12) | `checkra1n` (A7–A11) | Semi-Untethered / Semi-Tethered |
| **13.0 – 13.7** | [Odyssey](https://github.com/Odyssey-Team/Odyssey) | `unc0ver`, `checkra1n` (A9–A11) | Semi-Untethered / Semi-Tethered |
| **14.0 – 14.8.1** | [Taurine](https://github.com/Odyssey-Team/Taurine) | `unc0ver` (+ [Fugu14](https://github.com/LinusHenze/Fugu14) untether `14.4–14.5.1`), `checkra1n` | Semi-Untethered / Untethered |
| **15.0 – 16.6.1** | **[Dopamine 3](https://github.com/opa334/Dopamine)** (`3.0.7+`) | `Dopamine-roothide`, `palera1n` (A8–A11), `Serotonin` (`16.0–16.6.1`) | Rootless Semi-Untethered (+ TrollStore 2) |
| **16.7 RC (`20H18`)** | **[Dopamine 3](https://github.com/opa334/Dopamine)** | `NathanLR`, `palera1n` (A8–A11) | Rootless Semi-Untethered (+ TrollStore 2) |
| **16.7 – 17.3.1** | **[Dopamine 3](https://github.com/opa334/Dopamine)** (`15.0–17.3.1` arm64e & arm64) | `Dopamine-roothide`, `NathanLR` (`17.0`), `palera1n` (A8–A11) | Rootless Semi-Untethered (TrollStore on `17.0` only) |
| **17.4 – 18.7.1** | **[Dopamine 3](https://github.com/opa334/Dopamine)** (**A8–A13** only) · `palera1n` (A8–A11) | A14+: **No full JB yet** (SideStore + LiveContainer + StikDebug + Nugget/misaka26) | Rootless Semi-Untethered (≤ A13) / Jailed (A14+) |
| **26.0 – 26.0.1** | **[Dopamine 3](https://github.com/opa334/Dopamine)** (**A12–A13** only!) | A14+: **No full JB yet** (SideStore + LiveContainer + StikDebug + Nugget/misaka26) | Rootless Semi-Untethered (A12–A13) / Jailed (A14+) |
| **26.0.2 – 26.1 / 26.2b1** | **No full JB yet** | **Nugget** (`BookRestore`) + **misaka26** + **SideStore + LiveContainer + StikDebug** | Jailed Customization + Sideloading |
| **26.2+** | **No full JB yet** (`MobileGestalt` patched) | **SideStore + LiveContainer + StikDebug** (TXM JIT scripts) + limited Nugget flags | Sideloading + Jailed |

> [!IMPORTANT]
> **Dopamine 3 Build Advisory:** Always install **Dopamine `3.0.7` or newer** (latest verified: **`3.0.13`**). Avoid `3.0–3.0.6` due to a documented environment-update bug.

---

## TrollStore 2 Exact Compatibility Table

TrollStore relies on two **CoreTrust** bugs patched in `16.7` (final) and `17.0.1`. Versions `16.7.x` (except `16.7 RC`) and `17.0.1+` will **never** receive native TrollStore.

| Firmware | Chip Support | Official Installer |
|---|---|---|
| `14.0 beta 2 – 14.8.1` | A8 – A14 | [TrollInstallerX](https://github.com/alfiecg24/TrollInstallerX) or TrollHelper (via JB) |
| `15.0 – 16.6.1` | All (`arm64` & `arm64e`) | **[TrollInstallerX](https://github.com/alfiecg24/TrollInstallerX)** |
| `16.7 RC (20H18 ONLY)` | All | [TrollRestore](https://github.com/JJTech0130/TrollRestore) / [misaka26](https://github.com/straight-tamago/misaka26) |
| `17.0 (including betas)` | All (`arm64` & `arm64e`) | **[TrollRestore](https://github.com/JJTech0130/TrollRestore)** / [misaka26](https://github.com/straight-tamago/misaka26) |
| `16.7 final+` / `17.0.1–26.x` | — | Not supported (Use **TrollStore Lite** when jailbroken, or **SideStore + LiveContainer** when jailed) |

---

## Environment Comparison: Rootless vs. RootHide vs. Semi-JB vs. Jailed

| Capability | Rootless (`Dopamine 3` / `palera1n`) | RootHide (`Dopamine-roothide`) | Semi-JB (`NathanLR` / `Serotonin`) | Jailed (`SideStore` + `Nugget` + `TrollFools`) |
|---|---|---|---|---|
| **SpringBoard & System Daemon Tweaks** | Full | Full | SpringBoard & Apps only | App-level injection & MobileGestalt flags only |
| **Sealed System Volume (SSV) Intact** | Yes | Yes | Yes | Yes |
| **Banking / Anti-Cheat Detection Stealth** | Moderate (use Choicy / Shadow) | **Best-in-Class** (randomized prefix) | Very High | Stock (zero JB detection) |
| **Package Managers (`Sileo` / `Zebra`)** | Full | Full (+ RootHide Patcher) | Partial (rootless subset) | AltStore / SideStore JSON repos |
| **PC Required After Reboot** | No (`Dopamine`) / Yes (`palera1n`) | No | No | No (SideStore refreshes via LocalDevVPN) |

---

<div align="center">

[Home](../README.md) · [← 01 History](01-HISTORY-AND-TIMELINE.md) · [Next: 03 Jailbreak Guides →](03-JAILBREAK-GUIDES.md)

</div>
