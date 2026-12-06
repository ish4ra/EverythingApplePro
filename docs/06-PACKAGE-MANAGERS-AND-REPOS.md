<div align="center">

[🏠 Home](../README.md) · [← ✨ No-JB Customization](05-NO-JAILBREAK-CUSTOMIZATION.md) · [Next: 🧩 Tweaks Directory →](07-TWEAKS-DIRECTORY.md) · [📖 Glossary](../GLOSSARY.md)

</div>

# 🏪 Chapter 06 — Package Managers, Injection Layers & Trusted Repositories

Once you're jailbroken, **Package Managers** act as your APT/dpkg storefront for installing tweaks, themes, and CLI utilities — while **Tweak Injection Layers** load `.dylib` hooks into iOS processes.

---

## 📦 Package Managers (Modern & Legacy)

| Package Manager | Status (2026) | Rootless Support | Bootstrap | Official Link | Notes |
|---|---|---|---|---|---|
| **[Sileo](https://github.com/Sileo/Sileo)** | 🟢 **Primary Standard** | ✅ Native | Procursus | [Sileo/Sileo](https://github.com/Sileo/Sileo) | Fast native Swift UI, modern APT backend, default on Dopamine, palera1n, Taurine, and Odyssey. |
| **[Zebra](https://github.com/zbrateam/Zebra)** | 🟢 **Actively Maintained** | ✅ Native | Procursus / Legacy | [zbrateam/Zebra](https://github.com/zbrateam/Zebra) | Clean, ultra-snappy Objective-C/UIKit manager supporting everything from iOS 9 through modern rootless iOS 26. |
| **[Irisin (ex-Saily)](https://github.com/Lakr233/Irisin)** | 🟢 Active | ✅ Native | Procursus | [Lakr233/Irisin](https://github.com/Lakr233/Irisin) | Modern open-source package manager successor to Saily by Lakr233. |
| **[Cydia](https://github.com/sbingner/cydia)** | 🟡 **Legacy Only** | ❌ Rootful only (`≤ iOS 14`) | Telesphoreo / Elucubratus | [sbingner/cydia](https://github.com/sbingner/cydia) | Legendary pioneer created by Jay Freeman (**saurik**) in 2008. Still essential on legacy iOS 2–14 devices, but obsolete on iOS 15+ rootless jailbreaks. |
| **Installer 5** | 🟡 Niche / Historical | ⚠️ Limited | Legacy | AppTapp | Spiritual successor to the original 2007 iPhone OS 1.0 `Installer.app`. |

---

## ⚙️ Tweak Injection Engines & Bootstraps

| Layer | Era | Used By | Architecture | Official Link |
|---|---|---|---|---|
| **[ElleKit](https://github.com/tealbathingsuit/ellekit)** | **2023–2026 (Modern)** | Dopamine 1–3, palera1n, NathanLR, Serotonin, Feather | Rootless / RootHide / ARM64e PAC | [tealbathingsuit/ellekit](https://github.com/tealbathingsuit/ellekit) |
| **libhooker** | 2020–2023 | Odyssey, Taurine, Chimera, odysseyra1n | Rootful (`iOS 12–14`) | Odyssey Team |
| **Substitute** | 2018–2022 | unc0ver, Electra, Meridian | Rootful (`iOS 10–14`) | Comex / Sam Bingner |
| **Cydia Substrate** | 2008–2020 | Cydia, Pangu, TaiG, evasi0n, checkra1n (default) | Rootful (`iOS 2–14`) | Jay Freeman (**saurik**) |
| **[Procursus](https://github.com/ProcursusTeam/Procursus)** | **2020–2026 (Bootstrap)** | Dopamine, palera1n, Taurine, Odyssey | Modern Open-Source Unix Userland | [ProcursusTeam/Procursus](https://github.com/ProcursusTeam/Procursus) |

---

## 🗂️ Verified Trusted Repositories (APT Sources)

Add these directly inside **Sileo** (`Sources → +`) or **Zebra**:

### Essential Modern Rootless Repos

| Repository | URL | What You'll Find |
|---|---|---|
| **Havoc** | `https://havoc.app/` | Premier modern marketplace for rootless free & paid tweaks (Crane, Lynx 2, CopyLog, Atria, TrollStore Lite, etc.) |
| **Chariz** | `https://repo.chariz.com/` | High-quality curated rootless & legacy tweaks (NewTerm 3, Ampere, Choicy mirrors, UI tweaks) |
| **ElleKit** | `https://ellekit.space/` | Official ElleKit injection library updates |
| **opa334's Repo** | `https://opa334.github.io/` | Official home of **Choicy**, **Safari Plus**, **CCSupport**, and opa334 utilities |
| **SparkDev** | `https://sparkdev.me/` | **SnowBoard** theming engine & extensions |
| **BigBoss (Modern Mirror)** | `http://apt.thebigboss.org/repofiles/cydia/` | Historic giant repository (mostly legacy rootful, still hosts some rootless utilities) |
| **TIGI Software** | `https://tigisoftware.com/cydia/` | Official **Filza File Manager** & **Apps Manager** |
| **iCleaner Pro (Ivano Bilenchi)** | `https://ib-soft.net/repo/` | Official **iCleaner Pro** (beta & rootless releases) |
| **jjolano's Repo** | `https://ios.jjolano.me/` | Official **Shadow** jailbreak detection bypass |
| **PoomSmart's Repo** | `https://poomsmart.github.io/repo/` | Essential YouTube tweaks (`YouPiP`, `YTUHD`, `Return YouTube Dislike`), EmojiPort & system fixes |
| **ichitaso's Repo** | `https://cydia.ichitaso.com/` | Power-user utilities (PowerSelector, AppData, etc.) |

### Legacy Device Repos (iOS 3 – iOS 10)

| Repository | URL | Purpose |
|---|---|---|
| **LukeZGD's Repo** | `https://lukezgd.github.io/repo/` | **`iocaste untether`** (for Carbon iOS 9.3.5–9.3.6), legacy fixes, and certificates |
| **TLSRoot Certificates** | `http://tlsroot.litten.ca/` | Install modern root SSL/TLS certificates on legacy iOS 3–12 devices so HTTPS websites & repos work again! |
| **Karen's / Karen's Pineapple Repo** | *(archived mirrors)* | Classic `AppSync Unified` (for unsigned IPA testing on legacy devices) |

### 🪦 Archived Historic Repos (Hall of Fame)
- **Packix** — Dominant iOS 11–14 paid tweak store; shut down in 2022 and migrated catalog to **Havoc**.
- **Dynastic Repo** — Celebrated iOS 12–14 curated storefront; archived in 2021.
- **ModMyi & ZodTTD / MacCiti** — Original default Cydia repos from the iPhone OS 2–iOS 10 golden era (read-only archives).

---

## 👨‍💻 Building Your Own Tweaks (`Theos`)

Want to write your own iOS tweaks in Objective-C / Swift / Logos?

- **[Theos](https://github.com/theos/theos)** — Cross-platform build suite for macOS, Linux, and Windows WSL. Supports rootless (`THEOS_PACKAGE_SCHEME=rootless`) and RootHide (`THEOS_PACKAGE_SCHEME=roothide`) builds out of the box.
- **[Theos Official Docs](https://theos.dev/)** — Complete tutorial for Logos hooking (`%hook`, `%orig`, `%new`), PreferenceBundles, and `.deb` packaging.

---

<div align="center">

[🏠 Home](../README.md) · [← ✨ No-JB Customization](05-NO-JAILBREAK-CUSTOMIZATION.md) · [Next: 🧩 Tweaks Directory →](07-TWEAKS-DIRECTORY.md)

</div>
