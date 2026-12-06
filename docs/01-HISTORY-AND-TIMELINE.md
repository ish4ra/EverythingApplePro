<div align="center">

[🏠 Home](../README.md) · [Next: 📱 Compatibility Matrix →](02-COMPATIBILITY-MATRIX.md) · [📖 Glossary](../GLOSSARY.md)

</div>

# 📜 Chapter 01 — Complete History & Timeline of iOS Jailbreaking (2007–2026)

From the first raw shell access on **iPhone OS 1.0** in July 2007 to **Dopamine 3** breaking the five-year drought on **iOS 26.0.1**, this chapter chronicles nearly two decades of jailbreak tools, legendary teams, architectural revolutions, and Apple's escalating security arms race.

---

## 🧭 Table of Contents

- [The 5 Eras of iOS Jailbreaking](#the-5-eras-of-ios-jailbreaking)
- [Era 1: The Wild West & BootROM Golden Age (2007–2011)](#era-1-the-wild-west--bootrom-golden-age-20072011)
- [Era 2: The Untethered Mainstream Peak (2012–2016)](#era-2-the-untethered-mainstream-peak-20122016)
- [Era 3: The Semi-Untethered Transition & checkm8 Shockwave (2016–2021)](#era-3-the-semi-untethered-transition--checkm8-shockwave-20162021)
- [Era 4: SSV, Rootless, CoreTrust & TrollStore Revolution (2022–2025)](#era-4-ssv-rootless-coretrust--trollstore-revolution-20222025)
- [Era 5: iOS 18–26, Dopamine 3, BookRestore & Modern Legacy Renaissance (2025–2026)](#era-5-ios-1826-dopamine-3-bookrestore--modern-legacy-renaissance-20252026)
- [Jailbreak Architecture Evolution](#jailbreak-architecture-evolution)
- [Apple's Security Arms Race (2007–2026)](#apples-security-arms-race-20072026)

---

## The 5 Eras of iOS Jailbreaking

```mermaid
timeline
    title Evolution of iOS Jailbreaking (2007–2026)
    2007–2011 : Wild West & BootROM Golden Age
              : JailbreakMe 1/2/3, ZiPhone, PwnageTool, redsn0w, blackra1n, limera1n, greenpois0n, sn0wbreeze
    2012–2016 : Untethered Mainstream Peak
              : Absinthe, evasi0n / evasi0n7, Pangu 7/8/9, TaiG, PPJailbreak
    2016–2021 : Semi-Untethered & checkm8 Era
              : Yalu, Electra, unc0ver, Chimera, Odyssey, Taurine, checkra1n, Fugu14
    2022–2025 : Rootless, CoreTrust & Semi-JB Era
              : TrollStore, palera1n, XinaA15, Fugu15, Dopamine 1–2, Serotonin, NathanLR, Nugget
    2025–2026 : Modern Revival & Legacy Renaissance
              : Turdus Merula, EverPwnage, Carbon, BookRestore, Dopamine 3 (iOS 15–26.0.1)
```

---

## Era 1: The Wild West & BootROM Golden Age (2007–2011)

Before the App Store even existed (July 2008), jailbreaking was the **only** way to install third-party apps, set a Home Screen wallpaper, record video, or copy and paste text on an iPhone.

| Year | Tool | Creator / Team | iOS Versions | Type | Historical Significance |
|---|---|---|---|---|---|
| **2007** | **iPhoneDevTeam CLI / AppTapp** | iPhone Dev-Team & Nullriver | iPhone OS 1.0–1.0.2 | Untethered | First public jailbreak (July 10, 2007 — just 11 days after iPhone launch!) and **Installer.app**, the first third-party package manager. |
| **2007** | **JailbreakMe 1.0 (AppSnapp)** | iPhone Dev-Team / comex era predecessor | iPhone OS 1.1.1 | Untethered | First browser-based Safari TIFF exploit jailbreak — no PC required. |
| **2008** | **ZiPhone** | Zibri | iPhone OS 1.1.3–1.1.4 | Untethered | One-click GUI jailbreak, unlock, and activation tool; hugely popular during the original iPhone 2G era. |
| **2008** | **Cydia** | Jay Freeman (**saurik**) | iPhone OS 1.1+ | Package Manager | Replaced Installer.app with an APT/dpkg-powered ecosystem that defined jailbreaking for over a decade. |
| **2008** | **PwnageTool & QuickPwn** | iPhone Dev-Team | iPhone OS 2.0–4.x | Untethered | Introduced custom IPSW building (`PwnageTool`) using the `24Kpwn` / `Pwnage` exploit chain while preserving unlockable basebands. |
| **2009** | **redsn0w** | iPhone Dev-Team | iPhone OS 3.0–iOS 6.1.6 | Untethered / Tethered | Swiss-army knife of early jailbreaking — cross-platform Windows/macOS tool used across six major iOS generations. |
| **2009** | **purplera1n & blackra1n** | George Hotz (**geohot**) | iPhone OS 3.0–3.1.2 | Untethered / Tethered | Famous "make it ra1n" 30-second one-click jailbreaks that set the naming tradition (`*ra1n`) still echoed in `checkra1n` and `palera1n`. |
| **2010** | **Spirit** | Nicholas Allegra (**comex**) | iPhone OS 3.1.2–3.1.3 / 3.2 | Untethered | First userland untethered jailbreak for the original iPad and new-bootrom iPhone 3GS. |
| **2010** | **JailbreakMe 2.0 (Star)** | comex | iOS 3.1.2–4.0.1 | Untethered | Iconic "Slide to Jailbreak" directly inside Mobile Safari via a PDF font vulnerability; people famously jailbroke Apple Store display iPhones. |
| **2010** | **limera1n** | George Hotz (**geohot**) | iOS 4.0–4.1 (BootROM A4) | Untethered (BootROM) | Legendary unpatchable A4 BootROM exploit released days before Chronic Dev's SHAtter, powering years of iPhone 4 / iPad 1 jailbreaks and downgrades. |
| **2010–2011** | **greenpois0n** | Chronic Dev-Team (p0sixninja, pod2g, et al.) | iOS 4.1–4.2.1 | Untethered | Clean cross-platform untether built atop `limera1n`, featuring the memorable skull boot logo. |
| **2010–2013** | **sn0wbreeze** | iH8sn0w | iOS 3.1.3–6.1.3 | Untethered / Tethered | Windows counterpart to `PwnageTool` for building pre-jailbroken custom IPSWs with baseband preservation. |
| **2011** | **JailbreakMe 3.0 (Saffron)** | comex | iOS 4.3–4.3.3 | Untethered | First public jailbreak for the **A5 iPad 2** — another Safari PDF masterpiece. comex was subsequently hired by Apple as an intern! |

---

## Era 2: The Untethered Mainstream Peak (2012–2016)

This was the golden mainstream era — millions of everyday iPhone users jailbroke their phones on day one, YouTube channels like **EverythingApplePro** reviewed hundreds of Cydia tweaks every month, and Chinese security research teams took the baton from Western dev teams.

| Year | Tool | Creator / Team | iOS Versions | Type | Historical Significance |
|---|---|---|---|---|---|
| **2012** | **Absinthe & Absinthe 2.0** | Chronic Dev-Team, iPhone Dev-Team & pod2g | iOS 5.0–5.1.1 | Untethered | Brought untethered jailbreaking to the A5 **iPhone 4s** and iPad 2/3 using pod2g's Corona/Rocky Racoon exploits. |
| **2013** | **evasi0n** | evad3rs (pod2g, planetbeing, pimskeks, MuscleNerd) | iOS 6.0–6.1.2 | Untethered | Fastest-adopted jailbreak in history — **7 million+ devices jailbroken in the first 4 days**. |
| **2013–2014** | **p0sixspwn** | iH8sn0w, winocm, SquiffyPwn | iOS 6.1.3–6.1.6 | Untethered | Closed out the classic skeuomorphic iOS 6 era with a full untether. |
| **2013** | **evasi0n7** | evad3rs | iOS 7.0–7.0.6 | Untethered | Surprise December 2013 drop bringing jailbreaking to flat-UI iOS 7 and the first **64-bit A7 iPhone 5s** (sparked controversy over bundled TaiG store in China, quickly removed). |
| **2014** | **Pangu (iOS 7)** | Pangu Team | iOS 7.1–7.1.2 | Untethered | Shocked the community by arriving from an unknown Chinese security team using a date-rollback enterprise cert trick and Stefan Esser's info-leak. |
| **2014** | **Pangu8** | Pangu Team | iOS 8.0–8.1 | Untethered | First iOS 8 jailbreak for the newly launched iPhone 6 & 6 Plus. |
| **2014–2015** | **TaiG** | TaiG Team | iOS 8.0–8.4 | Untethered | Ultra-reliable Windows tool (with PPJailbreak macOS port) covering nearly the entire iOS 8 lifecycle through 8.4. |
| **2015–2016** | **Pangu9** | Pangu Team | iOS 9.0–9.1 | Untethered | **Last classic all-device untethered jailbreak** for modern 64-bit iOS (until Fugu14's brief revival on iOS 14.3–14.5.1). Apple introduced **KPP (Kernel Patch Protection)** on iOS 9. |
| **2016** | **Pangu / PPJailbreak (9.2–9.3.3)** | Pangu Team | iOS 9.2–9.3.3 (64-bit) | Semi-Untethered | Marked the **historic shift to semi-untethered jailbreaking** — initiated via a sideloaded iOS app (originally signed with an enterprise cert or **Cydia Impactor**). |

---

## Era 3: The Semi-Untethered Transition & checkm8 Shockwave (2016–2021)

As Apple introduced **KTRR (A10)**, **PAC (A12)**, and **PPL**, persistent untether exploits became worth millions of dollars in bug bounties and private markets. The community standardized around **semi-untethered IPA apps** — until September 2019 dropped the biggest hardware bombshell since `limera1n`.

| Year | Tool | Creator / Team | iOS Versions | Type | Historical Significance |
|---|---|---|---|---|---|
| **2016–2017** | **Yalu (yalu102 / extra_recipe)** | Luca Todesco (**qwertyoruiop**) | iOS 10.0–10.2 | Semi-Untethered | Iconic developer-led semi-untethered era; introduced Cydia Impactor as every jailbreaker's weekly ritual. |
| **2017–2018** | **Phoenix / h3lix / Meridian / doubleH3lix** | tihmstar, Siguza, PsychoTea, et al. | iOS 9.3.5–10.3.4 | Semi-Untethered | Kept 32-bit and 64-bit iOS 9/10 devices jailbroken; **Meridian** introduced **Substitute** as a KPP-less alternative to Cydia Substrate on A10+. |
| **2018** | **Electra** | CoolStar & Electra Team | iOS 11.0–11.4.1 | Semi-Untethered | First mainstream iOS 11 jailbreak using Ian Beer's `async_wake` / `empty_list` / `multipath` exploits; pioneered non-saurik bootstraps. |
| **2018–2021** | **unc0ver** | pwn20wnd & unc0ver Team | iOS 11.0–14.8 | Semi-Untethered | Dominant multi-year powerhouse supporting iOS 11, 12, 13, and 14 (including A12–A14). Shipped Cydia + Substitute (later bundled with Fugu14 untether on 14.4–14.5.1). |
| **2019** | **Chimera** | Electra Team (CoolStar) | iOS 12.0–12.5.7 | Semi-Untethered | Launched **Sileo** as the modern, fast Swift replacement for Cydia on iOS 12. |
| **2019** | **checkra1n** | axi0mX, qwertyoruiop, Siguza, et al. | iOS 12.0–14.8.1 (A5–A11) | Semi-Tethered (BootROM) | Built on **checkm8** — the unpatchable BootROM exploit covering **every iPhone from 4s through iPhone X**. Changed iOS security research forever. |
| **2020** | **Odyssey** | Odyssey Team (CoolStar) | iOS 13.0–13.7 | Semi-Untethered | Debuted the **Procursus** open-source bootstrap + **libhooker** + **Sileo** modern stack. |
| **2021** | **Taurine** | Odyssey Team | iOS 14.0–14.8.1 | Semi-Untethered | Refined iOS 14 Procursus + libhooker + Sileo jailbreak; still the top recommendation for iOS 14 today. |
| **2021** | **Fugu14** | Linus Henze | iOS 14.3–14.5.1 (arm64e) | Untethered | Stunning open-source untether exploit integrated into unc0ver — the first untether for modern arm64e devices since iOS 9.1. |

---

## Era 4: SSV, Rootless, CoreTrust & TrollStore Revolution (2022–2025)

In **iOS 15**, Apple sealed the root filesystem with **Signed System Volume (SSV)** — making traditional rootful modifications impossible without breaking boot integrity. Rather than dying, the community completely re-architected jailbreaking around **Rootless (`/var/jb`)**, **ElleKit**, and **CoreTrust permanent signing**.

| Year | Tool | Creator / Team | iOS Versions | Type | Historical Significance |
|---|---|---|---|---|---|
| **2022** | **TrollStore / TrollStore 2** | **opa334** (exploits by Linus Henze / Alfie / Google TAG) | iOS 14.0–16.6.1, 16.7 RC, 17.0 | Permanent Sideloader | Exploited two **CoreTrust** bugs to allow permanently signed `.ipa` apps with arbitrary entitlements & root helpers — **the single biggest quality-of-life leap since Cydia**. |
| **2022** | **palera1n** | Nebula, Mineek, Nick Chan, et al. | iOS/iPadOS 15.0+ (A8–A11, T2) | Semi-Tethered (BootROM) | Brought `checkm8` into the iOS 15–18+ era with both Rootless (default) and FakeFS/BindFS rootful support. |
| **2022** | **Fugu15** | Linus Henze | iOS 15.0–15.4.1 (arm64e) | Developer Rootless JB | Open-source PPL bypass + PAC bypass + kernel exploit chain that laid the direct foundation for Dopamine. |
| **2022** | **XinaA15** | xina520 | iOS 15.0–15.1.1 (A12+) | Semi-Untethered | Early transitional iOS 15 jailbreak bridging rootful tweaks via bind-mounts before rootless matured. |
| **2023–2024** | **Dopamine 1.x & 2.x** | **opa334** | iOS 15.0–16.6.1 (device-dependent) | Rootless Semi-Untethered | The gold-standard modern open-source rootless jailbreak combining **Procursus**, **ElleKit**, **Sileo/Zebra**, and rock-solid stability. |
| **2024** | **Serotonin & NathanLR** | Mineek / Nathan (`verygenericname`) | iOS 16.0–16.7 RC, 17.0 | Semi-Jailbreak | Used CoreTrust + KFD/userland PAC techniques to enable SpringBoard & app tweak injection on versions lacking a PPL bypass. |
| **2024** | **Cowabunga / Nugget / misakaX** | LeminLimez, straight-tamago, JJTech | iOS 16–18.1.1 | Jailed Customization | Exploited **MacDirtyCow**, **KFD**, and **SparseRestore** to unlock Dynamic Island, Charge Limit, AoD, and Apple Intelligence on jailed devices. |

---

## Era 5: iOS 18–26, Dopamine 3, BookRestore & Modern Legacy Renaissance (2025–2026)

Apple shifted iOS numbering directly to **iOS 26** (matching the 2025/2026 calendar cycle alongside Liquid Glass UI) and hardened A15+/M2+ chips with **SPTM**. Yet 2025–2026 saw an extraordinary comeback across both modern and legacy devices:

| Year | Tool | Creator / Team | iOS Versions | Type | Historical Significance |
|---|---|---|---|---|---|
| **2025–2026** | **Turdus Merula** (`sep.lol`) | kok3shidoll & Mineek | Any iOS (A9–A10X) | SEP Exploit Downgrader | Free **SEP exploit** allowing untethered (with blobs) or tethered (without blobs) downgrades to **any iOS version** on iPhone 6s, SE 1, 7, and A9/A10 iPads. |
| **2025–2026** | **EverPwnage & Carbon** | LukeZGD, staturnzz, kok3shidoll | iOS 7.0–9.3.6 (32-bit) | Untethered / WebKit JB | Modernized legacy jailbreaking: **EverPwnage** delivers clean 32-bit untethers, while **Carbon** (`carbon.sep.lol`) revives Safari browser jailbreaking for all 32-bit iOS 8–9.3.6 devices (pairable with `iocaste` untether). |
| **2025–2026** | **SideStore + LiveContainer + StikDebug + LocalDevVPN** | SideStore, LiveContainer, StikDebug teams | Modern iOS 17.4–26+ | Sideloading & On-Device JIT | Solved Apple's 3-app cap AND iOS 17.4+ JIT restrictions completely on-device with zero PC needed after initial pairing. |
| **2025–2026** | **Nugget (BookRestore) & misaka26** | LeminLimez / straight-tamago | iOS 16.0–26.1 (+ 26.2 beta 1) | Jailed Customization | **BookRestore** restored MobileGestalt and feature-flag customization (including Liquid Glass fallback & Dynamic Island tweaks) all the way through iOS 26.1. |
| **Aug 2026** | **Dopamine 3.x** (latest `3.0.13`) | **opa334** | iOS 15.0–17.3.1 (arm64e), 15.0–18.7.1 & **26.0–26.0.1** (A12/A13), 15.0–18.7.1 (arm64) | Rootless Semi-Untethered | **Historic milestone:** First non-bootrom semi-untethered jailbreak supporting a **current-generation iOS release (iOS 26.0–26.0.1)** since unc0ver/Taurine on iOS 14 — plus expanded iOS 17.0–17.3.1 support across modern arm64e devices! Paired with **Dopamine-roothide** (`roothide/Dopamine-roothide`) for RootHide stealth. |

---

## Jailbreak Architecture Evolution

| Type | Reboot Behavior | Computer Required? | Classic / Modern Examples |
|---|---|---|---|
| **Untethered** | Boots directly into jailbroken state automatically | Only during initial install | `JailbreakMe`, `redsn0w`, `evasi0n`, `Pangu 7/8/9`, `TaiG`, `Fugu14`, `EverPwnage` |
| **Semi-Untethered** | Boots into stock iOS; open an app on-device to re-jailbreak | Only to sideload app (or never with TrollStore) | `Yalu`, `unc0ver`, `Odyssey`, `Taurine`, `Dopamine 1/2/3` |
| **Semi-Tethered** | Boots into stock iOS; connect to PC/Mac to re-jailbreak | Yes, after every reboot | `checkra1n`, `palera1n` |
| **Tethered** | **Cannot boot at all** without PC assistance | Yes, for every single boot | Legacy `redsn0w` / `sn0wbreeze` tethered modes, `ra1nsn0w` |
| **Semi-Jailbreak** | Boots stock; re-run app for SpringBoard + app tweak injection (no full daemon injection) | Only to install (via TrollStore) | `Serotonin`, `NathanLR` |

### Rootful vs. Rootless vs. RootHide

| Model | Jailbreak Prefix | Modifies `/` (System)? | Pros | Cons |
|---|---|---|---|---|
| **Rootful** | `/` (`/Library/MobileSubstrate/...`) | Yes (or FakeFS copy on iOS 15+) | Legacy tweak compatibility (iOS ≤14) | Breaks SSV on iOS 15+, wastes 5–10 GB with FakeFS, trivial for apps to detect |
| **Rootless** | `/var/jb` | **No** (SSV stays intact) | Fast, clean, safe, standard for all iOS 15–26 tweaks | Legacy pre-2022 rootful `.deb` tweaks need recompiling/converting |
| **RootHide** | `/var/containers/Bundle/Application/.jbroot-<random>` | **No** (SSV stays intact) | Best-in-class jailbreak detection hiding; randomized prefix | Tweaks must be converted/built for RootHide |

---

## Apple's Security Arms Race (2007–2026)

| Mitigation | Introduced | Hardware / OS | What It Defends Against | How Jailbreaks Adapted |
|---|---|---|---|---|
| **ASLR & Code Signing** | iOS 4.3+ | All | Static memory addresses & unsigned binaries | Kernel info leaks + AMFI/trustcache patching |
| **KPP (Kernel Patch Protection)** | iOS 9 | A7–A9 (arm64) | Runtime kernel text modification | KPP bypasses, then KPP-less jailbreaks (Meridian/Electra) |
| **KTRR (Kernel Text Readonly Region)** | iOS 10 | A10+ | Hardware-locked read-only kernel memory | Data-only kernel attacks without patching executable kernel text |
| **PAC (Pointer Authentication Codes)** | iOS 12 | A12+ (arm64e) | Function-pointer & return-address hijacking | Dedicated PAC bypasses / signing gadgets |
| **PPL (Page Protection Layer)** | iOS 12–16 | A12–A14+ | Unauthorized page-table & trustcache edits | PPL bypasses (Fugu14/15, Dopamine) or CoreTrust semi-jailbreaks |
| **SSV (Signed System Volume)** | iOS 15 | All | Modifying `/` system files | Industry shift to **Rootless (`/var/jb`)** |
| **Cryptex1** | iOS 16 | A12+ | Downgrading via SHSH2 blobs | Blocks `futurerestore` on A12+; A9–A10X solved via `turdus merula` |
| **SPTM (Secure Page Table Monitor)** | iOS 17+ | A15 / M2+ | Replaces PPL with stricter hardware monitor isolation | Exploit chains like Dopamine 3 target up to 17.3.1 on SPTM chips, and 26.0.1 on non-SPTM A12/A13 |

---

<div align="center">

[🏠 Home](../README.md) · [Next: 📱 Compatibility Matrix →](02-COMPATIBILITY-MATRIX.md)

</div>
