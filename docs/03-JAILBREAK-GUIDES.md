<div align="center">

[Home](../README.md) · [← 02 Compatibility](02-COMPATIBILITY-MATRIX.md) · **03 Jailbreak Guides** · [04 Sideloading A–Z →](04-SIDELOADING-A-TO-Z.md) · [Glossary](../GLOSSARY.md)

</div>

# Chapter 03 — Step-by-Step Jailbreak Guides (Modern & Legacy)

Practical, field-tested setup workflows for every major iOS jailbreak in 2026 — plus Day-1 security hardening so you never lock yourself out or lose your firmware.

---

## Pre-Jailbreak Checklist (Never Skip These Steps)

1. **Create a full local encrypted backup** via Finder (macOS) or Apple Devices / iTunes (Windows). Encrypted backups also preserve Health data, Wi-Fi passwords, and saved Keychain credentials.
2. **Delete any pending OTA firmware file:** `Settings → General → iPhone Storage` → locate any downloaded iOS update → tap **Delete Update**.
3. **Block Apple OTA updates immediately:** Install the community-recommended tvOS beta profile using **[ios.cfw.guide/blocking-updates](https://ios.cfw.guide/blocking-updates/)** so iOS never auto-updates overnight.
4. **Save SHSH blobs (A9–A11 / legacy):** Run **[blobsaver](https://github.com/airsquared/blobsaver)** or **[Legacy iOS Kit](https://github.com/LukeZGD/Legacy-iOS-Kit)** while your firmware or current versions are signed.
5. **Use ONLY official upstream downloads** from the developer GitHub repositories linked below.

---

## 1. Dopamine 3 (Primary Modern Rootless Jailbreak)

- **Official Repo:** [opa334/Dopamine](https://github.com/opa334/Dopamine) · **Website:** [ellekit.space/dopamine](https://ellekit.space/dopamine/)
- **Latest Verified Release:** **`3.0.13`** (November 2026) — **Avoid `3.0–3.0.6`** (environment-update bug fixed in `3.0.7+`).
- **Supported Firmware:**
  - `iOS 15.0 – 17.3.1` (`arm64e` — A12 through A17 Pro / M1–M2)
  - `iOS 15.0 – 18.7.1` & **`26.0 – 26.0.1`** (`A12 / A13`)
  - `iOS 15.0 – 18.7.1` (`arm64` — A8 through A11)
- **Stack:** Semi-Untethered · Rootless (`/var/jb`) · Procursus · ElleKit · Sileo / Zebra

### Method A — Permanent Install via TrollStore (Best on `15.0–16.6.1`, `16.7 RC`, `17.0`)
1. Install **TrollStore 2** first ([Chapter 04](04-SIDELOADING-A-TO-Z.md#1-trollstore-2-permanent-coretrust-sideloading)).
2. Download `Dopamine.tipa` from [GitHub Releases](https://github.com/opa334/Dopamine/releases).
3. Share `Dopamine.tipa` into **TrollStore** → tap **Install**. Dopamine is now permanently signed and never expires.
4. Launch **Dopamine** → tap **Jailbreak** → choose **Sileo** (recommended) or **Zebra**.
5. Set a custom `sudo` / `mobile` terminal password when prompted (remember it!).
6. After userspace reboot, open **Sileo** → tap **Upgrade All** to update base Procursus & ElleKit packages.

### Method B — Sideloaded Install (`16.7.x`, `17.0.1–26.0.1` without TrollStore)
1. Download `Dopamine.ipa` from [GitHub Releases](https://github.com/opa334/Dopamine/releases).
2. Sideload it via **[SideStore](https://github.com/SideStore/SideStore)** (recommended so you can refresh on-device over Wi-Fi every 7 days without a PC) or **[Sideloadly](https://sideloadly.io/)**.
3. On iOS: `Settings → General → VPN & Device Management` → **Trust** your Apple ID profile, and toggle **Developer Mode** ON under `Settings → Privacy & Security` (`iOS 16+`).
4. Open **Dopamine** → tap **Jailbreak** → pick **Sileo** / **Zebra** → set terminal password.
5. After every full reboot, reopen **Dopamine** and tap **Jailbreak** to re-enter your jailbroken state (all tweaks and settings remain intact).

### Removing Dopamine Cleanly
- Open **Dopamine** → `Settings` → tap **Remove Jailbreak**. This cleanly deletes `/var/jb` and restores stock behavior **without wiping your personal data** and without forcing an iOS update.

> **Companion Deep-Dive:** If you are setting up an **iPhone 6s (A9)** or **iPhone 7 (A10)** on iOS 15, see **[ish4ra/iphone-6s-7-jailbreak-guide](https://github.com/ish4ra/iphone-6s-7-jailbreak-guide)**.

---

## 2. Dopamine-roothide (Maximum Jailbreak-Detection Stealth)

- **Official Repo:** [roothide/Dopamine-roothide](https://github.com/roothide/Dopamine-roothide) · **Bootstrap:** [roothide/Bootstrap](https://github.com/roothide/Bootstrap)
- **When to Choose It:** If your banking apps, corporate MDM, or anti-cheat mobile games aggressively scan for `/var/jb` even when tweak injection is disabled via Choicy.
- **Migration & Setup:**
  1. If you previously used standard Dopamine, run **Remove Jailbreak** inside standard Dopamine first and reboot cleanly.
  2. Install `Dopamine-roothide` via TrollStore or SideStore.
  3. Tap **Jailbreak** — RootHide creates a randomized root directory under `/var/containers/Bundle/Application/.jbroot-<random>`.
  4. Open **RootHide Manager** → toggle **Blacklist** ON for every banking, payment, or gaming app that checks for jailbreaks.
  5. Use **RootHide Patcher** to convert standard rootless `.deb` tweaks when a native RootHide build isn't hosted on the repo.
  6. Use **varClean** inside RootHide Manager to wipe leftover jailbreak preference files in `/var` if migrating from an older jailbreak.

---

## 3. palera1n (checkm8 BootROM Jailbreak for A8–A11 & Apple T2)

- **Official Repo:** [palera1n/palera1n](https://github.com/palera1n/palera1n) · **Guide:** [ios.cfw.guide/installing-palera1n](https://ios.cfw.guide/installing-palera1n/)
- **Supported Hardware:** A8–A11 iPhones/iPads/iPods (iPhone 6s through iPhone X, iPad 5–7, iPad Pro 1st/2nd Gen, iPod touch 7G), Apple TV HD / 4K 1st Gen, and Apple T2 Macs (`iOS/iPadOS/tvOS 15.0+`, `bridgeOS 5.0+`).
- **Operating Systems:** Native **macOS** & **Linux** (Windows users should boot a live **palen1x** Linux USB — virtual machines do not handle checkm8 USB timing reliably). Always prefer a **USB-A to Lightning** cable!

> [!WARNING]
> **A11 SEP Passcode Caveat (iPhone 8 / 8 Plus / iPhone X):** On A11 devices, you **cannot use a passcode, Touch ID, Face ID, or Apple Pay** while jailbroken with palera1n. On **iOS 16+**, if a passcode was *ever* set since the last restore, you must **Erase All Content and Settings** first. Whenever your A11 device is on `iOS 15.0–16.7.x`, **Dopamine 3** works WITH Face ID / Touch ID / Passcode enabled and is strictly better for daily driving!

### Rootless Setup (Default & Strongly Recommended)
```bash
# Install palera1n on macOS / Linux
sudo /bin/sh -c "$(curl -fsSL https://static.palera.in/scripts/install.sh)"

# Run rootless jailbreak (leaves SSV untouched, uses zero extra storage)
palera1n
```
1. Follow the terminal prompt to put the device into **DFU Mode** ([Chapter 10 DFU Cheat Sheet](10-TROUBLESHOOTING-AND-SAFETY.md#2-dfu--recovery-mode-button-combinations-every-device)).
2. Let the device boot to the Home Screen and wait ~30 seconds for the **palera1n Loader** app.
3. Open **palera1n Loader** → tap **Install Sileo** (or Zebra) and set your passcode for `sudo`.
4. **Essential palera1n Flags:**
   - `palera1n -s` — Boot directly into **Safe Mode** (rescue from a bad tweak)
   - `palera1n -v` — Verbose kernel boot log on screen
   - `palera1n --force-revert` — Cleanly uninstall palera1n & remove jailbreak files
   - `palera1n -fc` then `palera1n -f` — Legacy Rootful FakeFS creation & boot (consumes 5–10 GB storage; only for specialized legacy tweak testing)

---

## 4. NathanLR & Serotonin (CoreTrust Semi-Jailbreaks)

- **NathanLR:** [verygenericname/nathanlr](https://github.com/verygenericname/nathanlr) (`iOS 16.5.1 – 16.7 RC`, `17.0`)
- **Serotonin:** [SerotoninApp/Serotonin](https://github.com/SerotoninApp/Serotonin) (`iOS 16.0 – 16.6.1`)
- **How They Work:** Require **TrollStore 2** + **RootHide Bootstrap**. Inject tweaks into `SpringBoard` and user apps using CoreTrust + KFD/userland PAC without full kernel daemon injection.
- **Switching to Dopamine 3:** Because Dopamine 3 now supports `15.0–17.3.1` across arm64e, uninstall `nathanlr` / `Serotonin` + remove RootHide Bootstrap cleanly before migrating to Dopamine 3 (see [ios.cfw.guide/installing-dopamine](https://ios.cfw.guide/installing-dopamine/)).

---

## 5. Taurine, Odyssey, unc0ver (+ Fugu14) & checkra1n (iOS 11 – iOS 14.8.1)

| Tool | Best Firmware Target | Stack | Official Links | Pro Tip |
|---|---|---|---|---|
| **Taurine** | **iOS `14.0 – 14.8.1`** (Top pick for iOS 14) | Procursus + `libhooker` + Sileo | [Odyssey-Team/Taurine](https://github.com/Odyssey-Team/Taurine) · [Guide](https://ios.cfw.guide/installing-taurine/) | Install **TrollStore** inside Taurine, then permanently install `Taurine.tipa` via TrollStore! |
| **Odyssey** | **iOS `13.0 – 13.7`** | Procursus + `libhooker` + Sileo | [Odyssey-Team/Odyssey](https://github.com/Odyssey-Team/Odyssey) | Best stability & modern repo support on iOS 13 |
| **unc0ver** | **iOS `11.0 – 14.8`** | Elucubratus + `Substitute` + Cydia | [pwn20wndstuff/Undecimus](https://github.com/pwn20wndstuff/Undecimus) | Pair with **[Fugu14](https://github.com/LinusHenze/Fugu14)** on `14.4–14.5.1` (A12+) for a true untether |
| **checkra1n** | **iOS `12.0 – 14.8.1`** (A7–A11) | Cydia (or `odysseyra1n` for Sileo) | [checkra.in](https://checkra.in/) · [odysseyra1n Guide](https://ios.cfw.guide/installing-odysseyra1n/) | Always run `odysseyra1n` right after checkra1n for Procursus + libhooker |

---

## 6. Legacy 32-bit & Early 64-bit Jailbreaks (Carbon, EverPwnage & Legacy iOS Kit)

Forget ancient Windows 7 virtual machines and broken iTunes 11 installs — modern open-source maintainers completely modernized legacy jailbreaking:

### Carbon — Zero-PC Mobile Safari Jailbreak (32-bit `iOS 8.0 – 9.3.6`)
- **Official Guide:** [ios.cfw.guide/using-carbon](https://ios.cfw.guide/using-carbon/) · **URL:** `http://carbon.sep.lol`
- Open `http://carbon.sep.lol` directly in **Safari** on your 32-bit device (iPhone 4s, 5, 5c, iPad 2–4, mini 1, iPod touch 5) and tap **Run**. (If Safari reloads or panics, clear Safari cache and retry — WebKit exploits can take 2–4 tries.)
- **Make It Permanently Untethered (`9.3.5–9.3.6`):** Open Cydia → install modern TLS root certs from `http://tlsroot.litten.ca/` → add `https://lukezgd.github.io/repo/` → install **`iocaste untether`** ([staturnzz/iocaste](https://github.com/staturnzz/iocaste)).

### EverPwnage — All-in-One 32-bit Untether (`iOS 7.0 – 9.3.6`)
- **Official Repo:** [LukeZGD/EverPwnage](https://github.com/LukeZGD/EverPwnage)
- Sideload via Sideloadly or Legacy iOS Kit; keep **"Install Untether"** enabled (automatically installs `EverUntether`, `iocaste`, or `Aquila` matching your exact firmware).

### Legacy iOS Kit — Master Legacy Suite (`iPhone OS 3.1 – iOS 10.3.4`)
- **Official Repo:** [LukeZGD/Legacy-iOS-Kit](https://github.com/LukeZGD/Legacy-iOS-Kit) (macOS & Linux)
- Supports direct jailbreaking, **pre-jailbroken custom IPSW restores** (sn0wbreeze-style for 32-bit), `socket` (`iOS 10` 32-bit), `wtfis` (`iOS 8` 64-bit), onboard SHSH dumping, and blobless OTA downgrades.

---

## Day-1 Post-Jailbreak Hardening

1. **Change default SSH passwords immediately** (on legacy/rootful jailbreaks where `alpine` is the default; Dopamine forces you to pick a custom password at setup):
   ```bash
   # Inside NewTerm 3 or SSH
   passwd mobile
   sudo passwd root
   ```
2. **Install [Choicy](https://github.com/opa334/Choicy) BEFORE any visual tweaks** so you can instantly isolate crashing apps.
3. **Only enable `OpenSSH` when needed** (or restrict it to USB loopback via `iproxy`) if you connect to public Wi-Fi networks.
4. **Never pirate tweaks from shady cracked repos** — pirated `.deb`s frequently inject credential stealers, adware, or broken dependencies that bootloop SpringBoard.

---

<div align="center">

[Home](../README.md) · [← 02 Compatibility](02-COMPATIBILITY-MATRIX.md) · [Next: 04 Sideloading A–Z →](04-SIDELOADING-A-TO-Z.md)

</div>
