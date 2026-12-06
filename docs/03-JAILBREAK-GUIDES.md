<div align="center">

[🏠 Home](../README.md) · [← 📱 Compatibility](02-COMPATIBILITY-MATRIX.md) · [Next: 📦 Sideloading A–Z →](04-SIDELOADING-A-TO-Z.md) · [📖 Glossary](../GLOSSARY.md)

</div>

# 🛠️ Chapter 03 — Step-by-Step Jailbreak Guides

Practical, verified setup workflows for every major modern and legacy iOS jailbreak. Always read the pre-flight checklist first!

---

## ✅ Pre-Jailbreak Checklist (Read First!)

1. **Back up your device** via Finder (macOS) or Apple Devices / iTunes (Windows), plus iCloud.
2. **Delete any downloaded OTA update** (`Settings → General → iPhone Storage` → delete any pending iOS update file).
3. **Block future Apple OTA updates** using the community-recommended tvOS beta profile guide: **[ios.cfw.guide/blocking-updates](https://ios.cfw.guide/blocking-updates/)**.
4. **Save SHSH blobs** if applicable (see [Chapter 09 — Downgrading & Firmware](09-DOWNGRADING-AND-FIRMWARE.md)).
5. **Know your Apple Account credentials** and keep a reliable USB-A/USB-C data cable handy.
6. **Download ONLY from official GitHub repositories or official developer websites** listed below — never use third-party YouTube description re-uploads.

---

## 1. Dopamine 3 (Recommended Modern Rootless Jailbreak)

- **Official Repo:** [opa334/Dopamine](https://github.com/opa334/Dopamine) · **Website:** [ellekit.space/dopamine](https://ellekit.space/dopamine/)
- **Latest Verified Release:** `3.0.13` (November 2026) — **Avoid `3.0–3.0.6`** due to a fixed environment-update bug.
- **Supported Firmware:**
  - `iOS 15.0 – 17.3.1` (`arm64e` — A12 to A17 Pro / M1–M2)
  - `iOS 15.0 – 18.7.1` & **`26.0 – 26.0.1`** (`A12 / A13`)
  - `iOS 15.0 – 18.7.1` (`arm64` — A8 to A11)
- **Type:** Semi-Untethered · **Architecture:** Rootless (`/var/jb`) · **Hook Engine:** ElleKit

### Path A — Permanent Install via TrollStore (Best for iOS 15.0–16.6.1, 16.7 RC, 17.0)
1. Install **TrollStore 2** first (see [Chapter 04](04-SIDELOADING-A-TO-Z.md#1-trollstore-2-permanent-coretrust-sideloading)).
2. Download `Dopamine.tipa` from [GitHub Releases](https://github.com/opa334/Dopamine/releases).
3. Open `Dopamine.tipa` in **TrollStore** and tap **Install** (it will never expire and never need refreshing!).
4. Open **Dopamine** → tap **Jailbreak**.
5. Choose your package manager (**Sileo** recommended, or **Zebra**) and set a root `mobile`/`sudo` password when prompted.
6. Your device will userspace-reboot into the jailbroken state. Open **Sileo** and update all default Procursus packages.

### Path B — Sideloaded Install (iOS 16.7.x / 17.0.1–26.0.1 without TrollStore)
1. Download `Dopamine.ipa` from [GitHub Releases](https://github.com/opa334/Dopamine/releases).
2. Sideload it using **[SideStore](https://github.com/SideStore/SideStore)** (recommended — on-device refresh every 7 days without a PC) or **[Sideloadly](https://sideloadly.io/)**.
3. On your iPhone: `Settings → General → VPN & Device Management` → Trust your Apple ID developer profile (and enable **Developer Mode** under `Privacy & Security` on iOS 16+).
4. Open **Dopamine** → tap **Jailbreak** → select **Sileo** / **Zebra** → set password.
5. After any reboot, simply reopen **Dopamine** and tap **Jailbreak** again.

> [!TIP]
> **Have an iPhone 6s or iPhone 7 on iOS 15?** Check out the dedicated deep-dive companion guide: **[ish4ra/iphone-6s-7-jailbreak-guide](https://github.com/ish4ra/iphone-6s-7-jailbreak-guide)**.

---

## 2. Dopamine-roothide (Stealth RootHide Variant)

- **Official Repo:** [roothide/Dopamine-roothide](https://github.com/roothide/Dopamine-roothide)
- **Best For:** Users who rely heavily on strict banking, enterprise, or anti-cheat gaming apps that scan for `/var/jb`.
- **How It Works:** Integrates RootHide's randomized jailbreak root directory directly into Dopamine 3.x.
- **Setup:**
  1. If migrating from standard Dopamine, open standard Dopamine → `Settings → Remove Jailbreak` first (reboot clean).
  2. Install the `Dopamine-roothide` `.tipa`/`.ipa` via TrollStore or SideStore.
  3. Tap **Jailbreak** and manage app visibility inside the **RootHide Manager** app (blacklist apps you want completely blind to the jailbreak).
  4. Use the built-in **RootHide Patcher** to convert standard rootless `.deb` tweaks when needed.

---

## 3. palera1n (checkm8 BootROM Jailbreak for A8–A11 & T2)

- **Official Repo:** [palera1n/palera1n](https://github.com/palera1n/palera1n) · **Guide:** [ios.cfw.guide/installing-palera1n](https://ios.cfw.guide/installing-palera1n/)
- **Supported Devices:** A8–A11 iPhones/iPads/iPods (iPhone 6s through iPhone X, iPad 5–7, iPad Pro 1st/2nd Gen), Apple TV HD/4K 1st Gen, and Apple T2 Macs (`iOS/iPadOS/tvOS 15.0+`, `bridgeOS 5.0+`).
- **Type:** Semi-Tethered (requires macOS or Linux PC after every reboot; USB-A cable strongly recommended over USB-C-to-Lightning for DFU reliability).

> [!WARNING]
> **A11 Passcode Limitation (iPhone 8 / 8 Plus / iPhone X):** On A11 devices, you **must disable your passcode** while jailbroken. On **iOS 16+**, if a passcode was *ever* set since the last restore, you must **Erase All Content and Settings** first before running palera1n. (If your A11 device is on `iOS 15.0–16.7.x`, **Dopamine 3** does NOT have this passcode limitation and is strongly preferred!)

### Quick Steps (macOS / Linux)
```bash
# Install palera1n on macOS / Linux (verify latest installer command on palera1n/palera1n)
sudo /bin/sh -c "$(curl -fsSL https://static.palera.in/scripts/install.sh)"

# Connect device via USB-A cable and run rootless mode (default & recommended)
palera1n
```
1. Follow the on-screen countdown to enter **DFU Mode** (see [Chapter 10 DFU Cheat Sheet](10-TROUBLESHOOTING-AND-SAFETY.md#-dfu--recovery-mode-button-combinations-every-iphone-generation)).
2. Wait for the device to boot with verbose text (optional) and unlock to the Home Screen.
3. Wait ~30 seconds for the **palera1n Loader** app to appear → open it → tap **Install Sileo** (or Zebra).
4. Whenever the device reboots, reconnect to your PC and run `palera1n` again.

---

## 4. NathanLR & Serotonin (CoreTrust Semi-Jailbreaks)

- **NathanLR:** [verygenericname/nathanlr](https://github.com/verygenericname/nathanlr) — Supports `iOS 16.5.1 – 16.7 RC` and `17.0`
- **Serotonin:** [SerotoninApp/Serotonin](https://github.com/SerotoninApp/Serotonin) — Supports `iOS 16.0 – 16.6.1`
- **When to Use:** Historically the go-to way to inject SpringBoard & app tweaks on iOS 16.5.1–17.0 before Dopamine 3 expanded arm64e support. Still useful if you specifically want a lightweight semi-jailbreak with TrollStore.
- **Note:** If you later switch from `nathanlr` to **Dopamine 3**, follow [ios.cfw.guide's Removal Guide](https://ios.cfw.guide/installing-dopamine/) first so bootstraps don't conflict.

---

## 5. Taurine & unc0ver (iOS 11 – iOS 14.8.1)

| Tool | Best For | Bootstrap / Hook | Official Link |
|---|---|---|---|
| **Taurine** | **iOS 14.0 – 14.8.1** (All devices — top pick for iOS 14) | Procursus + `libhooker` + Sileo | [Odyssey-Team/Taurine](https://github.com/Odyssey-Team/Taurine) · [ios.cfw.guide](https://ios.cfw.guide/installing-taurine/) |
| **Odyssey** | **iOS 13.0 – 13.7** (All devices) | Procursus + `libhooker` + Sileo | [Odyssey-Team/Odyssey](https://github.com/Odyssey-Team/Odyssey) |
| **unc0ver** | **iOS 11.0 – 14.8** (plus **Fugu14** untether on `14.4–14.5.1` A12+) | Elucubratus + `Substitute` + Cydia | [pwn20wndstuff/Undecimus](https://github.com/pwn20wndstuff/Undecimus) · [LinusHenze/Fugu14](https://github.com/LinusHenze/Fugu14) |
| **checkra1n** | **iOS 12.0 – 14.8.1** (A7–A11 checkm8) | Cydia (or `odysseyra1n` for Procursus + Sileo) | [checkra.in](https://checkra.in/) · [ios.cfw.guide](https://ios.cfw.guide/installing-odysseyra1n/) |

> [!TIP]
> On **iOS 14.0–14.8.1**, install **TrollStore** inside Taurine/unc0ver and permanently install the **Taurine / unc0ver IPA via TrollStore** — you'll never deal with 7-day certificate revokes again!

---

## 6. Legacy 32-bit Jailbreaks (Carbon, EverPwnage & Legacy iOS Kit)

Modern community maintainers revolutionized legacy iPhone (iPhone 2G through iPhone 5/5c, iPad 1–4) jailbreaking so you no longer need ancient Windows 7 VMs or broken iTunes versions:

### 🌐 Carbon — Zero-PC Safari Jailbreak (32-bit `iOS 8.0 – 9.3.6`)
- **Official Guide:** [ios.cfw.guide/using-carbon](https://ios.cfw.guide/using-carbon/) · **Web Host:** `http://carbon.sep.lol`
- **Why It's Amazing:** Runs directly in **Mobile Safari** on every 32-bit iOS 8.0–9.3.6 device — zero sideloading, zero PC required!
- **Make It Fully Untethered:** Once Cydia installs, add LukeZGD's repo (`https://lukezgd.github.io/repo/`) and install **`iocaste untether`** ([staturnzz/iocaste](https://github.com/staturnzz/iocaste)) for a permanent untether on `iOS 9.3.5–9.3.6`.

### 🔒 EverPwnage — All-in-One 32-bit Untether (`iOS 7.0 – 9.3.6`)
- **Official Repo:** [LukeZGD/EverPwnage](https://github.com/LukeZGD/EverPwnage)
- Sideload the `.ipa` using Sideloadly or Legacy iOS Kit, keep the **"Install Untether"** toggle enabled (auto-selects `EverUntether`, `iocaste`, or `Aquila`), and tap Jailbreak.

### 🧰 Legacy iOS Kit — Swiss Army Knife (`iPhone OS 3.1 – iOS 10.3.4`)
- **Official Repo:** [LukeZGD/Legacy-iOS-Kit](https://github.com/LukeZGD/Legacy-iOS-Kit)
- Runs natively on **macOS & Linux**. Can jailbreak almost every 32-bit device (including custom pre-jailbroken IPSW restores), save SHSH blobs, fix broken root certificates, and OTA-downgrade A5 devices to iOS 8.4.1 or A7 devices to iOS 10.3.3.

---

<div align="center">

[🏠 Home](../README.md) · [← 📱 Compatibility](02-COMPATIBILITY-MATRIX.md) · [Next: 📦 Sideloading A–Z →](04-SIDELOADING-A-TO-Z.md)

</div>
