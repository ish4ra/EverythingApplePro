<div align="center">

[🏠 Home](../README.md) · [← 📦 Sideloading A–Z](04-SIDELOADING-A-TO-Z.md) · [Next: 🏪 Package Managers & Repos →](06-PACKAGE-MANAGERS-AND-REPOS.md) · [📖 Glossary](../GLOSSARY.md)

</div>

# ✨ Chapter 05 — No-Jailbreak Customization (SparseRestore, BookRestore & In-Place Injection)

Even if your iPhone or iPad is on **iOS 17, iOS 18, or iOS 26** without a full jailbreak, a thriving ecosystem of **jailed customization tools** lets you unlock hidden Apple hardware flags, inject tweaks into apps, and customize SpringBoard behavior without modifying the sealed system volume.

---

## 🧰 Modern Jailed Customization Tools Matrix (2026)

| Tool | Exploit / Mechanism | Supported iOS | Platform | Official Repo |
|---|---|---|---|---|
| **[Nugget](https://github.com/leminlimez/Nugget)** | **SparseRestore** (`17.0–18.1.1`) · **BookRestore** (`18.2–26.1`, `26.2b1`) · Partial flags (`26.2+`) | `iOS 17.0 – 26.1` (+ limited `26.2+`) | Windows / macOS / Linux | [leminlimez/Nugget](https://github.com/leminlimez/Nugget) |
| **[misaka26](https://github.com/straight-tamago/misaka26)** | SparseRestore / BookRestore (MobileGestalt + Feature Flags) | `iOS / iPadOS 16.0 – 26.1` (`26.2b1`) | macOS / Windows | [straight-tamago/misaka26](https://github.com/straight-tamago/misaka26) |
| **[TrollFools](https://github.com/Lessica/TrollFools)** | `insert_dylib` + `ChOma` (via TrollStore) | `iOS 14.0 – 16.6.1`, `16.7 RC`, `17.0` | On-device (TrollStore) | [Lessica/TrollFools](https://github.com/Lessica/TrollFools) |
| **[Cowabunga Lite](https://github.com/leminlimez/CowabungaLite)** | Partial iTunes Backup Restore (no exploit!) | `iOS 15.0+` (all versions) | Windows / macOS | [leminlimez/CowabungaLite](https://github.com/leminlimez/CowabungaLite) *(archived)* |
| **[Cowabunga](https://github.com/leminlimez/Cowabunga)** | **MacDirtyCow** (`CVE-2022-46689`) | `iOS 14.0–15.7.1`, `16.0–16.1.2` | On-device IPA | [leminlimez/Cowabunga](https://github.com/leminlimez/Cowabunga) *(archived)* |
| **[PureKFD](https://github.com/Lrdsnow/PureKFD)** | MDC / KFD / Exploit-based Jailed Package Manager | `iOS 15.0 – 18.0` / `18.1b4` | On-device IPA | [Lrdsnow/PureKFD](https://github.com/Lrdsnow/PureKFD) |

---

## 1. Nugget (`leminlimez/Nugget`)

The most actively maintained desktop customization toolkit for modern iOS (`SparseRestore` on `17.0–18.1.1`, **`BookRestore`** on `18.2–26.1` & `26.2 beta 1`).

### Headline Features
- **MobileGestalt Unlocks (`≤ iOS 26.1 / 26.2b1`):**
  - Enable **Dynamic Island** on notched / Home-button iPhones (plus option to **suppress Dynamic Island** completely — even on `iOS 26.2+`)
  - Enable **80% Charge Limit** & detailed Battery Cycle settings on older iPhones
  - Enable **Always-On Display (AoD)** *(caution: OLED burn-in risk on non-LTPO screens)*
  - Enable **Stage Manager** & iPad multitasking features
  - Enable **Boot Chime**, **Action Button** / **Camera Control** Settings pages, **Tap to Wake** (iPhone SE), and **Collision SOS**
  - Disable regional **Camera Shutter Sound** (e.g., JP/KR models) and Wallpaper Parallax
  - **Apple Intelligence** eligibility toggles (version-dependent)
- **iOS 26 Feature Flags (`26.0 – 26.1`):**
  - **Disable Liquid Glass / Force Solarium Fallback** (including granular options for Lock Screen Clock & Dock)
  - Disable AirDrop "10-minute Everyone" timeout
  - Enable Kiosk Mode, Lock Screen clock animations, and custom animated **MercuryPoster** wallpapers (`.tendies`)

### Basic Setup
1. Turn **OFF** `Find My iPhone` temporarily before applying restores.
2. Export your device-specific `com.apple.MobileGestalt.plist` using the official **Save MobileGestalt** Apple Shortcut linked in Nugget's README.
3. Transfer the `.plist` to your PC/Mac, connect your device via USB (enable **Developer Mode** for BookRestore), open **Nugget**, toggle desired tweaks, and click **Apply**.
4. **Always keep an unmodified copy of your original `MobileGestalt.plist`** so you can revert cleanly!

> [!CAUTION]
> **Apple patched MobileGestalt writes in `iOS 26.2+`.** Never enable risky toggles like "iPadOS Mode on iPhone" or "Internal Storage Info" without a full local Finder/iTunes backup — misconfigured MobileGestalt files can cause a bootloop requiring a full DFU restore to the latest signed iOS!

---

## 2. misaka26 (`straight-tamago/misaka26`)

Companion desktop customization suite supporting **`iOS/iPadOS 16.0 – 26.1` (+ `26.2 beta 1`)**:

- **Built-in TrollStore Installer** for `iOS 15.2 – 16.7 RC (20H18)` & `17.0`
- **TrollPad** — Multi-window iPad-style multitasking on iPhone (`iOS 18.0+`, requires macOS)
- **Gaming & Pro Unlocks (`iOS 26.0+`):** Enable PWM dimming controls, Security Research Device (SRD) mode flag, and allow installing M-chip/Pro-only App Store AAA games (e.g., Resident Evil 4)
- Full **MobileGestalt** suite: Dynamic Island, Charge Limit, AoD, Stage Manager, Landscape Face ID, Old Photos UI (`iOS 18.0`), Metal HUD, and shutter sound toggle.

---

## 3. TrollFools (`Lessica/TrollFools`) — In-Place Tweak Injection Without a Jailbreak

If you have **TrollStore 2** (`iOS 14.0–16.6.1`, `16.7 RC`, `17.0`), **TrollFools** lets you inject `.dylib` / `.deb` / `.framework` tweaks **directly into official App Store apps in place** — no resigning, no losing iCloud sync, no losing push notifications, and no breaking app data!

- **How It Works:** Uses `insert_dylib` + `ChOma` (CoreTrust re-signing) directly on the installed app binary.
- **Great Uses:** Injecting ad-blockers/enhancers into YouTube (`YTLite`), X/Twitter (`BHTwitter`), Reddit, or social/media apps while keeping official App Store logins intact.
- **No TrollStore?** You can achieve similar app-level tweak injection on **any iOS version** by injecting `.dylib`/`.deb` files while signing an `.ipa` using **[Feather](https://github.com/claration/feather)** (on-device, via ElleKit) or **[Sideloadly](https://sideloadly.io/)** (desktop).

---

## 4. Cowabunga Lite, Cowabunga & PureKFD (Classic & No-Exploit)

- **[Cowabunga Lite](https://github.com/leminlimez/CowabungaLite):** Works on **any iOS 15+ version** with zero exploits by modifying backup plist files — lets you apply custom Home Screen icon themes (WebClips without Shortcuts banner redirect), hide Dock/Home Bar, customize Carrier text/Status Bar, enable Supervision (for DelayOTA!), and disable OTA updates.
- **[Cowabunga](https://github.com/leminlimez/Cowabunga) (MacDirtyCow, `14.0–16.1.2`):** On-device icon theming, custom fonts, passcodes, lock screen chimes, and SpringBoard tweaks.
- **[PureKFD](https://github.com/Lrdsnow/PureKFD):** Repo-based jailed tweak/theme manager supporting MDC/KFD/exploit-based tweaks across iOS 15–18.0.

---

<div align="center">

[🏠 Home](../README.md) · [← 📦 Sideloading A–Z](04-SIDELOADING-A-TO-Z.md) · [Next: 🏪 Package Managers & Repos →](06-PACKAGE-MANAGERS-AND-REPOS.md)

</div>
