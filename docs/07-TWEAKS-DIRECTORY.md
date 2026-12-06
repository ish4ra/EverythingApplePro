<div align="center">

[Home](../README.md) · [← 06 Package Managers & Repos](06-PACKAGE-MANAGERS-AND-REPOS.md) · **07 Tweaks Directory** · [08 IPAs & Alt Sources →](08-IPAS-AND-ALT-SOURCES.md) · [Glossary](../GLOSSARY.md)

</div>

# Chapter 07 — The 100+ Curated Tweaks Encyclopedia (Modern Rootless + Classic Hall of Fame)

> [!TIP]
> **Golden Rule of Tweaking:** Install tweaks **one at a time**, install **[Choicy](https://github.com/opa334/Choicy)** before anything else, and keep your setup lean — 15 well-chosen tweaks beat 80 conflicting ones for battery life and stability.

---

## 1. Essential System, Files & Diagnostics (Install These First)

| Tweak | Price | Repo / Official Link | What It Does |
|---|---|---|---|
| **Choicy** | Free | [opa334/Choicy](https://github.com/opa334/Choicy) · `opa334.github.io` | Per-app & per-daemon tweak injection control (disable tweaks, whitelist/blacklist individual `.dylib`s). Mandatory for troubleshooting. |
| **Filza File Manager** | Free / Paid | `tigisoftware.com/cydia/` | Complete root filesystem manager, plist/SQLite/hex editor, `.deb`/`.ipa` installer, archive extractor, and WebDAV server. |
| **NewTerm 3** | Free | [hbang/NewTerm](https://github.com/hbang/NewTerm) · Chariz | First-class native terminal emulator (`ssh`, `apt`, `dpkg`, `zsh`, scripts) with keyboard shortcut bar. |
| **iCleaner Pro** | Free / Paid | `ib-soft.net/repo/` | Cleans system/app caches, orphaned preferences, and lets you toggle individual tweak `.dylib`s ON/OFF to bisect crashes. |
| **Crane** | Paid | Havoc (`opa334`) | **Multiple isolated containers per app** — run 2+ separate WhatsApp, Instagram, Discord, or game accounts cleanly in one app! |
| **AppStore++** | Free | TrollStore / Rootless | Downgrade App Store apps to any historical build version and block unwanted updates. |
| **TrollStore Lite** | Free | Havoc | Permanent `.ipa` installation frontend for jailbroken devices on iOS 16.7.x / 17.0.1–26.0.1 without CoreTrust. |
| **PowerSelector** | Free | `cydia.ichitaso.com` | One-tap Respring, Userspace Reboot, Safe Mode, ldrestart, Reboot, and UICache from Control Center or app. |
| **AppData** | Free | `cydia.ichitaso.com` | Swipe up on any Home Screen icon to inspect Bundle ID, clear app cache, jump straight to its Filza container, or offload data. |
| **Apps Manager** | Free | `tigisoftware.com/cydia/` | Full backup, restore, and wipe of individual app data containers (great before switching phones!). |
| **Cr4shed** | Free | [Muirey03/Cr4shed](https://github.com/Muirey03/Cr4shed) · Havoc | Human-readable crash reports pinpointing the exact `.dylib` culprit whenever an app or SpringBoard crashes. |
| **CocoaTop** | Free | Rootless ports / Procursus | Real-time `top` / Activity Monitor GUI showing CPU %, RAM, and runaway daemons right on your iPhone. |
| **Derootifier** | Free | [haxi0/Derootifier](https://github.com/haxi0/Derootifier) | Converts compatible legacy rootful `.deb` tweaks for rootless iOS 15–26 jailbreaks. |
| **OpenSSH** | Free | Procursus (default) | Secure remote shell & SFTP access over Wi-Fi or USB (`iproxy`). |

---

## 2. Home Screen, Icons & Theming

| Tweak | Price | Repo / Link | What It Does |
|---|---|---|---|
| **SnowBoard** | Free | `sparkdev.me` | Premier modern theming engine (icons, fonts, status bar, dock, UI, settings icons, respring logos via modular extensions). |
| **Atria** | Free | Chariz / Havoc | Live drag-and-adjust Home Screen layout editor: custom rows/columns, icon scale, label hiding, page margins, and welcome header. |
| **Cylinder Remade** | Free | [ryannair05/Cylinder-Remade](https://github.com/ryannair05/Cylinder-Remade) · Chariz | Classic 3D Home Screen page-scroll animations (Cube, Vortex, Spin, Page Fade, Rubix) rewritten for modern rootless iOS! |
| **IconOrder** | Free | Chariz | Safely preserves your custom Home Screen icon layout across resprings, Safe Mode, and unjailbroken boots. |
| **FloatingDockXVI** | Free | Havoc / Chariz | Brings the iPadOS floating dock with recent/suggested apps and split-screen launching to iPhone. |
| **PrimalFolder 2** | Free | `cydia.ichitaso.com` | Replaces messy folder grids with the first app's icon and supports double-tap-to-open folder actions. |
| **Bolders Reborn** | Free | Chariz / Havoc | Full-screen spacious folder view replacing iOS's cramped 3×3 folder box. |
| **BadgeBar** | Paid | Havoc | Replaces circular red notification badges with sleek minimal colored bars beneath app icons. |
| **FiveIconDock / DockX** | Free | Havoc / Chariz | Cleanly fits 5+ icons in the Dock or adds quick utility shortcuts directly onto the Dock. |
| **Central** | Free | Chariz | Automatically centers the last incomplete row of icons on every Home Screen page. |

---

## 3. Lock Screen, Notifications & Always-On Display

| Tweak | Price | Repo / Link | What It Does |
|---|---|---|---|
| **Designer** | Paid | Havoc | Complete visual Lock Screen & Home Screen widget/theme studio with community presets. |
| **Aim** | Free | Chariz | Brings sleek iOS 16–style customizable Lock Screen clock fonts & colors to iOS 14/15. |
| **Complications** | Paid | Havoc | Apple Watch–style circular live widgets (weather, battery, steps, calendar) right on your iPhone Lock Screen. |
| **Kalm** | Paid | Chariz | Minimalist editorial Lock Screen clock, upcoming calendar events, and live weather. |
| **Axon / Tako** | Free | Havoc / Chariz | Priority-Hub–style app icon grouping for Lock Screen notifications so you tap an app icon to filter its alerts. |
| **Velvet 2** | Paid | Havoc | Deep notification banner customization: dynamic app-tinted borders, custom corner radii, glowing outlines, and compact styles. |
| **LastLook** | Paid | Chariz | True OLED Always-On Display with customizable wake triggers, notification preview, and minimal burn-in shifting. |
| **Quart** | Paid | Havoc | Refined translucent notification card redesign and compact media player styling. |

---

## 4. Control Center & Status Bar

| Tweak | Price | Repo / Link | What It Does |
|---|---|---|---|
| **CCSupport** | Free | [opa334/CCSupport](https://github.com/opa334/CCSupport) · `opa334.github.io` | Essential framework allowing third-party Control Center modules and repositioning locked stock toggles. |
| **Jade** | Paid | Havoc | Sleek modern bottom-sheet Control Center redesign (spiritual successor to Prysm for rootless iOS 15–16+). |
| **Prysm** | Paid | Havoc | Iconic bottom-up modular Control Center overhaul (`iOS 11–14` / updated forks). |
| **BigSurCenter** | Paid | Havoc | macOS Big Sur / Sonoma–inspired Control Center layout for iOS & iPadOS. |
| **Ampere** | Free | Chariz | Crisp modern pill battery indicator with clean charging animations & customizable colors. |
| **NiceBarX** | Paid | `repo.niceios.com` | Deepest Status Bar power-user customizer (CPU/RAM/network speed, custom date formats, dual-line clock, icon theming). |
| **Waqt** | Free | Chariz | Adds clean current date / seconds directly beneath the status bar time. |
| **Dodo** | Free | Chariz | Compact Lock Screen media player, weather, and quick-launch app bar. |
| **BatteryBuddy** | Free | Chariz | Cute animated battery face expressions reacting to charge level and charging state. |

---

## 5. All-in-One SpringBoard Suites

| Tweak | Price | Repo | What It Does |
|---|---|---|---|
| **Lynx 2** | Paid | Havoc | The modern gold-standard all-in-one tweak — hundreds of clean, well-maintained toggles covering Lock Screen, Status Bar, Home Screen, Dock, App Switcher, Messages, Photos, and System animations. |
| **Misaki** | Paid | Chariz | Lightweight, modern SpringBoard & system customization suite focused on clean stock-feeling refinements. |
| **Genesis 4** | Paid | Havoc | Modular system-wide customization suite spanning UI, icons, status bar, and Lock Screen. |

---

## 6. Keyboard, Clipboard, Screenshots & Multitasking

| Tweak | Price | Repo / Link | What It Does |
|---|---|---|---|
| **Snapper 3** | Paid | [jontelang/Snapper3](https://github.com/jontelang/Snapper3) · Havoc | Crop & pin floating screenshots above any app, instant OCR text extraction, translation, and screenshot history. |
| **CopyLog** | Paid | Havoc | Searchable clipboard history manager with favorites, pinned snippets, and quick keyboard gesture access. |
| **Kayoko** | Free | Havoc / Chariz | Clean open-source clipboard history manager alternative to CopyLog. |
| **Laetus** | Free | SparkDev / Havoc | Full keyboard theming engine (custom color palettes, gradients, custom image backgrounds). |
| **Shortmoji 2** | Free | Havoc | Adds customizable emoji bar, predictive actions, copy/paste/undo shortcuts, and custom keyboard rows. |
| **SwipeExtenderX** | Paid | Chariz | Swipe up/down on individual keys to trigger numbers, symbols, copy, paste, select-all, or cursor jumps. |
| **Barmoji** | Free | Chariz | Places your frequently used emojis cleanly in the empty bottom space under the notched iPhone keyboard. |
| **Marker / SlideCut** | Free | Chariz | Smooth two-finger or spacebar cursor selection and Emacs/macOS-style keyboard shortcuts (`Space+C/V/X/A`). |
| **Zetsu / MilkyWay 4** | Free / Paid | Havoc | True desktop-style floating resizable app windows (picture-in-picture multitasking for *any* iOS app!). |
| **AutoScroll** | Free | Havoc | Hands-free smooth auto-scrolling inside Safari, Reddit, manga readers, and long documents. |

---

## 7. Media, Social, Audio & Browser Enhancers

| Tweak | Price | Repo / Link | What It Does |
|---|---|---|---|
| **YTLite (YouTube Plus)** | Free | [dayanch96/YTLite](https://github.com/dayanch96/YTLite) | Comprehensive YouTube enhancer: ad-blocking, SponsorBlock, Return YouTube Dislike, background playback, PiP, and 100+ UI toggles. |
| **YouPiP & YTUHD** | Free | [PoomSmart/YouPiP](https://github.com/PoomSmart/YouPiP) · [YTUHD](https://github.com/PoomSmart/YTUHD) | Native iOS Picture-in-Picture & unlocked 1440p/4K VP9/AV1 playback in YouTube. |
| **Return YouTube Dislike** | Free | [PoomSmart/Return-YouTube-Dislikes](https://github.com/PoomSmart/Return-YouTube-Dislikes) | Restores public dislike counts inside the native iOS YouTube app. |
| **BHTwitter** | Free | [BandarHL/BHTwitter](https://github.com/BandarHL/BHTwitter) | Video/GIF downloads, ad removal, confirmation prompts, and clean timeline controls for X/Twitter. |
| **Watusi 3** | Free / Paid | [FouadRaheb/Watusi-for-WhatsApp](https://github.com/FouadRaheb/Watusi-for-WhatsApp) · `apt.fouadraheb.com` | Complete WhatsApp power suite: freeze last seen, disable read receipts per-chat, keep deleted messages, schedule messages, stealth status viewing. |
| **Safari Plus** | Free | [opa334/SafariPlus](https://github.com/opa334/SafariPlus) · `opa334.github.io` | Full Safari download manager, custom upload picker, desktop-mode toggles, and tab management. |
| **EQE** | Free | Procursus / Repo | True system-wide parametric audio equalizer (customizable per-headphone frequency curves across Spotify, Apple Music, YouTube, and games!). |
| **AudioRecorder XS** | Paid | `limneos.net/repo/` | Native call & system audio recorder (observe local consent laws). |
| **DLeasy** | Paid | Havoc | One-tap long-press media downloader across Instagram, TikTok, X, YouTube, Facebook, and Reddit. |
| **ColorFlow / Mitsuha Forever** | Paid / Free | Chariz / Havoc | Dynamic album-art color matching and real-time audio waveform visualizers for Music & Lock Screen. |

---

## 8. Privacy, Security & Bypass

| Tweak | Price | Repo / Link | What It Does |
|---|---|---|---|
| **Shadow** | Free | [jjolano/shadow](https://github.com/jjolano/shadow) · `ios.jjolano.me` | Modern open-source jailbreak detection bypass with granular hook modes. |
| **vnodebypass / A-Bypass / Liberty Lite** | Free | Community Repos | Alternative bypass engines for legacy & specific stubborn apps (`vnodebypass` hides `/var/jb` vnodes globally while toggled ON). |
| **BioProtect XS** | Paid | `limneos.net/repo/` | Lock individual apps, folders, Settings panes, and power-off menus behind Face ID / Touch ID. |
| **Checkl0ck** | Paid | Havoc | Restores passcode/Touch ID functionality on `checkm8` A11 devices (`palera1n` / `checkra1n`). |
| **LocSim / Geranium** | Free | [c22dev/Geranium](https://github.com/c22dev/Geranium) | Clean system-wide GPS location simulation. |

---

## 9. Hall of Fame — 25 Legendary Classic Tweaks (2008–2020)

Every longtime fan who grew up watching classic **EverythingApplePro** "Top 50 Cydia Tweaks" videos remembers these icons — and remarkably, **Apple eventually copied more than half of them directly into stock iOS**:

| # | Classic Tweak | Peak Era | Why It Was Iconic | Adopted Into Stock iOS? |
|---|---|---|---|---|
| 1 | **SBSettings** | iOS 2 – 6 | Swipe the status bar from anywhere to toggle Wi-Fi, Bluetooth, Brightness, and Respring. | **Control Center** (iOS 7) |
| 2 | **WinterBoard** | iOS 2 – 9 | Created by saurik — launched the entire iPhone theming community. | Partial (Shortcuts / iOS 18 Tinted Icons) |
| 3 | **Activator** | iOS 3 – 14 | Ryan Petrich's masterpiece: bind *any* hardware button, swipe, shake, or touch event to *any* system action. | Partial (Action Button / Back Tap) |
| 4 | **BiteSMS** | iOS 2 – 7 | Quick Reply & Quick Compose SMS popups from anywhere without leaving your current app. | **Interactive Notifications** (iOS 8) |
| 5 | **Barrel & Cylinder** | iOS 4 – 14 | Signature 3D Home Screen page-turning animations (Cube, Vortex, Pac-Man, Curl & Roll). | Still JB-exclusive (`Cylinder Remade`) |
| 6 | **Zephyr** | iOS 5 – 6 | Swipe up from the bottom bezel to close apps and swipe sideways between apps — 5 years before iPhone X! | **iPhone X Gestures** (iOS 11) |
| 7 | **Auxo / Auxo 2** | iOS 6 – 8 | Gorgeous unified App Switcher + Control Center cards with live previews. | Inspired iOS 7+ Card Switcher |
| 8 | **f.lux** | iOS 4 – 9 | Automatically shifted display warmth at sunset to cut blue light. | **Night Shift** (iOS 9.3) |
| 9 | **SwipeSelection** | iOS 5 – 14 | Glide your finger across the keyboard to move the text cursor with surgical precision. | **Spacebar Trackpad** (iOS 9/12) |
| 10 | **Eclipse & Noctis** | iOS 7 – 12 | True OLED system-wide Dark Mode across iOS years before Apple shipped it. | **Dark Mode** (iOS 13) |
| 11 | **CallBar** | iOS 5 – 14 | Slim banner for incoming phone calls instead of interrupting your entire screen. | **Compact Call Banner** (iOS 14) |
| 12 | **Springtomize (1–5)** | iOS 4 – 14 | The original all-in-one SpringBoard powerhouse (spiritual ancestor of Lynx 2). | — |
| 13 | **iFile** | iOS 2 – 9 | The original root filesystem explorer before Filza took over. | Partial (sandboxed Files app) |
| 14 | **TetherMe** | iOS 4 – 14 | Unlocked native Personal Hotspot on carriers that paywalled tethering. | — |
| 15 | **LockInfo & IntelliscreenX** | iOS 3 – 8 | Rich expandable widgets, calendar, mail, and RSS right on the Lock Screen. | **Notification Center & Lock Screen Widgets** |
| 16 | **Backgrounder / BackgroundManager** | iOS 3 – 7 | True desktop-style multitasking keeping apps running live in the background. | Partial (Background App Refresh) |
| 17 | **Cycorder & Qik** | iPhone OS 2 – 3 | Added video recording to the original iPhone 2G and 3G when Apple didn't include it! | **Native Video Recording** (iPhone 3GS) |
| 18 | **MakeItMine / Zeppelin** | iOS 3 – 12 | Replace your carrier text with custom logos (Batman, Pac-Man, Apple logo, Triforce). | — |
| 19 | **Display Recorder** | iOS 4 – 9 | Ryan Petrich's hardware-accelerated screen recorder years before Apple built one. | **Native Screen Recording** (iOS 11) |
| 20 | **TinyBar** | iOS 7 – 10 | Shrunk oversized notification banners into a sleek status-bar-height ticker. | — |
| 21 | **BioLockdown / BioProtect** | iOS 7 – 14 | First tweaks to lock individual apps behind Touch ID on iPhone 5s. | **Require Face ID per App** (iOS 18!) |
| 22 | **NCSettings** | iOS 5 – 6 | Clean toggle row embedded directly inside iOS 5/6 Notification Center. | **Control Center** (iOS 7) |
| 23 | **Anemone** | iOS 8 – 11 | Modernized icon/UI theming engine bridging WinterBoard and SnowBoard. | — |
| 24 | **VirtualHome** | iOS 7 – 10 | Lightly rest your finger on the Touch ID ring to go Home without physically clicking the button. | Inspired Haptic Home Button (iPhone 7) |
| 25 | **ColorBadges & Boover** | iOS 7 – 14 | Automatically matched notification badge colors to each app's dominant icon color. | — |

> For an **iPhone 6s / iPhone 7 iOS 15** tested starter list, see **[ish4ra/iphone-6s-7-jailbreak-guide — TWEAKS.md](https://github.com/ish4ra/iphone-6s-7-jailbreak-guide/blob/main/TWEAKS.md)**.

---

<div align="center">

[Home](../README.md) · [← 06 Package Managers & Repos](06-PACKAGE-MANAGERS-AND-REPOS.md) · [Next: 08 IPAs & Alt Sources →](08-IPAS-AND-ALT-SOURCES.md)

</div>
