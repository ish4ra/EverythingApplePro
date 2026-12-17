<div align="center">

[Home](../README.md) · [← 03 Jailbreak Guides](03-JAILBREAK-GUIDES.md) · **04 Sideloading A–Z** · [05 No-JB Customization →](05-NO-JAILBREAK-CUSTOMIZATION.md) · [Glossary](../GLOSSARY.md)

</div>

# Chapter 04 — Sideloading A–Z (Code Signing Mechanics, Legacy History & Modern 2026 Stack)

Everything about installing `.ipa` applications outside the official App Store — from **how Apple's code-signing stack actually works**, through **Cydia Impactor** and the classic 2016–2021 legacy era, to the **2026 zero-PC SideStore + LiveContainer + LocalDevVPN + StikDebug** and **TrollStore 2** power-user workflows.

---

## How Apple Code Signing Works Under the Hood

Every executable Mach-O binary on stock iOS must carry a valid cryptographic signature (`LC_CODE_SIGNATURE`) verified by `AMFI` (Apple Mobile File Integrity) and `CoreTrust`. Understanding the 4 signing tiers explains *every* sideloading tool:

| Signing Tier | Who Issues It | Max Active Apps | App IDs / 7 Days | Expiration | Entitlements | Cost |
|---|---|---|---|---|---|---|
| **Free Apple ID** | Any standard Apple Account | **3 apps** *(incl. SideStore/AltStore)* | **10 App IDs** *(rolling 7-day window; app extensions count!)* | **7 days** | Basic (no Push, CarPlay, HealthKit, or iCloud containers) | Free |
| **Paid Apple Developer** | Official Apple Developer Program | **Unlimited** (up to 100 devices) | Unlimited | **365 days** | Full (Push Notifications, iCloud, CarPlay, VPN, etc.) | \$99 / year |
| **Enterprise / Shared P12 Cert** | Third-party UDID signers or leaked Enterprise certs | Unlimited | Unlimited | Until Apple **revokes** the cert (days → 1 year) | Varies (often includes Push/Notifications) | Free (revoked fast) or \$7–\$20/yr |
| **CoreTrust Exploit (`TrollStore 2`)** | Forged root signature exploiting CoreTrust (`14.0–16.6.1`, `16.7 RC`, `17.0`) | **Unlimited** | **No limit** | **Never expires** | **Arbitrary** (`no-sandbox`, root helpers, native JIT!) | Free |
| **EU AltStore PAL** | Apple Notarization (EU DMA, `iOS 17.4+`) | Unlimited | No limit | **Never expires** | Standard App Store-notarized entitlements | Free |

> [!TIP]
> **Why Did I Hit "10 App IDs" With Only 2 Apps?** Widgets, Share Extensions, Watch companions, and Notification extensions bundled inside an `.ipa` each register their **own** App ID! Tools like SideStore, AltStore, and Sideloadly offer **"Remove App Extensions"** when installing an IPA so each app uses only **1 App ID**.

---

## Sideloading Methods Comparison (2026)

| Tool / Stack | Jailbreak? | App Cap | Expiry | PC Refresh? | On-Device Tweak Injection? | Best For |
|---|---|---|---|---|---|---|
| **[TrollStore 2](https://github.com/opa334/TrollStore)** | No (`14.0–16.6.1`, `16.7 RC`, `17.0`) | Unlimited | **Never** | Never | Yes (**TrollFools**) | Gold standard if on a CoreTrust iOS |
| **[SideStore](https://github.com/SideStore/SideStore) + [LiveContainer](https://github.com/LiveContainer/LiveContainer)** | No (All iOS) | **Unlimited** (inside LiveContainer) | 7 days (1-tap on-device) | **No** (after 1-time pairing) | Yes (built into LiveContainer) | **Best free 2026 setup** on iOS `17.0.1–26+` |
| **[AltStore Classic](https://altstore.io/)** | No | 3 apps | 7 days (auto over Wi-Fi) | Yes (`AltServer` running) | No | Users always near their Mac/Windows PC |
| **[Sideloadly](https://sideloadly.io/)** | No | 3 (free) / Unlimited (paid) | 7 days (Wi-Fi auto-refresh) | Yes | Yes (`.dylib`/`.deb` built-in) | Quick desktop IPA signing & patching |
| **[Feather](https://github.com/claration/feather)** | No | Unlimited | 1 year (`.p12` cert) | **No** | Yes (**ElleKit** `.dylib`/`.deb`) | Cleanest open-source signer for paid `.p12` certs |
| **[KSign](https://github.com/Nyasami/Ksign)** / **ESign** / **Scarlet** | No | Unlimited | Until cert revoked (or 1 yr paid) | **No** | Yes | Alternative on-device signers *(prefer open-source Feather/KSign over closed-source ESign)* |

---

## Legacy & Historical Sideloading Tools (2015–2021)

Every veteran from the `Pangu 9.3.3`, `Yalu102`, `Electra`, and `unc0ver` years remembers these milestones:

### 1. Cydia Impactor (Jay Freeman / saurik)
- **Era:** 2016–2019 · **Legacy Home:** [cydiaimpactor.com](https://www.cydiaimpactor.com/)
- **What It Was:** The universal cross-platform drag-and-drop desktop utility used by millions to sign semi-untethered jailbreak IPAs (`Yalu`, `Electra`, `unc0ver`, `Chimera`) and tweaked apps.
- **Exact Reason It Broke (November 2019):** Apple overhauled its server-side Xcode Developer Portal provisioning API, deprecating the legacy auth endpoint Cydia Impactor relied upon. Free Apple IDs began permanently failing with:
  ```text
  file: provision.cpp; line: 81; what:
  ios/addAppId = 9313
  The 'Network Extensions' feature is only available... / Xcode 7.3 or higher is required
  ```
  Because Cydia Impactor was closed-source and saurik had stepped back from daily jailbreak maintenance, free-account support never returned — directly inspiring **AltStore**, **Sideloadly**, and **Anisette-based** open-source signers.

### 2. Xcode + iOS App Signer (macOS)
- **Official Repo:** [DanTheMan827/ios-app-signer](https://github.com/DanTheMan827/ios-app-signer) *(still maintained through 2026!)*
- Create an empty iOS project in Xcode to mint a valid free 7-day provisioning profile, resign any `.ipa` with **iOS App Signer**, and install via Xcode's `Window → Devices and Simulators`. Still the cleanest native macOS fallback.

### 3. AltDeploy, Nullximpactor, Super Impactor & Rickpactor
- **[AltDeploy](https://github.com/pixelomer/AltDeploy)** *(archived 2020)* — macOS GUI bridge during the 2019–2020 post-Impactor gap.
- **Nullximpactor** — Early cross-platform Linux/macOS/Windows Anisette signer before Sideloadly and SideStore matured.
- **Super Impactor & Rickpactor / AppDB** — Early Windows/cloud signing utilities popular in the iOS 10–13 era.

### 4. Jailbroken On-Device Auto-Signers (`Ext3nder`, `ReProvision`, `AltDaemon`, `AppSync Unified`)
- **Ext3nder Installer** (Julioverne) → **[ReProvision](https://github.com/Matchstic/ReProvision)** (Matchstic, archived) → **[ReProvision Reborn](https://github.com/sohsatoh/ReProvision-Reborn)** (still updated through 2026!) — Automatically re-signed `unc0ver` / `Taurine` in the background on jailbroken iOS 9–14 devices before the 7-day certificate expired.
- **AltDaemon** — Allowed AltStore on jailbroken devices to refresh without a computer.
- **AppSync Unified** (Karen / AngelXWind) — Patched `installd` on jailbroken devices (`iOS 5–14`) to allow unsigned/fakesigned IPAs to install and run while jailbroken (crucial on legacy devices today!).
- **Classic Signing Services (2016–2020):** `TweakBox`, `Ignition`, `AppValley`, `Panda Helper`, `BuildStore` — relied on shared enterprise certs that Apple eventually cracked down on aggressively.

---

## Modern 2026 Sideloading Deep Dives

### 1. TrollStore 2 (Permanent CoreTrust Sideloading)
- **Official Repo:** [opa334/TrollStore](https://github.com/opa334/TrollStore)
- **How Persistence Helper Works:** CoreTrust-signed apps can temporarily stop opening after an icon cache reload (e.g., iOS rebuild). Installing the **Persistence Helper** into a removable stock Apple app (like **Tips**) lets you open Tips → tap **Refresh App Registrations** anytime to restore every TrollStore app instantly.
- **Installers:**
  - `iOS 14.0 – 16.6.1` → **[TrollInstallerX](https://github.com/alfiecg24/TrollInstallerX)** (fastest, one-tap on-device installer)
  - `iOS 16.7 RC (20H18)` & `17.0` → **[TrollRestore](https://github.com/JJTech0130/TrollRestore)** (PC SparseRestore utility that injects Persistence Helper into Tips) or **[misaka26](https://github.com/straight-tamago/misaka26)**
  - **Jailbroken on `16.7.x / 17.0.1–26.0.1`?** Install **TrollStore Lite** from Havoc in Sileo for permanent IPA installs while jailbroken.

---

### 2. SideStore + LiveContainer + LocalDevVPN + iLoader (Best Free 2026 Jailed Stack)

This stack solves **all three** pain points of free Apple ID sideloading on **iOS 17–26**: no PC needed after setup, unlimited apps inside 1 slot, and full on-device JIT!

- **[SideStore](https://github.com/SideStore/SideStore)** ([Docs](https://docs.sidestore.io/)) — Fork of AltStore that uses a local device pairing file + loopback VPN + Anisette v3 server to re-sign apps directly on your iPhone over Wi-Fi.
- **[LiveContainer](https://github.com/LiveContainer/LiveContainer)** ([Docs](https://livecontainer.github.io/)) — Executes arbitrary `.ipa` binaries dynamically inside a single signed host container, completely bypassing Apple's 3-app free limit! Supports **tweak `.dylib` injection**, **multiple containers**, **`LiveContainer2`** (run two sideloaded apps simultaneously!), and **`LiveContainer+SideStore`** (combines both into **1 single app slot**!).
- **[LocalDevVPN](https://apps.apple.com/us/app/localdevvpn/id6755608044)** (Free on App Store) — Official loopback tunnel app that **replaced `StosVPN`** and WireGuard in 2025/2026. Keeps all traffic 100% local on-device.
- **[iLoader](https://github.com/nab138/iloader)** or **[idevice_pair](https://github.com/jkcoxson/idevice_pair)** — Desktop companion to install SideStore and generate/place the `.mobiledevicepairing` file.

#### Step-by-Step Setup (Windows / macOS / Linux)
1. Install **LocalDevVPN** from the Apple App Store on your iPhone/iPad.
2. Download **[iLoader](https://github.com/nab138/iloader/releases)** on your computer and connect your device via USB → tap **Trust** on your iPhone.
3. In iLoader, install **`LiveContainer+SideStore`** (or standalone **SideStore**), then click **Manage Pairing File → Place**.
   - *Tip:* If SideStore ever throws `pairing file format is ambiguous` or `UDID not found`, generate a clean pairing file using **[idevice_pair](https://github.com/jkcoxson/idevice_pair)** and import it inside SideStore's Settings.
4. On iOS: `Settings → General → VPN & Device Management` → Trust your Apple ID → enable **Developer Mode** under `Privacy & Security` (reboot when prompted).
5. Turn ON **LocalDevVPN** → launch **SideStore** → sign in with your Apple ID (using a secondary Apple Account is fine!) → tap **Refresh All**.
6. **Automate 7-Day Refreshes with Apple Shortcuts:**
   - Open Apple **Shortcuts** → `Automation → + → Time of Day` (e.g., daily at 3:00 AM when charging, *Run Immediately*)
   - Add actions: `Connect LocalDevVPN` → `Wait 3 seconds` → `SideStore: Refresh All Apps` → `Disconnect LocalDevVPN`!

---

### 3. AltStore Classic & AltStore PAL
- **Repo:** [altstoreio/AltStore](https://github.com/altstoreio/AltStore) · **Site:** [altstore.io](https://altstore.io/)
- **AltStore Classic:** Runs `AltServer` on macOS/Windows and refreshes apps automatically whenever your iPhone and computer share Wi-Fi.
- **AltStore PAL (EU DMA):** Apple-notarized alternative app marketplace for European Union users (`iOS 17.4+`) with zero 7-day expirations (hosts Delta, UTM SE, Epic Games Store, etc.).

---

### 4. Sideloadly & claration/impactor (Desktop Signers)
- **[Sideloadly](https://sideloadly.io/)** (macOS / Windows) — Fast desktop signer with Wi-Fi auto-refresh, free/paid Apple ID support, custom Bundle ID / display name / minimum iOS spoofing, Apple Silicon Mac `.ipa` export, and built-in `.dylib`/`.deb`/`.framework` injection.
- **[claration/impactor](https://github.com/claration/impactor)** *(formerly **PlumeImpactor**, archived Nov 2026)* — Open-source Rust cross-platform desktop sideloader for Linux, macOS, and Windows supporting iOS 9.0+.

---

### 5. Feather, KSign, ESign, Scarlet & Paid Developer Certificates

Want **unlimited apps, 1-year validity, Push Notifications, and zero 7-day refreshing** on any iOS version?

- **[Feather](https://github.com/claration/feather)** *(Top Open-Source Pick)* — Clean, zero-telemetry on-device `.ipa` signer built for Apple Developer `.p12` + `.mobileprovision` certificates. Supports AltStore JSON repos, **ElleKit `.dylib`/`.deb` tweak injection**, and iOS 26 Liquid Glass compatibility patching.
- **[KSign](https://github.com/Nyasami/Ksign)** — Open-source cleaner alternative to ESign with modern signing options.
- **Certificate Sources — Honest Tradeoffs:**
  - **Official Apple Developer Account (\$99/year):** Zero revoke risk, 100 devices, official TestFlight/Xcode/Push/CarPlay entitlements. Best long-term peace of mind.
  - **Third-Party UDID Signing Services (\$7–\$30/year — e.g., Signulous, Kravasign, DxSign, AppTesters, IPAFuse):** Registers your device UDID on a shared developer/enterprise pool. Much cheaper, **but Apple periodically revokes shared certs**, causing sudden app lockouts and 14–30 day Apple cooldown blacklists.
  - **Free Enterprise Cert + Anti-Revoke DNS (ESign / Scarlet method):** Blocks Apple OCSP servers (`ocsp.apple.com`, `ocsp2.apple.com`, `ppq.apple.com`, `certs.apple.com`) via a custom DNS profile so revoked enterprise certs keep launching. **Major caveats:** One brief leak (VPN toggle, captive Wi-Fi, reboot before DNS loads) triggers an instant Apple device blacklist requiring a full erase/restore to clear; avoid closed-source ESign when open-source **Feather** is available.

---

## On-Device JIT Compilation (iOS 14 → iOS 26 / iOS 27 TXM)

Emulators (**DolphiniOS**, **UTM**, **MeloNX**, **Amethyst-iOS**, **Play!**, **ARMSX2**) need **JIT (Just-In-Time compilation)** to execute dynamic machine code at native speed. Apple broke old AltJIT workflows in **iOS 17.4+** (switching to RemoteXPC/RSD tunnels) and tightened memory signing again in **iOS 26+** with **TXM/SPTM**.

| Tool | Supported iOS | PC Needed? | Official Link | Notes |
|---|---|---|---|---|
| **[StikDebug](https://github.com/StikDebug/StikDebug)** | **`iOS 17.4 – 26+`** | **No** (100% on-device!) | [StikDebug/StikDebug](https://github.com/StikDebug/StikDebug) · [StikJIT](https://github.com/StikDebug/StikJIT) | **2026 Gold Standard.** Uses your pairing file + **LocalDevVPN** + automation scripts to cooperate with **iOS 26/27 TXM/SPTM** memory allocators. Works inside **LiveContainer**! |
| **[SideJITServer](https://github.com/nythepegasus/SideJITServer)** | `iOS 17+` | Yes (same Wi-Fi) | [nythepegasus/SideJITServer](https://github.com/nythepegasus/SideJITServer) | Lightweight Python server triggered via an iOS Shortcut. |
| **[JitStreamer](https://github.com/jkcoxson/JitStreamer)** | Historical (`iOS 15–16`, archived) | VPN-based | [jkcoxson/JitStreamer](https://github.com/jkcoxson/JitStreamer) | Pioneered remote JIT over WireGuard; superseded by StikDebug. |
| **TrollStore / Jailbreak** | Supported firmware | **No** | [opa334/TrollStore](https://github.com/opa334/TrollStore) | Native `get-task-allow` / unsandboxed JIT with zero VPN overhead. |

### Apps Confirmed Supporting iOS 26 TXM JIT (via StikDebug)
As documented by [SideStore Docs](https://docs.sidestore.io/docs/advanced/jit), apps updated with TXM-compatible JIT allocators include: **UTM**, **Amethyst-iOS (Minecraft Java)**, **MeloNX**, **DolphiniOS** (up to 26.6), **Manic EMU**, **Flycast (iOS 26 fork)**, **Geode SDK**, **MeloCafe**, **ARMSX2 (PS2)**, **maciOS**, and **DukeX**.

---

<div align="center">

[Home](../README.md) · [← 03 Jailbreak Guides](03-JAILBREAK-GUIDES.md) · [Next: 05 No-JB Customization →](05-NO-JAILBREAK-CUSTOMIZATION.md)

</div>
