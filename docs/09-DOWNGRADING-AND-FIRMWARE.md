<div align="center">

[Home](../README.md) · [← 08 IPAs & Alt Sources](08-IPAS-AND-ALT-SOURCES.md) · **09 Downgrading & Firmware** · [10 Troubleshooting & Safety →](10-TROUBLESHOOTING-AND-SAFETY.md) · [Glossary](../GLOSSARY.md)

</div>

# Chapter 09 — Downgrading, Dualbooting, SHSH Blobs, SEP, Cryptex1 & Firmware Tools

Apple's TSS signing servers usually close signing for an older iOS release within **7 to 14 days** after a newer update ships. This chapter explains the exact cryptography behind Apple firmware signing, what downgrades & dualboots actually work in 2026, and the complete toolchain powering them.

---

## Core Firmware Databases & CLI Tooling

| Tool / Resource | Purpose | Official Link |
|---|---|---|
| **IPSW.me** | Live signed/unsigned status & official Apple CDN `.ipsw` downloads | [ipsw.me](https://ipsw.me/) |
| **AppleDB** | Exhaustive firmware catalog (betas, RCs, OTA builds, Cryptex1 builds, jailbreak charts) | [appledb.dev](https://appledb.dev/) |
| **blobsaver** | Cross-platform GUI/CLI app to read your ECID/APNonce and save SHSH2/SHSH3 blobs automatically | [airsquared/blobsaver](https://github.com/airsquared/blobsaver) |
| **libimobiledevice** | Open-source cross-platform iOS USB protocol library (`ideviceinfo`, `idevicerestore`, `iproxy`, `idevicesyslog`) | [libimobiledevice/libimobiledevice](https://github.com/libimobiledevice/libimobiledevice) |
| **pymobiledevice3** | Modern Python 3 iOS Swiss-army knife (iOS 17–26 RemoteXPC tunnels, DDI mounting, developer diagnostics, BookRestore) | [doronz88/pymobiledevice3](https://github.com/doronz88/pymobiledevice3) |
| **SSHRD_Script** | Creates a `checkm8` SSH RAMDisk on A7–A11 devices for onboard blob dumping, data rescue & low-level repair | [verygenericname/SSHRD_Script](https://github.com/verygenericname/SSHRD_Script) |

---

## How Apple Signing Works: TSS, ECID, APNonce, SEP & Cryptex1

1. **TSS & SHSH Blobs:** Every restore queries Apple's TSS server (`gs.apple.com`) with your chip's unique 64-bit **ECID** and a random **APNonce** (derived from a boot-nonce **Generator** like `0x1111111111111111`). If Apple is currently signing that build, it returns a signed ticket (**SHSH / SHSH2 / SHSH3 blob**). Blobs are cryptographically tied to your exact ECID — **someone else's blobs will never work on your phone**.
2. **Baseband & SEP Compatibility:** Even with valid SHSH blobs, a standard `futurerestore` must pair your unsigned target iOS with a **currently signed SEP** (Secure Enclave Processor) and Baseband firmware. If the latest signed SEP is incompatible with your target iOS version, the restore fails (or breaks Touch ID / Face ID / passcode encryption).
3. **Cryptex1 (`iOS 16+` on A12+):** Introduced in iOS 16 on `arm64e` chips to seal Safari/WebKit/dyld shared cache components independently. Older iOS 16–26 versions reject newer signed Cryptex1 tickets, **breaking traditional `futurerestore` SHSH2 downgrades on A12 and newer devices**.

---

## Complete Downgrade & Dualboot Capability Matrix (2026)

| Hardware Class | Tool | Blobs Needed? | Tethered / Untethered | Supported Target Versions |
|---|---|---|---|---|
| **iPhone 2G / 3G / 3GS / iPhone 4 (A4)** | [Legacy iOS Kit](https://github.com/LukeZGD/Legacy-iOS-Kit) | With blobs → Untethered · Without → Tethered (3GS/4) | Both | Virtually any firmware ever released |
| **iPhone 4s / iPad 2 (`2,1–2,3`) (A5)** | [Legacy iOS Kit](https://github.com/LukeZGD/Legacy-iOS-Kit) | **NO blobs needed!** | **Untethered** | Signed OTA targets **`iOS 6.1.3`** and **`iOS 8.4.1`** (+ any iOS via CoolBooter!) |
| **iPhone 5 / iPad 3–4 / mini 1 (A5–A6)** | [Legacy iOS Kit](https://github.com/LukeZGD/Legacy-iOS-Kit) + [CoolBooter](https://coolbooter.com/) | **NO blobs needed!** | **Untethered** (`8.4.1`) / Dualboot (`iOS 6–9`) | Signed OTA **`iOS 8.4.1`** (except iPhone 5c) + dualboot to any version except `4.3.x` |
| **iPhone 5s / iPad Air 1 / mini 2 (A7)** | [Legacy iOS Kit](https://github.com/LukeZGD/Legacy-iOS-Kit) | **NO blobs needed!** | **Untethered** | Signed OTA **`iOS 10.3.3`** (also dump onboard blobs!) |
| **iPhone 6s / SE 1 / 7 / iPad 5–7 / Pro 1G–2G (A9–A10X)** | **[turdus merula](https://sep.lol/)** | With blobs → **Untethered** · Without → **Tethered** | **Both!** | **ANY iOS version ever released for that device** (bypasses SEP via SEP exploit!) |
| **iPhone 8 / X (A11)** | [futurerestore](https://github.com/futurerestore/futurerestore) / [dualra1n](https://github.com/dualra1n/dualra1n) | Yes (for futurerestore) / No (for dualra1n) | Untethered / Tethered | Limited by compatible signed SEP (`dualra1n` supports tethered iOS 13.6–15 dualboot) |
| **iPhone XS → iPhone 17 / Air (A12–A19 / M1–M4)** | **DelayOTA** | No | **Upgrade ONLY** | Unsigned versions within Apple's **90-day** supervised enterprise OTA grace period |

---

## Deep Dive 1: turdus merula (`sep.lol`) — SEP Exploit Downgrader for A9–A10X

Created by **kok3shidoll & Mineek**, **turdus merula** exploits a **SEP vulnerability** on Apple **A9, A9X, A10, and A10X** chips — completely eliminating the SEP compatibility wall!

- **Official Website & CLI (macOS):** [sep.lol](https://sep.lol/) · **Usage Manual:** [sep.lol/usage](https://sep.lol/usage/index.html)
- **Community Guide:** [ios.cfw.guide/turdusmerula](https://ios.cfw.guide/turdusmerula/)
- **GUI Wrapper:** [AnInsomniacy/turdus-m3rula-gui](https://github.com/AnInsomniacy/turdus-m3rula-gui)
- **Two Modes:**
  1. **Untethered Downgrade (With Valid SHSH Blobs):** Restores your A9–A10X device to any older iOS version you saved blobs for — boots completely untethered with working SEP!
  2. **Tethered Downgrade (Blobless — Zero Blobs Required!):** Downgrade an iPhone 6s, SE 1, iPhone 7, or iPad 7 to **any iOS version ever shipped** (e.g., iOS 9, 10, 12, 13, 14) and boot it tethered via Mac!

---

## Deep Dive 2: Dualbooting iOS (`CoolBooter` & `dualra1n`)

### CoolBooter (32-bit Classic Dualbooting — iPhone 4, 4s, 5, 5c, iPad 2–4, mini 1)
- **Official Site / Cydia Repo:** [coolbooter.com](https://coolbooter.com/)
- Allows partitioning storage on a jailbroken 32-bit device to install a **second full iOS version** alongside your main OS (for example, running `iOS 8.4.1` untethered as host + booting into classic skeuomorphic **`iOS 6.1.3`** on an iPhone 5!).
- **Pro Tips from `r/LegacyJailbreak`:**
  - Downgrade CoolBooter `1.5` → **`1.4.1`** inside Cydia for best reliability on iOS 6/7 secondary partitions.
  - On host `iOS 6` and lower, use **`CoolBooterCLI`** via terminal.
  - Install **CoolBooter Untetherer** on an untethered `iOS 8.4.1` host to boot straight into your secondary OS automatically!

### dualra1n (64-bit `checkm8` Dualbooting)
- **Official Repo:** [dualra1n/dualra1n](https://github.com/dualra1n/dualra1n) *(archived)* — Tethered dualbooting between iOS 13.6–15 on checkm8 64-bit devices (note: requires disabling passcode on A11).

---

## Deep Dive 3: DelayOTA (90-Day Supervised Upgrade Window)

Want to upgrade from an older iOS version to a **recently unsigned jailbreakable or Nugget-compatible build** without jumping all the way to the latest patched iOS?

1. Check active DelayOTA target builds & exact expiration dates at **[dhinakg.github.io/delayed-otas.html](https://dhinakg.github.io/delayed-otas.html)** and **[ios.cfw.guide/updating-blobless](https://ios.cfw.guide/updating-blobless/)**.
2. Remove any tvOS OTA blocker profile first.
3. Enable **Device Supervision** using **[Cowabunga Lite](https://github.com/leminlimez/CowabungaLite)** (desktop, zero exploit) or **[Geranium](https://github.com/c22dev/Geranium)** (TrollStore).
4. Install the exact **DelayOTA Configuration Profile** for your target build (`Settings → General → VPN & Device Management`).
5. Navigate to `Settings → General → Software Update` — iOS will now fetch your unsigned target version instead of the newest public release!
6. Immediately after updating, delete the DelayOTA profile, disable Supervision, and reinstall the tvOS OTA blocker profile.

> [!WARNING]
> **DelayOTA can ONLY upgrade upward** (e.g., `16.1` → `17.0` or `18.3` → `26.0.1` while its 90-day window is open). It can **never** downgrade from a higher iOS version to a lower one.

---

## Quick `libimobiledevice` & `pymobiledevice3` CLI Cheat Sheet

```bash
# Read device ECID, hardware model, and iOS build over USB
ideviceinfo | grep -E "ProductType|ProductVersion|BuildVersion|UniqueChipID"

# Stream real-time iOS system console logs for debugging crashes
idevicesyslog

# Forward device SSH port 44 (Dopamine/palera1n) to localhost:2222 over USB
iproxy 2222 44

# Start iOS 17–26 RemoteXPC tunnel (needed for BookRestore / developer mounting)
sudo pymobiledevice3 remote tunneld

# Save current signed SHSH blobs via blobsaver CLI
blobsaver --ecid <HEX_ECID> --device <ProductType> --save-path ./blobs
```

## Authoritative Reference
- **[LukeZGD's Living Downgrade & Dualboot Status Matrix](https://gist.github.com/LukeZGD/9d781f1b03a69fa46869384a9407a41a)** — Continuously updated per-device downgrade & dualboot truth chart.

---

<div align="center">

[Home](../README.md) · [← 08 IPAs & Alt Sources](08-IPAS-AND-ALT-SOURCES.md) · [Next: 10 Troubleshooting & Safety →](10-TROUBLESHOOTING-AND-SAFETY.md)

</div>
