<div align="center">

[Home](../README.md) · [← 12 Legacy iOS Survival](12-LEGACY-IOS-SURVIVAL-GUIDE.md) · **13 Communities, Wikis & Archives** · [14 Ad-Blocking, Privacy & Networking →](14-ADBLOCKING-PRIVACY-AND-NETWORKING.md) · [Glossary](../GLOSSARY.md)

</div>

# Chapter 13 — Communities, Authoritative Wikis, Trackers & Historical Media Archives

Knowing **where** to verify breaking exploit news, ask troubleshooting questions, track firmware signing windows, commission custom tweaks, and explore two decades of iOS archival culture is just as important as knowing the tools themselves.

---

## 1. Authoritative Wikis & Reference Databases (Bookmark These First)

| Resource | URL | What It Is Best For |
|---|---|---|
| **iOS CFW Guide (`ios.cfw.guide`)** | [ios.cfw.guide](https://ios.cfw.guide/) | The #1 canonical, peer-reviewed, step-by-step jailbreak & TrollStore walkthrough hub for every Apple device. Always check here before trusting a YouTube tutorial. |
| **AppleDB** | [appledb.dev](https://appledb.dev/) | Machine-readable database of every iPhone, iPad, iPod, Apple TV, Apple Watch, HomePod, firmware build, beta, RC, and jailbreak compatibility mapping. |
| **The Apple Wiki** | [theapplewiki.com](https://theapplewiki.com/) | Deep technical encyclopedia of Apple hardware identifiers, SoC codenames, BootROM/iBoot keys, firmware decryption keys, exploit CVEs, and jailbreak history (spiritual successor to the classic `iPhoneWiki`). |
| **IPSW.me** | [ipsw.me](https://ipsw.me/) | Live Apple TSS firmware signing monitor + direct official Apple CDN `.ipsw` links + device model lookup. |
| **IPSW.dev** | [ipsw.dev](https://ipsw.dev/) | Beta & RC firmware download tracker alongside official release builds. |
| **DelayOTA Calendar (`dhinakg`)** | [dhinakg.github.io/delayed-otas.html](https://dhinakg.github.io/delayed-otas.html) | Live countdown of every active 90-day supervised DelayOTA firmware upgrade window. |
| **LukeZGD Downgrade & Dualboot Matrix** | [GitHub Gist](https://gist.github.com/LukeZGD/9d781f1b03a69fa46869384a9407a41a) | Continuously updated per-device downgrade, dualboot, and blob capability truth table across every iOS device ever released. |
| **SideStore Official Docs** | [docs.sidestore.io](https://docs.sidestore.io/) | Official documentation for SideStore, pairing files, Anisette servers, LocalDevVPN, and iOS 26 TXM JIT compatibility. |
| **LiveContainer Docs** | [livecontainer.github.io](https://livecontainer.github.io/) | Official guides for `LiveContainer+SideStore`, `LiveContainer2`, tweak injection, and JIT configuration. |
| **Theos Developer Docs** | [theos.dev](https://theos.dev/) | Official handbook for writing iOS tweaks in Logos / Objective-C and Swift (`Orion`). |

---

## 2. Active Reddit Communities

| Subreddit | Link | Focus & Culture |
|---|---|---|
| **r/jailbreak** | [reddit.com/r/jailbreak](https://www.reddit.com/r/jailbreak/) | Primary hub for modern iOS jailbreak releases, exploit disclosures, tweak releases, and compatibility updates (strictly piracy-free). |
| **r/sideloaded** | [reddit.com/r/sideloaded](https://www.reddit.com/r/sideloaded/) | Largest community for SideStore, LiveContainer, AltStore, Feather, TrollStore, paid certificate discussions, IPA building, and iOS 17–26 sideloading. |
| **r/LegacyJailbreak** | [reddit.com/r/LegacyJailbreak](https://www.reddit.com/r/LegacyJailbreak/) | Dedicated community for vintage Apple devices (`iPhone OS 1` → `iOS 12`), Legacy iOS Kit, Carbon, EverPwnage, TubeRepair, Veteris, and CoolBooter. |
| **r/EmulationOniOS** | [reddit.com/r/EmulationOniOS](https://www.reddit.com/r/EmulationOniOS/) | Dedicated to Delta, RetroArch, PPSSPP, DolphiniOS, MeloNX, Manic EMU, UTM, and StikDebug iOS 26 TXM JIT testing. |
| **r/iOSThemes** | [reddit.com/r/iOSThemes](https://www.reddit.com/r/iOSThemes/) | Home Screen & Lock Screen setups using SnowBoard, Atria, Designer, Nugget, and Shortcuts theming. |
| **r/TweakBounty** | [reddit.com/r/TweakBounty](https://www.reddit.com/r/TweakBounty/) | Request custom iOS tweaks and pool bounties to pay real jailbreak developers to build them. |
| **r/jailbreakdevelopers** | [reddit.com/r/jailbreakdevelopers](https://www.reddit.com/r/jailbreakdevelopers/) | Technical Q&A for Theos, Logos, ElleKit, reverse engineering, private headers, and rootless/RootHide porting. |
| **r/AltStore & r/SideStore** | [r/AltStore](https://www.reddit.com/r/AltStore/) · [r/SideStore](https://www.reddit.com/r/SideStore/) | Dedicated troubleshooting and source-sharing hubs for AltStore and SideStore. |

---

## 3. Official Discord & Community Support Hubs

Real-time troubleshooting happens primarily on Discord. Always join via the **official project links** below (never random invite links from YouTube comments):

- **r/Jailbreak Official Discord** — Linked from the [ios.cfw.guide](https://ios.cfw.guide/) homepage & r/jailbreak sidebar; dedicated `#genius-bar` live support channels.
- **SideStore & LiveContainer Discord** — Linked from [docs.sidestore.io](https://docs.sidestore.io/) & [LiveContainer](https://github.com/LiveContainer/LiveContainer); live help for pairing files, LocalDevVPN, and iOS 26 JIT.
- **palera1n Discord** — Linked from [palera1n/palera1n](https://github.com/palera1n/palera1n); DFU, USB-A cable, and `checkm8` troubleshooting.
- **Sileo / Procursus / Odyssey Discord** — Linked from [Sileo/Sileo](https://github.com/Sileo/Sileo); package manager and bootstrap developer discussions.
- **Cowabunga / Nugget Discord (`LeminLimez`)** — Linked from [leminlimez/Nugget](https://github.com/leminlimez/Nugget); SparseRestore, BookRestore, MobileGestalt, and `.tendies` lockscreen community.
- **r/LegacyJailbreak Discord** — Linked from [r/LegacyJailbreak](https://www.reddit.com/r/LegacyJailbreak/); vintage iPhone/iPad restoration, `turdus merula`, and archival preservation.

---

## 4. Essential Companion Guides & Repo Curations

| Repository / Project | Link | What It Adds |
|---|---|---|
| **iPhone 6s & iPhone 7 Jailbreak Guide (`ish4ra`)** | [ish4ra/iphone-6s-7-jailbreak-guide](https://github.com/ish4ra/iphone-6s-7-jailbreak-guide) | Focused, tested handbook specifically for A9/A10 devices on `iOS 15.0–15.8.8` with Dopamine, TrollStore, palera1n, and curated tweaks. |
| **SideStore Default Trusted Sources** | [SideStore/default-sources](https://github.com/SideStore/default-sources) | Canonical audited JSON registry of official AltStore/SideStore app sources. |
| **iOS 26 Sideloading & JIT Complete Walkthrough** | [CelloSerenity/iOS-26-Sideloading-and-JIT-Complete-Walkthrough](https://github.com/CelloSerenity/iOS-26-Sideloading-and-JIT-Complete-Walkthrough) | Dedicated community step-by-step walkthrough for SideStore + LiveContainer + StikDebug on iOS 26. |
| **Apple Open Source (`apple-oss-distributions`)** | [github.com/apple-oss-distributions](https://github.com/apple-oss-distributions) | Official source releases for XNU, `dyld`, `libsystem`, WebKit, and Darwin components. |

---

## 5. Classic Jailbreak YouTube & Media Era Archive (Nostalgia Hall of Fame)

A huge part of iOS jailbreak history lived on YouTube and independent Apple blogs — introducing millions of teenagers and power users to Cydia, WinterBoard, Cylinder, SHSH blobs, and beta leaks:

| Creator / Publication | Peak Era | Iconic Contribution |
|---|---|---|
| **EverythingApplePro (Filip Koroy)** | 2011 – 2021 | The inspiration behind this archive's tribute name — legendary "Top 100 Cydia Tweaks," iOS beta breakdowns, jailbreak walkthroughs, drop tests, and Apple hardware leak coverage that defined a whole generation of iOS enthusiasts. |
| **iDownloadBlog (iDB — Jeff Benjamin & Anthony Bouchard)** | 2008 – Present | Longest-running independent jailbreak & tweak journalism site; consistently publishes detailed, accurate release coverage of Dopamine, TrollStore, palera1n, Nugget, and rootless tweaks. |
| **GeoSn0w (iDevice Central)** | 2017 – Present | Developer & security educator breaking down kernel exploits, CoreTrust, PPL/SPTM, and real vs. fake jailbreak scams in plain English. |
| **iTwe4kz** | 2011 – 2019 | Iconic classic Cydia tweak showcases, setups, and theming tours during the iOS 6–12 golden age. |
| **Brandon Butch** | 2016 – Present | Thorough iOS release deep-dives, battery/performance benchmarks, and jailbreak/sideloading tutorials. |
| **Saunders Tech / AppleTechSpot / DinoZambas2** | 2012 – 2023 | Classic step-by-step jailbreak tutorials, downgrade walkthroughs, and tweak spotlights. |
| **MODmyi & Redmond Pie (Classic Era)** | 2008 – 2017 | Foundational early news hubs & forums that archived the iPhone OS 2 through iOS 10 jailbreak community. |

---

<div align="center">

[Home](../README.md) · [← 12 Legacy iOS Survival](12-LEGACY-IOS-SURVIVAL-GUIDE.md) · [Next: 14 Ad-Blocking, Privacy & Networking →](14-ADBLOCKING-PRIVACY-AND-NETWORKING.md)

</div>
