<div align="center">

[Home](../README.md) · [← 04 Sideloading A–Z](04-SIDELOADING-A-TO-Z.md) · **05 No-JB Customization** · [06 Package Managers & Repos →](06-PACKAGE-MANAGERS-AND-REPOS.md) · [Glossary](../GLOSSARY.md)

</div>

# Chapter 05 — No-Jailbreak Customization (SparseRestore, BookRestore, TrollStore Tools & Zero-Exploit Tricks)

Even on completely unjailbroken iPhones and iPads running **iOS 16, 17, 18, or 26**, a rich generation of **jailed customization toolkits** lets you unlock Apple-gated hardware features, inject `.dylib` tweaks directly into App Store apps, run custom animated lock screens, and customize UI flags without touching the sealed system volume.

---

## Exploit Classes Behind Jailed Customization

| Mechanism | Supported iOS | What It Can Modify | Key Tools |
|---|---|---|---|
| **Zero-Exploit (Apple Native / Backup Plist)** | **All iOS 15–26+** | Supervision, OTA blocking, Carrier/Status bar tweaks, custom DNS ad-blocking, WebClip icons | `Cowabunga Lite`, Apple Configurator, NextDNS/AdGuard |
| **MacDirtyCow (`CVE-2022-46689`)** | `14.0–15.7.1`, `16.0–16.1.2` | Limited arbitrary read-only file overwrites in RAM (fonts, dock, sounds, SpringBoard UI) | `Cowabunga`, `Santander`, `PureKFD` |
| **KFD (`Smith` / `Landa` / `Puaf`)** | `16.0–16.6 beta 1` | Kernel read/write primitives enabling on-device theming & jailed tweaks | `PureKFD`, `Misaka`, `Picasso` |
| **CoreTrust (`TrollStore 2`)** | `14.0–16.6.1`, `16.7 RC`, `17.0` | Permanent unsandboxed root helpers & in-place App Store `.dylib` injection | `TrollFools`, `Geranium`, `Helium`, `TrollSpeed`, `Filza` |
| **SparseRestore** | `17.0 – 18.1.1` | Backup-restore path traversal writing `MobileGestalt` & system plists | **`Nugget`**, **`misaka26`**, **`TrollRestore`** |
| **BookRestore** | `18.2 – 26.1` (`26.2 beta 1`) | Successor restore primitive writing `MobileGestalt`, Feature Flags & Eligibility | **`Nugget`**, **`misaka26`** |

---

## 1. Nugget (`leminlimez/Nugget`) — Complete Reference

- **Official Repo:** [leminlimez/Nugget](https://github.com/leminlimez/Nugget) (Windows / macOS / Linux)
- **Support:** `SparseRestore` (`17.0–18.1.1`) · `BookRestore` (`18.2–26.1` + `26.2 beta 1`) · Selected non-MobileGestalt toggles (such as Dynamic Island suppression) continue working even on `iOS 26.2+`.

### What Nugget Unlocks
- **MobileGestalt Hardware Flags (`≤ iOS 26.1 / 26.2b1`):**
  - Enable **Dynamic Island** on notched / Home-button iPhones (including iPhone Air subtype on iOS 26) — OR **completely suppress Dynamic Island** (works even on `26.2+`)
  - Enable **80% Charge Limit** & Battery Health cycle controls on older iPhones
  - Enable **Always-On Display (AoD)** *(warning: potential OLED burn-in & higher standby drain on non-LTPO displays)*
  - Enable **Stage Manager** & iPad multitasking on unsupported iPads
  - Enable **Boot Chime**, **Tap to Wake** (iPhone SE 2/3), **Collision SOS**, **Action Button** / **Camera Control** / **Apple Pencil** settings pages
  - Disable regional **Camera Shutter Sound** (e.g., Japan/Korea models) & Wallpaper Parallax
  - **Apple Intelligence** eligibility enabler (firmware-dependent)
- **iOS 26 Feature Flags (`26.0 – 26.1`):**
  - **Disable Liquid Glass / Force Solarium Fallback** — globally or granularly (Lock Screen Clock / Dock)
  - Disable AirDrop "10-Minute Everyone" timeout
  - Enable Kiosk Mode, Lock Screen clock animations, and custom animated **MercuryPoster** wallpapers (`.tendies`)

### Safe Workflow & Rollback Rules
1. Make a full encrypted Finder/iTunes backup first.
2. Temporarily disable **Find My iPhone** (`Settings → [Your Name] → Find My`).
3. Enable **Developer Mode** (required for `BookRestore` + `pymobiledevice3` tunnel).
4. Run the official **Save MobileGestalt** Apple Shortcut (linked in Nugget's README) to export `com.apple.MobileGestalt.plist` and copy it to your computer. **Save an untouched backup copy of this file!**
5. Connect via USB, run Nugget as Administrator/sudo (for `pymobiledevice3` tunnel), select only the toggles you want, and apply.
6. **Avoid high-risk flags** like "iPadOS Mode on iPhone" or "Internal Storage Info" on a primary daily-driver device — bad MobileGestalt edits can trigger a bootloop requiring a full DFU restore.

---

## 2. misaka26 (`straight-tamago/misaka26`)

- **Official Repo:** [straight-tamago/misaka26](https://github.com/straight-tamago/misaka26) (`iOS / iPadOS 16.0 – 26.1` & `26.2 beta 1`)
- **Standout Exclusive Features:**
  - **Built-in TrollStore Installer** for `iOS 15.2 – 16.7 RC (20H18)` & `17.0`
  - **TrollPad** — True iPadOS multi-window multitasking on iPhone (`iOS 18.0+`, requires macOS)
  - **iOS 26 Pro Unlocks:** Enable **PWM dimming** controls, **Security Research Device (SRD)** mode flag, and allow downloading **M-chip / Pro-chip exclusive App Store AAA games** (e.g., *Resident Evil 4*)
  - Full **MobileGestalt** suite: Dynamic Island, Charge Limit, AoD + AoD Vibrancy, Landscape Face ID, Old Photos UI (`18.0`), Metal HUD, Developer Mode, Stage Manager, and regional shutter-sound disable.

---

## 3. Essential TrollStore Power-User Utilities (`14.0–16.6.1`, `16.7 RC`, `17.0`)

Because TrollStore grants unsandboxed & root-helper entitlements without a full jailbreak, an entire category of "jailed tweaks" exists exclusively for TrollStore:

| Utility | Official Repo | What It Does |
|---|---|---|
| <img src="../assets/icons/trollfools.png" width="18" height="18" valign="middle" /> &nbsp;**[TrollFools](https://github.com/Lessica/TrollFools)** | [Lessica/TrollFools](https://github.com/Lessica/TrollFools) | **In-place `.dylib` / `.deb` / `.framework` injection** directly into installed App Store apps using `insert_dylib` + `ChOma`. Keeps push notifications, iCloud sync, and App Store updates intact! |
| <img src="../assets/icons/geranium.png" width="18" height="18" valign="middle" /> &nbsp;**[Geranium](https://github.com/c22dev/Geranium)** | [c22dev/Geranium](https://github.com/c22dev/Geranium) | All-in-one TrollStore power toolkit: **LocSim** (system-wide GPS spoofing), **Daemon Manager**, **Cache Cleaner**, **ScreenTime Remover**, and **Device Supervisor** (for DelayOTA!). |
| **[MuffinStore](https://github.com/mineek/MuffinStore)** | [mineek/MuffinStore](https://github.com/mineek/MuffinStore) | Modern open-source **App Store app downgrader** for TrollStore & jailbroken iOS (successor to AppStore++ workflows). |
| **[TrollDecrypt](https://github.com/donato-fiore/TrollDecrypt)** | [donato-fiore/TrollDecrypt](https://github.com/donato-fiore/TrollDecrypt) | On-device FairPlay `.ipa` decrypter for TrollStore — cleanly export decrypted IPAs from your own installed apps for backup or DIY tweak injection! |
| **[TrollSpeed](https://github.com/Lessica/TrollSpeed)** | [Lessica/TrollSpeed](https://github.com/Lessica/TrollSpeed) | Live floating upload/download network speed monitor right below the status bar. |
| **[Helium](https://github.com/leminlimez/Helium)** | [leminlimez/Helium](https://github.com/leminlimez/Helium) *(archived)* | Customizable persistent Status Bar / HUD widgets (battery temp, clock with seconds, memory, weather) via TrollStore. |
| **[TrollBox](https://github.com/c22dev/TrollBox)** | [c22dev/TrollBox](https://github.com/c22dev/TrollBox) *(archived)* | Classic multi-tool TrollStore box bundling AirSpammer, passcode theming, Carrier changer, location spoofing, and gestures. |
| **Filza (TrollStore Edition)** | `tigisoftware.com` | Full root filesystem browser, plist editor, and `.ipa` manager without a full jailbreak. |
| **Apps Manager (TrollStore)** | `tigisoftware.com` | Back up, export, restore, and wipe individual app data containers cleanly. |

---

## 4. Cowabunga Lite, Cowabunga & PureKFD

- **[Cowabunga Lite](https://github.com/leminlimez/CowabungaLite)** *(archived, still works on all iOS 15+)* — Uses clean partial backup restores (zero exploit required!) to apply custom icon themes via bannerless WebClips, hide Dock/Home Bar, set custom Carrier / Status Bar text, enable **Supervision** (for DelayOTA), and disable OTA update checks.
- **[Cowabunga](https://github.com/leminlimez/Cowabunga)** *(MacDirtyCow `14.0–16.1.2`)* — On-device icon theming, custom system fonts, custom passcode button images, lock screen chimes, and SpringBoard tweaks.
- **[PureKFD](https://github.com/Lrdsnow/PureKFD)** (`15.0–18.0/18.1b4`) — Repo-driven jailed package manager supporting MDC & KFD customization packages.

---

## 5. Zero-Exploit Power-User Tricks (Works on EVERY iOS Version Forever)

Even on a brand-new iPhone 17 running the latest patched iOS `26.x`, these Apple-native power-user setups require **zero exploits and zero sideloading**:

1. **System-Wide Encrypted DNS Ad-Blocking:** Install an official **NextDNS** (`my.nextdns.io`) or **AdGuard DNS** (`adguard-dns.io`) DNS-over-HTTPS (`.mobileconfig`) profile under `Settings → General → VPN & Device Management`. Blocks ads, telemetry, and trackers across Safari and third-party apps with zero VPN battery overhead.
2. **Block Apple OTA Updates Forever:** Follow **[ios.cfw.guide/blocking-updates](https://ios.cfw.guide/blocking-updates/)** to install the signed tvOS beta profile so your iPhone stays pinned on a future jailbreakable firmware.
3. **Bannerless Custom Icon Themes:** Combine Apple **Shortcuts** (`Open App`) or **Cowabunga Lite** WebClips with clean dark icon packs to theme your Home Screen without SpringBoard hooks.
4. **Apple Shortcuts Automation for Sideloading:** Pair **LocalDevVPN** + **SideStore** inside a daily charging automation so your sideloaded apps auto-refresh every week with zero manual clicks.

---

<div align="center">

[Home](../README.md) · [← 04 Sideloading A–Z](04-SIDELOADING-A-TO-Z.md) · [Next: 06 Package Managers & Repos →](06-PACKAGE-MANAGERS-AND-REPOS.md)

</div>
