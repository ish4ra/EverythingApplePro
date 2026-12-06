<div align="center">

[🏠 Home](../README.md) · [← 🎮 IPAs & Alt Sources](08-IPAS-AND-ALT-SOURCES.md) · [Next: 🩺 Troubleshooting & Safety →](10-TROUBLESHOOTING-AND-SAFETY.md) · [📖 Glossary](../GLOSSARY.md)

</div>

# ⏪ Chapter 09 — Downgrading, SHSH Blobs, SEP, Cryptex1 & Firmware Tools

Apple's TSS signing servers usually close signing for an iOS version **1–2 weeks** after a newer release ships. This chapter explains how firmware signing works, what downgrades are *actually* possible in 2026, and which tools power them.

---

## 🔑 Firmware Databases & Core CLI Tooling

| Tool / Site | Purpose | Official Link |
|---|---|---|
| **IPSW.me** | Live signed/unsigned status & official Apple CDN `.ipsw` downloads | [ipsw.me](https://ipsw.me/) |
| **AppleDB** | Complete build database (betas, RCs, OTA builds, Cryptex versions, jailbreak charts) | [appledb.dev](https://appledb.dev/) |
| **blobsaver** | Cross-platform GUI/CLI app to automatically fetch and save SHSH2/SHSH3 blobs | [airsquared/blobsaver](https://github.com/airsquared/blobsaver) |
| **libimobiledevice** | Foundational open-source cross-platform iOS USB communication stack (`ideviceinfo`, `idevicerestore`, `iproxy`) | [libimobiledevice/libimobiledevice](https://github.com/libimobiledevice/libimobiledevice) |
| **pymobiledevice3** | Modern Python 3 toolkit for iOS 17–26 tunnels, developer images, diagnostics, and BookRestore/SparseRestore workflows | [doronz88/pymobiledevice3](https://github.com/doronz88/pymobiledevice3) |

---

## 🧠 Why Downgrading Is Hard: TSS, SEP & Cryptex1 Explained

1. **TSS & SHSH Blobs:** During every restore, your iPhone sends its unique **ECID** and a random **APNonce** to Apple's TSS server (`gs.apple.com`). If Apple is still signing that iOS build, it returns a signed ticket (**SHSH blob**). Saving blobs while a version is signed preserves proof of authorization — **you cannot borrow someone else's blobs** (they are tied to your ECID).
2. **SEP (Secure Enclave Processor) Compatibility:** Even with saved SHSH blobs, a standard `futurerestore` must install a **currently signed SEP** firmware. If the latest signed SEP is incompatible with your target older iOS, the restore fails (or breaks Touch ID / Face ID / passcode).
3. **Cryptex1 (iOS 16+ on A12+):** Starting with iOS 16 on arm64e devices, Apple added **Cryptex1** cryptographic tickets. Older iOS 16–26 versions cannot boot with a mismatched newer Cryptex1 — effectively **killing traditional SHSH2 `futurerestore` downgrades on A12+ devices**.

---

## 🛠️ What Downgrades & Upgrades Actually Work in 2026

| Method / Tool | Supported Hardware | Blobs Required? | Tethered or Untethered? | Official Link |
|---|---|---|---|---|
| **[turdus merula](https://sep.lol/)** *(Game Changer!)* | **A9 – A10X** (iPhone 6s, SE 1, 7, iPad 5–7, iPad Pro 10.5/12.9 2G) | With blobs → **Untethered** · Without blobs → **Tethered** | **Both supported!** | [sep.lol](https://sep.lol/) · [GUI](https://github.com/AnInsomniacy/turdus-m3rula-gui) · [Guide](https://ios.cfw.guide/turdusmerula/) |
| **[Legacy iOS Kit](https://github.com/LukeZGD/Legacy-iOS-Kit)** | 32-bit (A4–A6) & A7 (iPhone 5s, iPad Air 1, iPad mini 2) | **No blobs needed** for signed OTA targets (e.g., iOS `8.4.1` on A5, `10.3.3` on A7, `6.1.3` on 4s/iPad 2) | **Untethered** | [LukeZGD/Legacy-iOS-Kit](https://github.com/LukeZGD/Legacy-iOS-Kit) |
| **[futurerestore](https://github.com/futurerestore/futurerestore)** | Primarily A7–A11 with compatible signed SEP | ✅ Yes (valid SHSH2 + matching generator) | Untethered | [futurerestore/futurerestore](https://github.com/futurerestore/futurerestore) |
| **DelayOTA (Supervised Upgrade)** | **All Devices** (A9 – A19 / M-Series) | ❌ No | **Upgrade ONLY** (90-day grace window after Apple unsigns an iOS version) | [dhinakg.github.io/delayed-otas](https://dhinakg.github.io/delayed-otas.html) · [ios.cfw.guide](https://ios.cfw.guide/updating-blobless/) |
| **ra1nsn0w** | A7–A11 (`checkm8`) | Optional | Tethered booter | [tihmstar/ra1nsn0w](https://github.com/tihmstar/ra1nsn0w) |

---

## 🐦 Deep Dive: Turdus Merula (`sep.lol`) for A9–A10X

Released by **kok3shidoll & Mineek**, **turdus merula** exploits a **SEP vulnerability** on Apple A9, A9X, A10, and A10X devices — completely bypassing SEP compatibility walls!

- **With Saved SHSH Blobs:** Perform a **100% untethered downgrade** to any iOS version for which you hold blobs (e.g., bringing an iPhone 6s or iPhone 7 back to classic iOS 9, 10, 12, or 14!).
- **Without Blobs:** Perform a **tethered downgrade** to **any iOS version ever released** for your device (requires a Mac to boot after reboot).
- **Platforms:** macOS (Apple Silicon & Intel) CLI at [sep.lol](https://sep.lol/), plus community GUI wrapper **[turdus-m3rula-gui](https://github.com/AnInsomniacy/turdus-m3rula-gui)**.

---

## ⏳ Deep Dive: DelayOTA (How to Upgrade to an Unsigned Jailbreakable iOS)

If you are on an *older* iOS version and want to move up to a specific **recently unsigned** version (for example, jumping to the last supported Dopamine or Nugget firmware within 90 days of Apple stopping normal signing):

1. Check the active DelayOTA calendar at **[dhinakg.github.io/delayed-otas.html](https://dhinakg.github.io/delayed-otas.html)** to verify the exact expiry date.
2. Enable **Device Supervision** (using **Cowabunga Lite** on desktop, or a supervision tweak if already jailbroken).
3. Install the specific **DelayOTA Configuration Profile** for your target iOS version.
4. Go to `Settings → General → Software Update` — iOS will now offer the unsigned target version instead of the latest release!
5. Remove the DelayOTA profile and disable Supervision after updating (and install the tvOS OTA blocker profile right away!).

> [!WARNING]
> **DelayOTA can NEVER downgrade.** Your current iOS version must be strictly **lower** than the DelayOTA target build.

---

## 🔗 Definitive Downgrade Reference

- **[LukeZGD's Complete Downgrade & Dualboot Status Matrix](https://gist.github.com/LukeZGD/9d781f1b03a69fa46869384a9407a41a)** — Continuously maintained chart of every iPhone/iPad model's downgrade and dualboot capabilities.

---

<div align="center">

[🏠 Home](../README.md) · [← 🎮 IPAs & Alt Sources](08-IPAS-AND-ALT-SOURCES.md) · [Next: 🩺 Troubleshooting & Safety →](10-TROUBLESHOOTING-AND-SAFETY.md)

</div>
