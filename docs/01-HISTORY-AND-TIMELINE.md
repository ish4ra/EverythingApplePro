<div align="center">

[Home](../README.md) · **01 History & Timeline** · [02 Compatibility →](02-COMPATIBILITY-MATRIX.md) · [Glossary](../GLOSSARY.md)

</div>

# Chapter 01 — Complete History & Timeline of iOS Jailbreaking (2007–2026)

From the first raw root shell on **iPhone OS 1.0** eleven days after the original iPhone shipped in 2007 to **Dopamine 3** achieving the first non-bootrom current-generation jailbreak in five years on **iOS 26.0.1**, this chapter documents the complete 20-year history of jailbreak tools, legendary developers, carrier unlocks, legal milestones, architectural revolutions, and Apple's escalating security arms race.

---

## Table of Contents

- [The 5 Eras of iOS Jailbreaking](#the-5-eras-of-ios-jailbreaking)
- [Era 1: Wild West, Baseband Unlocks & BootROM Golden Age (2007–2011)](#era-1-wild-west-baseband-unlocks--bootrom-golden-age-20072011)
- [Era 2: The Untethered Mainstream Peak (2012–2016)](#era-2-the-untethered-mainstream-peak-20122016)
- [Era 3: Semi-Untethered Shift & the checkm8 Shockwave (2016–2021)](#era-3-semi-untethered-shift--the-checkm8-shockwave-20162021)
- [Era 4: SSV, Rootless, CoreTrust & TrollStore Revolution (2022–2025)](#era-4-ssv-rootless-coretrust--trollstore-revolution-20222025)
- [Era 5: iOS 18–26, Dopamine 3, BookRestore & Legacy Renaissance (2025–2026)](#era-5-ios-1826-dopamine-3-bookrestore--legacy-renaissance-20252026)
- [Legendary Developers & Teams Hall of Fame](#legendary-developers--teams-hall-of-fame)
- [Pivotal Cultural, Hardware & Legal Milestones](#pivotal-cultural-hardware--legal-milestones)
- [Jailbreak Architecture Evolution](#jailbreak-architecture-evolution)
- [Apple's Security Arms Race (2007–2026)](#apples-security-arms-race-20072026)

---

## The 5 Eras of iOS Jailbreaking

```mermaid
timeline
    title 20 Years of iOS Jailbreaking (2007–2026)
    2007–2011 : BootROM Golden Age
              : AppTapp, JailbreakMe 1/2/3, ZiPhone, PwnageTool, redsn0w, blackra1n, limera1n, greenpois0n, sn0wbreeze
    2012–2016 : Untethered Mainstream Peak
              : Absinthe, evasi0n, p0sixspwn, evasi0n7, Pangu 7/8/9, TaiG, PPJailbreak
    2016–2021 : Semi-Untethered & checkm8 Era
              : Yalu, Meridian, Electra, unc0ver, Chimera, checkra1n, Odyssey, Taurine, Fugu14
    2022–2025 : Rootless, CoreTrust & Semi-JB Era
              : TrollStore 1/2, palera1n, Fugu15, XinaA15, Dopamine 1–2, Serotonin, NathanLR, Nugget
    2025–2026 : Modern Revival & Legacy Renaissance
              : turdus merula, EverPwnage, Carbon, BookRestore, Dopamine 3 (iOS 15–26.0.1)
```

---

## Era 1: Wild West, Baseband Unlocks & BootROM Golden Age (2007–2011)

Before Apple launched the App Store in July 2008 (iPhone OS 2.0), the original iPhone shipped with no third-party apps, no copy-and-paste, no MMS, no Home Screen wallpaper, no video recording, and strict AT&T carrier locking. Jailbreaking and unlocking were how users turned the iPhone into a real pocket computer.

| Year | Tool | Creator / Team | Firmware | Type | Historical Significance |
|---|---|---|---|---|---|
| **2007** | **iPhoneDevTeam CLI / AppTapp** | iPhone Dev-Team & Nullriver | iPhone OS `1.0–1.0.2` | Untethered | Released July 10, 2007 (11 days after iPhone launch). Introduced **Installer.app**, the very first iOS third-party app store. |
| **2007** | **iBrickr & iNdependence** | Nate True / iNdependence Team | iPhone OS `1.0–1.1.2` | Untethered | Early Windows and macOS GUI utilities for jailbreaking, activation bypassing, and installing ringtones/themes. |
| **2007** | **JailbreakMe 1.0 (AppSnapp)** | iPhone Dev-Team / `n1ck` / `toc2rta` | iPhone OS `1.1.1` | Untethered | First browser-based Safari TIFF exploit jailbreak — visit a URL, tap a button, get root access. |
| **2008** | **ZiPhone** | Zibri | iPhone OS `1.1.3–1.1.4` | Untethered | One-click GUI jailbreak, hacktivation, and baseband unlock tool for iPhone 2G; massively popular despite developer drama over exploit attribution. |
| **2008** | **Cydia** | Jay Freeman (**saurik**) | iPhone OS `1.1+` | Package Manager | Ported Debian `APT`/`dpkg` (`Telesphoreo`) and `MobileSubstrate` to iOS, replacing Installer.app and defining jailbreaking for over a decade. |
| **2008** | **PwnageTool, WinPwn & QuickPwn** | iPhone Dev-Team & cmw | iPhone OS `2.0–4.x` | Untethered | Exploited BootROM (`24Kpwn` / `Pwnage`) to flash custom pre-jailbroken IPSWs while preserving unlockable basebands. |
| **2009** | **redsn0w** | iPhone Dev-Team (MuscleNerd, planetbeing, et al.) | iPhone OS `3.0` → iOS `6.1.6` | Untethered / Tethered | The cross-platform Swiss-army knife of classic jailbreaking — stayed relevant across six straight major iOS generations. |
| **2009** | **purplera1n & blackra1n** | George Hotz (**geohot**) | iPhone OS `3.0–3.1.2` | Untethered / Tethered | 30-second one-click "make it ra1n" jailbreaks (paired with `blacksn0w` unlock) that launched the `*ra1n` naming lineage. |
| **2010** | **Spirit** | Nicholas Allegra (**comex**) | iPhone OS `3.1.2–3.1.3`, `3.2` | Untethered | First userland untethered jailbreak for the original iPad and new-bootrom iPhone 3GS (bypassing Apple's patched 3GS BootROM). |
| **2010** | **JailbreakMe 2.0 (Star)** | **comex** | iOS `3.1.2–4.0.1` | Untethered | Iconic "Slide to Jailbreak" inside Mobile Safari via a FreeType PDF font vulnerability; users famously jailbroke demo iPhones inside Apple Stores. |
| **2010** | **limera1n** | George Hotz (**geohot**) | iOS `4.0–4.1` (A4 BootROM) | BootROM Untethered | Unpatchable A4 BootROM exploit released days before Chronic Dev's `SHAtter` — powered years of iPhone 4, iPod touch 4, and iPad 1 jailbreaks and tethered downgrades. |
| **2010–2011** | **greenpois0n** | Chronic Dev-Team (p0sixninja, pod2g, et al.) | iOS `4.1–4.2.1` | Untethered | Sleek cross-platform untether built atop `limera1n` with the iconic skull-apple boot animation. |
| **2010–2013** | **sn0wbreeze** | **iH8sn0w** | iOS `3.1.3–6.1.3` | Untethered / Tethered | Beloved Windows counterpart to `PwnageTool` for building custom IPSWs with baseband preservation and hacktivation. |
| **2011** | **JailbreakMe 3.0 (Saffron)** | **comex** | iOS `4.3–4.3.3` | Untethered | First public jailbreak for the dual-core **A5 iPad 2** via Safari PDF — Apple hired comex as an intern shortly afterward. |

---

## Era 2: The Untethered Mainstream Peak (2012–2016)

This was jailbreaking's cultural zenith. Tens of millions of everyday iPhone owners jailbroke their phones on release day, Cydia Store supported full-time indie tweak developers, YouTube channels like **EverythingApplePro** reviewed hundreds of tweaks monthly, and Chinese security teams stepped up as Western dev teams retired into corporate security careers.

| Year | Tool | Creator / Team | Firmware | Type | Historical Significance |
|---|---|---|---|---|---|
| **2012** | **Absinthe & Absinthe 2.0** | Chronic Dev-Team, iPhone Dev-Team & **pod2g** | iOS `5.0–5.1.1` | Untethered | Brought untethered jailbreaking to the A5 **iPhone 4s** and iPad 2/3 using pod2g's `Corona` and `Rocky Racoon` untethers. |
| **2013** | **evasi0n** | **evad3rs** (pod2g, planetbeing, pimskeks, MuscleNerd) | iOS `6.0–6.1.2` | Untethered | Fastest-adopted jailbreak in history: **7+ million devices jailbroken in the first 4 days**. |
| **2013–2014** | **p0sixspwn** | iH8sn0w, winocm, SquiffyPwn | iOS `6.1.3–6.1.6` | Untethered | Closed out Apple's classic skeuomorphic iOS 6 era with a rock-solid full untether. |
| **2013** | **evasi0n7** | **evad3rs** | iOS `7.0–7.0.6` | Untethered | Surprise December 2013 release for flat-UI iOS 7 and the first **64-bit A7 iPhone 5s** (briefly sparked controversy over a bundled Chinese TaiG store before quick removal). |
| **2014** | **Pangu (iOS 7)** | **Pangu Team** | iOS `7.1–7.1.2` | Untethered | Shocked the scene by arriving from a previously unknown Chinese security team using a date-rollback enterprise cert trick and Stefan Esser's (`i0n1c`) info leak. |
| **2014** | **Pangu8** | **Pangu Team** | iOS `8.0–8.1` | Untethered | First jailbreak for the large-screen iPhone 6 & 6 Plus. |
| **2014–2015** | **TaiG** | **TaiG Team** | iOS `8.0–8.4` | Untethered | Ultra-clean, fast Windows tool (with PPJailbreak macOS port) covering almost the entire iOS 8 cycle. |
| **2015–2016** | **Pangu9** | **Pangu Team** | iOS `9.0–9.1` | Untethered | **Last classic all-device untethered jailbreak** for modern 64-bit iOS (until Fugu14's brief revival on iOS 14.3–14.5.1). Apple introduced **KPP (Kernel Patch Protection)** in iOS 9. |
| **2016** | **Pangu / PPJailbreak (9.2–9.3.3)** | **Pangu Team** | iOS `9.2–9.3.3` (64-bit) | Semi-Untethered | **Historic inflection point:** Introduced the modern **semi-untethered app** paradigm and made **Cydia Impactor** a household name. |

---

## Era 3: Semi-Untethered Shift & the checkm8 Shockwave (2016–2021)

With Apple rolling out **KTRR (A10)**, **PAC (A12)**, and **PPL**, persistent untethers disappeared into million-dollar bug bounty markets. Semi-untethered IPA apps became the norm — until September 2019 shook the entire mobile security world.

| Year | Tool | Creator / Team | Firmware | Type | Historical Significance |
|---|---|---|---|---|---|
| **2016–2017** | **Yalu (`mach_portal` / `yalu102` / `extra_recipe`)** | Luca Todesco (**qwertyoruiop**) | iOS `10.0–10.2` (64-bit) | Semi-Untethered | Iconic developer-led semi-untethered era; sparked weekly Cydia Impactor re-signing rituals. |
| **2017–2018** | **Home Depot, Phoenix, EtasonJB, h3lix, doubleH3lix, Saïgon, g0blin, Meridian, TotallyNotSpyware** | tihmstar, Siguza, PsychoTea, Jake James, Sticktron, et al. | iOS `8.4.1–10.3.4` | Untethered / Semi-Untethered | Covered the tail end of 32-bit and early 64-bit iOS 9–10. **Meridian** pioneered **Substitute** on KTRR A10 devices; **TotallyNotSpyware** revived Safari WebKit jailbreaking on 64-bit iOS 10. |
| **2018** | **Electra & Electra1131** | **CoolStar** & Electra Team | iOS `11.0–11.4.1` | Semi-Untethered | First mainstream iOS 11 jailbreak leveraging Google Project Zero's Ian Beer exploits (`async_wake`, `empty_list`, `multipath`); pioneered modern non-saurik bootstraps. |
| **2018–2021** | **unc0ver** | **pwn20wnd**, Sam Bingner & unc0ver Team | iOS `11.0–14.8` | Semi-Untethered | Multi-year juggernaut supporting four major iOS releases (including A12–A14) with Cydia + Substitute + APFS RootFS Restore. |
| **2019** | **Chimera** | Electra Team (**CoolStar**) | iOS `12.0–12.5.7` | Semi-Untethered | Debuted **Sileo**, the fast native Swift package manager that eventually succeeded Cydia. |
| **2019** | **checkra1n** | **axi0mX**, qwertyoruiop, Siguza, et al. | iOS `12.0–14.8.1` (A5–A11) | Semi-Tethered (BootROM) | Built on **`checkm8`** — the unpatchable USB BootROM use-after-free covering **every iPhone from 4s through iPhone X**. Spawned `odysseyra1n` and a new generation of hardware research. |
| **2020** | **Odyssey** | Odyssey Team (**CoolStar**) | iOS `13.0–13.7` | Semi-Untethered | Introduced the **Procursus** open-source bootstrap + **libhooker** + **Sileo** modern architecture. |
| **2021** | **Taurine** | Odyssey Team | iOS `14.0–14.8.1` | Semi-Untethered | Polished iOS 14 Procursus + libhooker + Sileo jailbreak; still the #1 recommendation for iOS 14 devices. |
| **2021** | **Fugu14** | **Linus Henze** | iOS `14.3–14.5.1` (arm64e) | Untethered | Open-source untether exploit integrated into unc0ver — the first modern arm64e untether since iOS 9.1. |

---

## Era 4: SSV, Rootless, CoreTrust & TrollStore Revolution (2022–2025)

In **iOS 15**, Apple cryptographically sealed the `/` root filesystem with **Signed System Volume (SSV)**. Modifying `/` directly triggered an instant boot panic. The community adapted by reinventing jailbreaking around **Rootless (`/var/jb`)**, **ElleKit**, **CoreTrust permanent signing**, and **jailed customization exploits**.

| Year | Tool | Creator / Team | Firmware | Type | Historical Significance |
|---|---|---|---|---|---|
| **2022** | **TrollStore & TrollStore 2** | **opa334** (CoreTrust bugs by Linus Henze / Alfie / Google TAG) | iOS `14.0–16.6.1`, `16.7 RC`, `17.0` | Permanent Sideloader | Exploited two **CoreTrust** bugs (`CVE-2022-26766` & `CVE-2023-41991`) to allow permanently signed `.ipa` apps with arbitrary entitlements and root helpers — **the biggest quality-of-life leap since Cydia**. |
| **2022** | **palera1n** | Nebula, Mineek, Nick Chan, et al. | iOS/iPadOS/tvOS `15.0+`, bridgeOS `5.0+` (A8–A11, T2) | Semi-Tethered (BootROM) | Carried `checkm8` into iOS 15–18+ with Rootless (default) and FakeFS/BindFS rootful modes. |
| **2022** | **Fugu15** | **Linus Henze** | iOS `15.0–15.4.1` (arm64e) | Developer Rootless JB | Open-source PPL bypass + PAC bypass + kernel exploit chain that directly birthed Dopamine. |
| **2022** | **XinaA15** | xina520 | iOS `15.0–15.1.1` (A12+) | Semi-Untethered | Early transitional iOS 15 jailbreak using bind-mounts to bridge legacy rootful tweaks before rootless matured. |
| **2023–2024** | **Dopamine 1.x & 2.x** | **opa334** | iOS `15.0–16.6.1` (chip-dependent) | Rootless Semi-Untethered | Set the gold standard for modern open-source rootless jailbreaking with **Procursus**, **ElleKit**, and **Sileo/Zebra**. |
| **2023–2024** | **Cowabunga, PureKFD, Nugget, misakaX** | LeminLimez, Lrdsnow, straight-tamago, JJTech | iOS `14.0–18.1.1` | Jailed Customization | Exploited **MacDirtyCow**, **KFD**, and **SparseRestore** to bring MobileGestalt unlocks and theming to unjailbroken iPhones. |
| **2024** | **Serotonin & NathanLR** | Mineek / Nathan (`verygenericname`) | iOS `16.0–16.7 RC`, `17.0` | Semi-Jailbreak | Combined CoreTrust with KFD / userland PAC to inject tweaks into SpringBoard & apps without a full PPL bypass. |

---

## Era 5: iOS 18–26, Dopamine 3, BookRestore & Legacy Renaissance (2025–2026)

Apple jumped numbering directly to **iOS 26** (introducing the Liquid Glass / Solarium UI overhaul) while fortifying A15+/M2+ chips with **SPTM** and **TXM**. Yet 2025–2026 delivered one of the most exciting comebacks in jailbreak and legacy history:

| Year | Tool | Creator / Team | Firmware | Type | Historical Significance |
|---|---|---|---|---|---|
| **2025–2026** | **turdus merula** (`sep.lol`) | **kok3shidoll & Mineek** | Any iOS (**A9–A10X**) | SEP Exploit Downgrader | Free **SEP exploit** allowing untethered (with blobs) or tethered (blobless) downgrades to **any iOS version ever released** on iPhone 6s, SE 1, 7, and A9/A10 iPads. |
| **2025–2026** | **EverPwnage, Carbon & iocaste** | **LukeZGD**, staturnzz, kok3shidoll | iOS `7.0–9.3.6` (32-bit) | Untethered / WebKit JB | **Carbon** (`carbon.sep.lol`) brought back zero-PC Safari jailbreaking for all 32-bit iOS 8–9.3.6 devices, pairable with **`iocaste`** untether; **EverPwnage** unified 32-bit iOS 7–9 untethers. |
| **2025–2026** | **SideStore + LiveContainer + LocalDevVPN + StikDebug** | Community Sideloading Ecosystem | iOS `17.4–26+` (All Chips) | On-Device Sideload + JIT | Eliminated the 3-app free Apple ID cap, eliminated PC refreshes (`LocalDevVPN` replacing `StosVPN`), and brought TXM-aware on-device JIT to iOS 26 emulators. |
| **2025–2026** | **Nugget (BookRestore) & misaka26** | **LeminLimez** / **straight-tamago** | iOS `16.0–26.1` (`26.2b1`) | Jailed Customization | **BookRestore** unlocked MobileGestalt & iOS 26 Feature Flags (including disabling Liquid Glass / Solarium fallback and Dynamic Island tweaks) through iOS 26.1. |
| **Aug–Nov 2026** | **Dopamine 3.x** (latest `3.0.13`) & **Dopamine-roothide** | **opa334** / RootHide Team | `15.0–17.3.1` (arm64e), `15.0–18.7.1` & **`26.0–26.0.1`** (A12/A13), `15.0–18.7.1` (arm64) | Rootless / RootHide Semi-Untethered | **First non-bootrom current-generation iOS jailbreak since iOS 14** — bringing full rootless jailbreaking to iOS 17.3.1 on modern arm64e chips and all the way up to **iOS 26.0.1** on A12/A13! |

---

## Legendary Developers & Teams Hall of Fame

| Name / Team | Era | Signature Contributions |
|---|---|---|
| **Jay Freeman (`saurik`)** | 2008–2019 | Created **Cydia**, **Cydia Substrate**, **Cydia Impactor**, **Cycript**, `ldid`, and the original `Telesphoreo` bootstrap. |
| **George Hotz (`geohot`)** | 2007–2010 | First hardware iPhone SIM unlock (age 17), `purplera1n`, `blackra1n`, `blacksn0w`, and the legendary **`limera1n`** A4 BootROM exploit. |
| **Nicholas Allegra (`comex`)** | 2010–2018 | Created `Spirit`, **`JailbreakMe 2.0 (Star)`**, **`JailbreakMe 3.0 (Saffron)`**, and **`Substitute`**. |
| **iPhone Dev-Team & Chronic Dev-Team** | 2007–2013 | Built `PwnageTool`, `redsn0w`, `ultrasn0w`, `greenpois0n`, `Absinthe`, and later formed **evad3rs** (`evasi0n` / `evasi0n7`). |
| **Ryan Petrich (`rpetrich`)** | 2009–2020 | Created **`Activator`**, `Flipswitch`, `RocketBootstrap`, `DisplayOut`, and dozens of foundational open-source tweak libraries. |
| **iH8sn0w** | 2010–2014 | Built `sn0wbreeze`, `iFaith`, `p0sixspwn`, and famously held a private A5 iBoot exploit for years. |
| **Luca Todesco (`qwertyoruiop`)** | 2016–2021 | Created `Yalu`, co-developed **`checkra1n`**, and published landmark iOS kernel research. |
| **Ian Beer (Google Project Zero)** | 2017–2022 | Disclosed clean, documented iOS kernel exploits (`async_wake`, `empty_list`, `voucher_swap`, `tfp0`) that powered Electra, unc0ver, and Chimera. |
| **`axi0mX` & `Siguza`** | 2019–Present | `axi0mX` discovered & released **`checkm8`** (A5–A11 BootROM exploit); `Siguza` co-built `checkra1n`, `Phoenix`, and deep ARM64/SEP research. |
| **Linus Henze** | 2021–2023 | Created **`Fugu14`** (untether), **`Fugu15`** (PPL bypass), and discovered the first **CoreTrust** bug that birthed TrollStore. |
| **CoolStar & Odyssey Team** | 2018–2023 | Built `Electra`, `Chimera`, `Odyssey`, **`Taurine`**, **`Sileo`**, `libhooker`, and co-launched **`Procursus`**. |
| **`pwn20wnd` & Sam Bingner** | 2018–2021 | Built **`unc0ver`** and maintained modern Cydia/Elucubratus through iOS 14.8. |
| **Lars Fröder (`opa334`)** | 2018–Present | Built **`Dopamine 1/2/3`**, **`TrollStore 1/2`**, **`Choicy`**, **`Crane`**, **`Safari Plus`**, and **`CCSupport`** — the defining architect of the modern rootless era. |
| **Evelyn (`tealbathingsuit`)** | 2023–Present | Created **`ElleKit`**, the open-source hooking library powering virtually every modern iOS 15–26 jailbreak. |
| **`LukeZGD`, `kok3shidoll` & `Mineek`** | 2020–Present | Spearheaded **`Legacy iOS Kit`**, **`EverPwnage`**, **`turdus merula` (`sep.lol`)**, **`palera1n`**, and **`Serotonin`**. |
| **Riley Testut & SideStore / LiveContainer / StikDebug Devs** | 2019–Present | Built **`AltStore`**, **`Delta`**, **`SideStore`**, **`LiveContainer`**, **`StikDebug`**, and **`Feather`** — defining modern jailed sideloading. |
| **`LeminLimez` & `straight-tamago`** | 2023–Present | Created **`Cowabunga`**, **`Nugget`**, and **`misaka26`**, pioneering no-jailbreak iOS customization. |

---

## Pivotal Cultural, Hardware & Legal Milestones

- **Carrier Baseband Unlocks (2007–2012):** Before factory-unlocked iPhones were common, `yellowsn0w` (iPhone 3G), `ultrasn0w` (3G/3GS/iPhone 4 `01.59.00`), `blacksn0w`, `SAM` ticket spoofing, and **Gevey SIM** interposers were just as big a reason to jailbreak as tweaks.
- **2010 US DMCA Exemption (EFF Victory):** On July 26, 2010, the U.S. Library of Congress officially ruled that **jailbreaking a smartphone to run legally obtained third-party software is legal under the DMCA**, renewed periodically ever since.
- **TinyUmbrella & Saurik's TSS Archive (2009–2014):** Semaphore's **TinyUmbrella** and Cydia's automatic "Make my life easier" SHSH server taught millions of users how to save SHSH blobs long before `blobsaver` existed.
- **Cydia Store Shutdown (December 2018):** Saurik permanently closed Cydia Store purchases after a PayPal token vulnerability and rising maintenance costs — catalyzing the shift to modern storefronts (**Packix**, **Dynastic**, and today's **Havoc** & **Chariz**).
- **EU Digital Markets Act (DMA, 2024–2026):** Forced Apple to introduce **Alternative App Marketplaces** (such as **AltStore PAL** and Epic Games Store) and browser-engine competition inside the European Union — while simultaneously pushing Apple to allow official retro game emulators (`Delta`, `RetroArch`, `PPSSPP`) onto the global App Store for the first time in 16 years!

---

## Jailbreak Architecture Evolution

| Type | Reboot Behavior | Computer Needed? | Classic / Modern Examples |
|---|---|---|---|
| **Untethered** | Boots directly into jailbroken state automatically | Only during initial install | `JailbreakMe`, `redsn0w`, `evasi0n`, `Pangu 7/8/9`, `TaiG`, `Fugu14`, `EverPwnage`, `Carbon + iocaste` |
| **Semi-Untethered** | Boots into stock iOS; tap an app on-device to re-jailbreak | Only to sideload app (never with TrollStore) | `Pangu 9.3.3`, `Yalu`, `unc0ver`, `Odyssey`, `Taurine`, `Dopamine 1/2/3` |
| **Semi-Tethered** | Boots into stock iOS; connect to PC/Mac to re-jailbreak | Yes, after every reboot | `checkra1n`, `palera1n` |
| **Tethered** | **Cannot boot at all** without a PC | Yes, on every boot | Classic `redsn0w` / `sn0wbreeze` tethered modes, `ra1nsn0w` |
| **Semi-Jailbreak** | Boots stock; injects tweaks into SpringBoard & apps only (no full daemon injection) | Only for initial install (via TrollStore) | `Serotonin`, `NathanLR` |

### Rootful vs. Rootless vs. RootHide

| Model | Prefix Path | Touches Sealed `/`? | Strengths | Tradeoffs |
|---|---|---|---|---|
| **Rootful** | `/` (`/Library/MobileSubstrate/...`) | Yes (or FakeFS copy on iOS 15+) | Full legacy tweak support (`≤ iOS 14`) | Breaks SSV on iOS 15+, consumes 5–10 GB with FakeFS, trivial to detect |
| **Rootless** | `/var/jb` | **No** (SSV remains untouched) | Fast, clean, safe, standard for all iOS 15–26 tweaks | Pre-2022 rootful `.deb`s need recompiling or `Derootifier` |
| **RootHide** | `/var/containers/Bundle/Application/.jbroot-<random>` | **No** (SSV remains untouched) | Superior jailbreak-detection stealth (randomized prefix) | Tweaks must be built or patched via RootHide Patcher |

---

## Apple's Security Arms Race (2007–2026)

| Mitigation | Introduced | Scope | What It Protects | How the Community Adapted |
|---|---|---|---|---|
| **Code Signing & ASLR** | iOS 2.0 / 4.3 | All | Blocks unsigned binaries & fixed memory offsets | Kernel info leaks + `AMFI` / trustcache patching |
| **KPP (Kernel Patch Protection)** | iOS 9 | A7–A9 (`arm64`) | Detects runtime modification of executable kernel text | KPP bypasses, then KPP-less jailbreaks (`Meridian`, `Electra`) |
| **KTRR (Kernel Text Readonly Region)** | iOS 10 | A10+ | Hardware memory-controller lock on kernel text | Pure data-only kernel attacks without modifying kernel code |
| **PAC (Pointer Authentication Codes)** | iOS 12 | A12+ (`arm64e`) | Cryptographically signs pointers against ROP/JOP | Dedicated PAC signing gadgets & bypasses |
| **PPL (Page Protection Layer)** | iOS 12–16 | A12–A14+ | Isolates page tables & trustcache from normal kernel R/W | PPL bypasses (`Fugu14/15`, `Dopamine`) or CoreTrust semi-JBs |
| **SSV (Signed System Volume)** | iOS 15 | All | Cryptographic Merkle-tree seal on `/` filesystem | Universal migration to **Rootless (`/var/jb`)** |
| **Cryptex1** | iOS 16 | A12+ | Cryptographically binds Safari/WebKit/dyld tickets | Blocked traditional `futurerestore` SHSH2 downgrades on A12+ |
| **SPTM & TXM** | iOS 17–26 | A15 / M2+ | Hardware monitor replacing PPL + strict JIT memory policies | **Dopamine 3** (`≤ 17.3.1` SPTM, `≤ 26.0.1` A12/A13); **StikDebug** TXM JIT scripts |

---

<div align="center">

[Home](../README.md) · [Next: 02 Compatibility Matrix →](02-COMPATIBILITY-MATRIX.md)

</div>
