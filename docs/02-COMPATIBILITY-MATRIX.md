<div align="center">

[🏠 Home](../README.md) · [← 📜 History](01-HISTORY-AND-TIMELINE.md) · [Next: 🛠️ Jailbreak Guides →](03-JAILBREAK-GUIDES.md) · [📖 Glossary](../GLOSSARY.md)

</div>

# 📱 Chapter 02 — Device × iOS Compatibility Matrix (A4 → A19 / M-Series)

> **Last verified:** December 2026 · Always double-check your exact build number on **[ios.cfw.guide](https://ios.cfw.guide/get-started/)** and **[AppleDB](https://appledb.dev/)** before running any tool.

---

## 🧭 Quick Decision Flowchart

```mermaid
flowchart TD
    A["Check Your Device Chip & iOS Version"] --> B{"32-bit Device?\n(A4–A6: iPhone 2G–5c, iPad 1–4)"}
    B -- Yes --> C["Legacy iOS Kit / EverPwnage / Carbon\n(iOS 3.1 – 10.3.4)"]
    B -- No --> D{"iOS 14.8.1 or Lower?"}
    D -- Yes --> E["Taurine (iOS 14) / Odyssey (iOS 13)\nunc0ver (iOS 11–14.8) / checkra1n (A7–A11)"]
    D -- No --> F{"Check Chip & iOS 15–26"}
    F --> G{"A8–A11 (arm64)\niOS 15.0 – 18.7.1"}
    F --> H{"A12–A13 (arm64e)\niOS 15.0–18.7.1 or 26.0–26.0.1"}
    F --> I{"A14–A17 Pro / M1–M2 (arm64e)\niOS 15.0 – 17.3.1"}
    F --> J{"A14+ on iOS 17.4–26.1\n(or A18/A19 / M3–M4)"}
    G --> K["Dopamine 3 (Recommended)\nor palera1n (checkm8)"]
    H --> L["Dopamine 3 (Rootless)\nor Dopamine-roothide"]
    I --> L
    J --> M["No Full Jailbreak Yet:\nSideStore + LiveContainer + StikDebug\n+ Nugget / misaka26 (<= 26.1)"]
```

---

## 🔥 2026 Modern Compatibility Matrix (iOS 15 – iOS 26)

| Chip Family | Example Devices | Architecture | Best Full Jailbreak | Alternative / Semi-JB | TrollStore 2 Support | Jailed Customization |
|---|---|---|---|---|---|---|
| **A8 – A11** | iPhone 6s/SE1/7/8/X, iPad Air 2, iPad 5–7, iPad Pro 1–2 | `arm64` | **[Dopamine 3](https://github.com/opa334/Dopamine)** (`15.0–18.7.1`) | **[palera1n](https://github.com/palera1n/palera1n)** (`15.0+` checkm8) | `14.0–16.6.1`, `16.7 RC`, `17.0` | Cowabunga, Nugget, misaka26 |
| **A12 – A13** | iPhone XS/XR, iPhone 11 Series, SE 2, iPad Air 3, iPad 8–9 | `arm64e` (PPL) | **[Dopamine 3](https://github.com/opa334/Dopamine)** (`15.0–18.7.1`, `26.0–26.0.1`) | **[Dopamine-roothide](https://github.com/roothide/Dopamine-roothide)**, [NathanLR](https://github.com/verygenericname/nathanlr) (`16.5.1–16.7 RC, 17.0`) | `14.0–16.6.1`, `16.7 RC`, `17.0` | Nugget (`17.0–26.1`), misaka26 (`16.0–26.1`) |
| **A14** | iPhone 12 Series, iPad Air 4, iPad 10 | `arm64e` (PPL) | **[Dopamine 3](https://github.com/opa334/Dopamine)** (`15.0–17.3.1`) | **[Dopamine-roothide](https://github.com/roothide/Dopamine-roothide)**, [Serotonin](https://github.com/SerotoninApp/Serotonin) (`16.0–16.6.1`) | `14.0–16.6.1`, `16.7 RC`, `17.0` | Nugget (`17.0–26.1`), misaka26 (`16.0–26.1`) |
| **A15 – A17 Pro / M1 – M2** | iPhone 13/SE 3/14/15 Series, iPad Pro M1–M2, iPad Air M1–M2 | `arm64e` (SPTM on iOS 17+) | **[Dopamine 3](https://github.com/opa334/Dopamine)** (`15.0–17.3.1`) | **[Dopamine-roothide](https://github.com/roothide/Dopamine-roothide)**, [NathanLR](https://github.com/verygenericname/nathanlr) (`16.5.1–16.7 RC, 17.0`) | `15.0–16.6.1`, `16.7 RC`, `17.0` | Nugget (`17.0–26.1`), misaka26 (`16.0–26.1`) |
| **A18 – A19 / M3 – M4** | iPhone 16/16e/17/Air Series, iPad Pro M4, iPad Air M3 | `arm64e` (SPTM) | **None yet** (Stay on lowest iOS!) | **Sideloading + JIT:** [SideStore](https://github.com/SideStore/SideStore) + [LiveContainer](https://github.com/LiveContainer/LiveContainer) + [StikDebug](https://github.com/StikDebug/StikDebug) | Not supported (`17.0.1+` patched) | Nugget / misaka26 (`18.0–26.1`, `26.2b1`) |

> [!IMPORTANT]
> **Dopamine 3 Version Warning:** Always use **Dopamine 3.0.7 or newer** (latest verified: **`3.0.13`**). Versions `3.0–3.0.6` had a documented jailbreak-environment update bug fixed in `3.0.7+`.

---

## 🕰️ Classic & Legacy Compatibility Matrix (iPhone OS 1.0 – iOS 14.8.1)

| iOS Version Range | Supported Chips | Primary Recommended Tool | Classic / Historical Alternatives | Type |
|---|---|---|---|---|
| **iPhone OS 1.0 – 3.1.3** | S5L8900 / A2 / A3 (2G, 3G, 3GS) | [Legacy iOS Kit](https://github.com/LukeZGD/Legacy-iOS-Kit) | `redsn0w`, `PwnageTool`, `ZiPhone`, `blackra1n`, `Spirit` | Untethered |
| **iOS 4.0 – 6.1.6** | A3 – A6 (3GS, 4, 4s, 5) | [Legacy iOS Kit](https://github.com/LukeZGD/Legacy-iOS-Kit) | `limera1n`, `greenpois0n`, `JailbreakMe 2/3`, `Absinthe`, `evasi0n`, `p0sixspwn` | Untethered |
| **iOS 7.0 – 7.1.2** | A4 – A7 (4, 4s, 5, 5c, 5s) | [EverPwnage](https://github.com/LukeZGD/EverPwnage) (32-bit) / `Pangu` (64-bit) | `evasi0n7`, `Pangu 7` | Untethered |
| **iOS 8.0 – 8.4.1** | A5 – A8 | **[Carbon](https://ios.cfw.guide/using-carbon/)** / [EverPwnage](https://github.com/LukeZGD/EverPwnage) (32-bit) · `wtfis` / `TaiG` (64-bit) | `Pangu8`, `TaiG`, `EtasonJB` | Untethered |
| **iOS 9.0 – 9.3.6** | A5 – A9 | **[Carbon](https://ios.cfw.guide/using-carbon/) + [iocaste](https://github.com/staturnzz/iocaste)** or [EverPwnage](https://github.com/LukeZGD/EverPwnage) (32-bit) · `Pangu9` / `Kok3shi9` (64-bit) | `Phoenix`, `Home Depot`, `Pangu 9.2–9.3.3` | Untethered (32-bit) / Semi-Untethered |
| **iOS 10.0 – 10.3.4** | A6 – A10 | `socket` (32-bit) · `TotallyNotSpyware` / `Meridian` / `doubleH3lix` (64-bit) | `Yalu`, `h3lix`, `Saïgon` | Semi-Untethered |
| **iOS 11.0 – 11.4.1** | A7 – A11 | [unc0ver](https://github.com/pwn20wndstuff/Undecimus) | [Electra](https://github.com/coolstar/electra) | Semi-Untethered |
| **iOS 12.0 – 12.5.7** | A7 – A12 | **[Chimera](https://ios.cfw.guide/installing-chimera/)** (A7–A11) / `unc0ver` (A7–A12) | `checkra1n` (A7–A11) | Semi-Untethered / Semi-Tethered |
| **iOS 13.0 – 13.7** | A9 – A13 | **[Odyssey](https://github.com/Odyssey-Team/Odyssey)** | `unc0ver`, `checkra1n` (A9–A11) | Semi-Untethered / Semi-Tethered |
| **iOS 14.0 – 14.8.1** | A9 – A14 | **[Taurine](https://github.com/Odyssey-Team/Taurine)** (14.0–14.8.1) | `unc0ver` (+ [Fugu14](https://github.com/LinusHenze/Fugu14) untether on 14.4–14.5.1), `checkra1n` (A9–A11) | Semi-Untethered / Untethered |

---

## 🧌 TrollStore 2 Exact Compatibility Table

TrollStore relies on two **CoreTrust** bugs patched in `iOS 16.7` (final) and `iOS 17.0.1`. Versions **16.7.x (excluding 16.7 RC)** and **17.0.1+** will **never** support TrollStore.

| iOS Version | Chip Support | Recommended Installer |
|---|---|---|
| **14.0 beta 2 – 14.8.1** | A8 – A14 | [TrollInstallerX](https://github.com/alfiecg24/TrollInstallerX) (or TrollHelper via JB) |
| **15.0 – 16.6.1** | All (`arm64` & `arm64e`) | **[TrollInstallerX](https://github.com/alfiecg24/TrollInstallerX)** |
| **16.7 RC (`20H18` ONLY)** | All | [TrollRestore](https://github.com/JJTech0130/TrollRestore) / [misaka26](https://github.com/straight-tamago/misaka26) |
| **17.0 (including betas)** | All (`arm64` & `arm64e`) | **[TrollRestore](https://github.com/JJTech0130/TrollRestore)** / [misaka26](https://github.com/straight-tamago/misaka26) |
| **16.7 final – 16.7.x / 17.0.1 – 26.x** | — | ❌ **Not Supported** (Use **TrollStore Lite** if jailbroken, or **SideStore + LiveContainer** if jailed) |

---

## ⚖️ Jailbreak Environment Comparison

| Feature | Rootless (`Dopamine` / `palera1n`) | RootHide (`Dopamine-roothide`) | Semi-Jailbreak (`NathanLR` / `Serotonin`) | Jailed (`Nugget` / `SideStore` / `TrollFools`) |
|---|---|---|---|---|
| **Full SpringBoard + Daemon Tweaks** | ✅ Yes | ✅ Yes | ⚠️ SpringBoard + Apps only | ❌ No daemons (in-app dylibs via TrollFools/Feather) |
| **Sealed System Volume (SSV) Intact** | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| **Banking / Anti-Cheat Stealth** | 🟡 Moderate (needs Choicy / Shadow) | 🟢 Excellent (randomized root) | 🟢 Very Good | 🟢 Stock (no JB detection) |
| **Package Managers (Sileo / Zebra)** | ✅ Full | ✅ Full (RootHide repos/converter) | ✅ Sileo (limited rootless tweaks) | ❌ App-level / AltStore sources |
| **Computer Needed After Reboot** | ❌ No (`Dopamine`) / ✅ Yes (`palera1n`) | ❌ No | ❌ No | ❌ No (SideStore uses LocalDevVPN) |

---

## 🔗 Live Compatibility Databases

- **[ios.cfw.guide — Device Selector](https://ios.cfw.guide/get-started/)** — Step-by-step official community guide selector for every iPhone, iPad, iPod touch, and Apple TV.
- **[AppleDB](https://appledb.dev/)** — Searchable database of every iOS build, firmware signing status, and jailbreak compatibility chart.
- **[iPhone 6s & iPhone 7 Deep-Dive Guide](https://github.com/ish4ra/iphone-6s-7-jailbreak-guide)** — Dedicated A9/A10 iOS 15.0–15.8.8 Dopamine & TrollStore handbook.

---

<div align="center">

[🏠 Home](../README.md) · [← 📜 History](01-HISTORY-AND-TIMELINE.md) · [Next: 🛠️ Jailbreak Guides →](03-JAILBREAK-GUIDES.md)

</div>
