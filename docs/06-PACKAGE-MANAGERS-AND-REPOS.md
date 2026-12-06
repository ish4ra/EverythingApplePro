<div align="center">

[Home](../README.md) · [← 05 No-JB Customization](05-NO-JAILBREAK-CUSTOMIZATION.md) · **06 Package Managers & Repos** · [07 Tweaks Directory →](07-TWEAKS-DIRECTORY.md) · [Glossary](../GLOSSARY.md)

</div>

# Chapter 06 — Package Managers, Bootstraps, Injection Layers & 30+ Verified Repositories

Everything that sits underneath your tweaks: APT package managers, Unix bootstraps, hooking engines, rootful-to-rootless converters, and a verified directory of modern and legacy repositories.

---

## Package Managers (Modern & Legacy)

| Manager | Status (2026) | Rootless / RootHide | Bootstrap | Official Repo | Best For |
|---|---|---|---|---|---|
| <img src="../assets/icons/sileo.png" width="18" height="18" valign="middle" /> &nbsp;**[Sileo](https://github.com/Sileo/Sileo)** | **Primary Standard** | Native | Procursus / RootHide | [Sileo/Sileo](https://github.com/Sileo/Sileo) | Fast native Swift UI, modern APT backend, default on Dopamine, palera1n, Taurine, and Odyssey. |
| <img src="../assets/icons/zebra.png" width="18" height="18" valign="middle" /> &nbsp;**[Zebra](https://github.com/zbrateam/Zebra)** | **Active** | Native | Procursus / Legacy | [zbrateam/Zebra](https://github.com/zbrateam/Zebra) | Ultra-lightweight UIKit manager spanning **iOS 9 through modern rootless iOS 26** with great batch queue controls. |
| **[Irisin (ex-Saily)](https://github.com/Lakr233/Irisin)** | **Active** | Native | Procursus | [Lakr233/Irisin](https://github.com/Lakr233/Irisin) | Modern open-source package manager successor to Saily by Lakr233. |
| <img src="../assets/icons/cydia.png" width="18" height="18" valign="middle" /> &nbsp;**[Cydia](https://github.com/sbingner/cydia)** | **Legacy Only (`≤ iOS 14`)** | Rootful only | Telesphoreo / Elucubratus | [sbingner/cydia](https://github.com/sbingner/cydia) | Created by Jay Freeman (**saurik**) in 2008. Still standard on legacy iOS 2–14 devices; obsolete on iOS 15+ rootless jailbreaks. |
| **Installer 5** | Historical / Niche | Limited | Legacy | AppTapp | Spiritual successor to the original 2007 iPhone OS 1.0 `Installer.app`. |

---

## Bootstraps & Tweak Hooking Engines

### Unix Bootstraps
- **[Procursus](https://github.com/ProcursusTeam/Procursus)** *(2020–2026 Modern Standard)* — Open-source, actively maintained cross-platform Darwin bootstrap providing `apt`, `dpkg`, `zsh`/`bash`, `openssh`, `coreutils`, `sudo`, and modern libraries across Dopamine, palera1n, Taurine, Odyssey, and odysseyra1n.
- **[RootHide Bootstrap](https://github.com/roothide/Bootstrap)** — Randomized-prefix bootstrap supporting `Dopamine-roothide` and semi-jailbreaks.
- **Elucubratus** *(Sam Bingner — unc0ver / checkra1n default)* & **Telesphoreo** *(saurik — classic iOS 2–10)* — Legacy rootful bootstraps.

### Tweak Injection & Hooking Layers

| Engine | Era | Used By | Architecture | Official Repo |
|---|---|---|---|---|
| **[ElleKit](https://github.com/tealbathingsuit/ellekit)** | **2023–2026 (Modern)** | Dopamine 1–3, palera1n, NathanLR, Serotonin, Feather | Rootless / RootHide / ARM64e PAC | [tealbathingsuit/ellekit](https://github.com/tealbathingsuit/ellekit) |
| **libhooker** | 2020–2023 | Taurine, Odyssey, Chimera, odysseyra1n | Rootful (`iOS 12–14`) | Odyssey Team |
| **Substitute** | 2018–2022 | unc0ver, Electra, Meridian | Rootful (`iOS 10–14`) | comex / Sam Bingner |
| **Cydia Substrate** | 2008–2020 | Cydia, evasi0n, Pangu, TaiG, checkra1n (default) | Rootful (`iOS 2–14`) | Jay Freeman (**saurik**) |

---

## Verified APT Repositories Directory

Add these URLs directly inside **Sileo** (`Sources → +`) or **Zebra**.

### Tier 1 — Essential Modern Rootless Storefronts

| Repository | APT URL | Key Packages |
|---|---|---|
| **Havoc** | `https://havoc.app/` | Premier modern marketplace for free & paid rootless tweaks (`Crane`, `Lynx 2`, `CopyLog`, `Atria`, `TrollStore Lite`, `Velvet 2`, `Snapper 3`, `Jade`) |
| **Chariz** | `https://repo.chariz.com/` | Curated rootless & legacy powerhouse (`NewTerm 3`, `Ampere`, `IconOrder`, `Aim`, `Kalm`, `Axon`, `CCSupport` mirrors) |
| **ElleKit** | `https://ellekit.space/` | Official `ElleKit` tweak injector updates |
| **BigBoss** | `http://apt.thebigboss.org/repofiles/cydia/` | Historic giant repository (massive legacy archive + selected rootless utilities) |
| **Procursus** | *(pre-installed)* | Core CLI tools, `apt`, `dpkg`, `openssh`, `zsh`, `python3`, `git`, `curl`, `ldid` |

### Tier 2 — Flagship Individual Developer Repos

| Developer / Repo | APT URL | Notable Tweaks & Utilities |
|---|---|---|
| **opa334's Repo** | `https://opa334.github.io/` | **`Choicy`**, **`Safari Plus`**, **`CCSupport`**, `AltList`, `TrollStore` helpers |
| **SparkDev** | `https://sparkdev.me/` | **`SnowBoard`** theming engine + all SnowBoard extensions (Fonts, StatusBar, UI, Dock, Respring) |
| **TIGI Software** | `https://tigisoftware.com/cydia/` | **`Filza File Manager`** (rootless & rootful) and **`Apps Manager`** |
| **Ivano Bilenchi (iCleaner)** | `https://ib-soft.net/repo/` | **`iCleaner Pro`** (official rootless & beta builds) |
| **jjolano's Repo** | `https://ios.jjolano.me/` | **`Shadow`** (modern open-source jailbreak detection bypass) |
| **PoomSmart's Repo** | `https://poomsmart.github.io/repo/` | **`YouPiP`**, **`YTUHD`**, **`Return YouTube Dislike`**, `EmojiPort`, `YTABConfig` |
| **ichitaso's Repo** | `https://cydia.ichitaso.com/` | **`PowerSelector`**, **`AppData`**, `PrimalFolder 2`, `iKeywi` |
| **Fouad's Repo** | `https://apt.fouadraheb.com/` | **`Watusi 3`** for WhatsApp & social app enhancements |
| **Elias Limneos** | `https://limneos.net/repo/` | `BioProtect XS`, `AudioRecorder XS`, `CallBar` (legacy), `NFCWriter XS` |
| **NiceiOS** | `https://repo.niceios.com/` | `NiceBarX`, `NiceCaller` |
| **P2KDev's Repo** | `https://p2kdev.github.io/repo/` | Lightweight SpringBoard & status-bar rootless tweaks |
| **Anamy / YouRepo** | `https://repo.anamy.gay/` | Rootless utilities & modern ports |
| **Havoc / RootHide Repos** | Built into RootHide Manager | Native RootHide-compiled tweaks & `RootHide Patcher` |

### Tier 3 — Legacy iOS Revival Repos (`iPhone OS 3 – iOS 12`)

| Repository | URL | Purpose |
|---|---|---|
| **TLSRoot Certificates** | `http://tlsroot.litten.ca/` | Install modern SSL/TLS root certificates via Safari so HTTPS repos & websites work on iOS 3–12 |
| **LukeZGD's Repo** | `https://lukezgd.github.io/repo/` | **`iocaste untether`** (Carbon `9.3.5–9.3.6` untether) & legacy fixes |
| **bag.xml's Repo** | `https://cydia.bag-xml.com/` | **`TubeRepair`** (classic YouTube fix), **`Discord Classic`** (`iOS 5+`), **`ABMediaFixer`**, **`StoreLayoutsFix`**, **`BlueTweety`** |
| **Veteris Revival (Victor Lobe)** | `https://repo.victorlobe.me/` | **`Veteris`** open-source revival of the legacy iOS 5–8 App Store ([victorlobe/Veteris](https://github.com/victorlobe/Veteris)) |
| **CoolBooter Official** | `https://coolbooter.com/` | **`CoolBooter`** & `CoolBooterCLI` 32-bit iOS dualbooter |
| **InvoxiPlayGames (IPG)** | `https://cydia.invoxiplaygames.uk/` | **`Checkmate, Store!`** (bypass "incompatible iOS version" App Store errors), classic game/service fixes |

### Archived Hall-of-Fame Repos (Historical Reference)
- **Packix** — Dominant iOS 11–14 paid storefront; retired in 2022 and migrated catalog to **Havoc**.
- **Dynastic Repo** — Celebrated iOS 12–14 curated storefront; archived in 2021.
- **ModMyi & ZodTTD / MacCiti** — Original default Cydia repositories from 2008–2017 (preserved as read-only archives).

---

## Converting Legacy Rootful `.deb` Tweaks to Rootless / RootHide

Many older open-source or abandoned tweaks were compiled for rootful `/` (`iphoneos-arm`) instead of rootless `/var/jb` (`iphoneos-arm64`).

- **[Derootifier](https://github.com/haxi0/Derootifier)** — On-device utility that repacks simple rootful `.deb` tweaks for rootless Dopamine / palera1n by rewriting installation paths (`/Library/...` → `/var/jb/Library/...`) and fixing Mach-O dylib load commands.
- **RootHide Patcher** — Built into `Dopamine-roothide` to convert standard rootless `.deb` tweaks for RootHide's randomized prefix.
- **Limitations:** Converters work cleanly on pure UI/SpringBoard tweaks with standard `CydiaSubstrate` hooks, but **cannot** fix tweaks that hardcode `/` paths in compiled C/Obj-C binaries or rely on deprecated iOS 14 private frameworks (`SpringBoard` method changes in iOS 15–26).

---

<div align="center">

[Home](../README.md) · [← 05 No-JB Customization](05-NO-JAILBREAK-CUSTOMIZATION.md) · [Next: 07 Tweaks Directory →](07-TWEAKS-DIRECTORY.md)

</div>
