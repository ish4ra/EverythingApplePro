<div align="center">

[🏠 Home](../README.md) · [← 🛠️ Jailbreak Guides](03-JAILBREAK-GUIDES.md) · [Next: ✨ No-Jailbreak Customization →](05-NO-JAILBREAK-CUSTOMIZATION.md) · [📖 Glossary](../GLOSSARY.md)

</div>

# 📦 Chapter 04 — Sideloading A–Z (Legacy History → Modern 2026 Stack)

Everything about installing `.ipa` apps outside the Apple App Store — from **Cydia Impactor** in the 2016 Yalu era to the **2026 zero-PC SideStore + LiveContainer + StikDebug** and **TrollStore 2** setups.

---

## 🧭 Sideloading Methods at a Glance (2026)

| Method | Jailbreak Needed? | App Limit | Expiration | PC Needed to Refresh? | Cost | Best For |
|---|---|---|---|---|---|---|
| **[TrollStore 2](https://github.com/opa334/TrollStore)** | ❌ No (`14.0–16.6.1`, `16.7 RC`, `17.0`) | ♾️ Unlimited | ♾️ **Never** | ❌ Never | Free | Anyone on a supported CoreTrust firmware (gold standard!) |
| **[SideStore](https://github.com/SideStore/SideStore) + [LiveContainer](https://github.com/LiveContainer/LiveContainer)** | ❌ No (All modern iOS) | ♾️ Unlimited (via LiveContainer) | 7 days (1-tap on-device refresh) | ❌ No (after 1-time pairing) | Free | **Best free 2026 setup** on iOS 17.0.1–26+ |
| **[AltStore Classic](https://altstore.io/)** | ❌ No | 3 apps (incl. AltStore) | 7 days (auto over Wi-Fi) | ✅ Yes (`AltServer` running) | Free | Users always near their Mac/PC |
| **[AltStore PAL](https://altstore.io/)** | ❌ No (EU only, iOS 17.4+) | ♾️ Unlimited (notarized) | ♾️ Never | ❌ No | Free | EU users wanting Apple-notarized alt marketplaces |
| **[Sideloadly](https://sideloadly.io/)** | ❌ No | 3 apps (free) / Unlimited (paid) | 7 days (Wi-Fi auto-refresh) | ✅ Yes | Free | Quick 1-click IPA signing + `.dylib` tweak injection from PC/Mac |
| **[Feather](https://github.com/claration/feather)** | ❌ No | ♾️ Unlimited | 1 year (paid Apple Dev / P12 cert) | ❌ No | Free app (+ cert cost) | Cleanest open-source on-device signer with a `.p12` developer cert |
| **[ESign / Scarlet](https://usescarlet.com/)** | ❌ No | ♾️ Unlimited | Until cert revoked (or 1 yr paid) | ❌ No | Free (enterprise) / Paid cert | Enterprise/DNS workarounds *(read privacy & revoke warnings below!)* |
| **Apple Developer Account** | ❌ No | ♾️ Unlimited (100 devices) | 365 days | Only when signing via PC (or use Feather/SideStore) | \$99/year | Power users wanting official zero-revoke 1-year signing |

---

## 📜 Legacy & Historical Sideloading Tools (2015–2021)

Before AltStore and SideStore existed, every semi-untethered jailbreaker lived through these iconic tools:

### 1. Cydia Impactor (Jay Freeman / saurik)
- **Era:** 2016–2019 · **Legacy Archive:** [cydiaimpactor.com](https://www.cydiaimpactor.com/)
- **Historical Role:** The universal Windows/macOS/Linux drag-and-drop IPA signer used to install `Pangu 9.3.3`, `Yalu`, `Electra`, `unc0ver`, and `Chimera`.
- **Why It Broke for Free Apple IDs (November 2019):** Apple updated its server-side Xcode provisioning API to require modern Xcode-style authentication payloads and app-specific signing changes. Because Cydia Impactor was closed-source and no longer updated for free accounts, free Apple IDs permanently began throwing `file: provision.cpp; line: 81` (`Xcode 7.3 or higher is required`). It still technically worked with paid \$99 developer accounts for a time, and its demise directly sparked the creation of **AltStore** and **Sideloadly**.

### 2. Xcode + iOS App Signer (macOS)
- **Official Repo:** [DanTheMan827/ios-app-signer](https://github.com/DanTheMan827/ios-app-signer) (still actively updated through 2026!)
- **How It Worked:** Create a dummy iOS project in Xcode to generate a free 7-day provisioning profile, resign any `.ipa` with `iOS App Signer`, and deploy via Xcode's `Devices and Simulators` window. Still a reliable macOS fallback today.

### 3. AltDeploy & Nullximpactor
- **AltDeploy** ([pixelomer/AltDeploy](https://github.com/pixelomer/AltDeploy), archived 2020) — Lightweight macOS GUI wrapper around AltServer's signing logic during the post-Impactor gap.
- **Nullximpactor** — Early cross-platform Linux/macOS/Windows community replacement using AltStore's Anisette protocol before Sideloadly and SideStore matured.

### 4. ReProvision & ReProvision Reborn (Jailbroken On-Device Auto-Signer)
- **Original:** [Matchstic/ReProvision](https://github.com/Matchstic/ReProvision) (archived)
- **Maintained Successor:** [sohsatoh/ReProvision-Reborn](https://github.com/sohsatoh/ReProvision-Reborn)
- **Historical Role:** Automatically re-signed `unc0ver` / `Taurine` directly on-device in the background before the 7-day timer expired — essential on iOS 11–14 before TrollStore made permanent signing possible.

---

## 🚀 Modern 2026 Sideloading Stack

### 1. TrollStore 2 (Permanent CoreTrust Sideloading)
- **Official Repo:** [opa334/TrollStore](https://github.com/opa334/TrollStore)
- **Supported Versions:** `iOS 14.0 beta 2 – 16.6.1`, `16.7 RC (20H18)`, and `17.0`
- **Why It's Unmatched:**
  - Apps **never expire** (no 7-day limit, no revokes, no 3-app limit).
  - Supports arbitrary entitlements (`no-sandbox`, root helpers, JIT without a debugger, custom URL schemes).
  - Installers:
    - `iOS 14.0 – 16.6.1` → **[TrollInstallerX](https://github.com/alfiecg24/TrollInstallerX)**
    - `iOS 16.7 RC / 17.0` → **[TrollRestore](https://github.com/JJTech0130/TrollRestore)** (uses SparseRestore to replace a system app like Tips with TrollStore Persistence Helper) or **[misaka26](https://github.com/straight-tamago/misaka26)**
  - **Already Jailbroken on `iOS 16.7.x / 17.0.1–26.0.1`?** Install **TrollStore Lite** via Sileo (Havoc repo) for permanent IPA installs while in the jailbroken state!

---

### 2. SideStore + LiveContainer + LocalDevVPN (Best Free 2026 Jailed Setup)

This combination completely defeats Apple's **7-day PC-tethered refresh** AND **3-app free Apple ID limit** on modern iOS (including **iOS 18 and iOS 26**):

- **SideStore** ([SideStore/SideStore](https://github.com/SideStore/SideStore) · [docs.sidestore.io](https://docs.sidestore.io/)) — Fork of AltStore that refreshes apps directly on your iPhone over Wi-Fi using an on-device loopback VPN + pairing file (no PC needed after initial setup!).
- **LiveContainer** ([LiveContainer/LiveContainer](https://github.com/LiveContainer/LiveContainer) · [Docs](https://livecontainer.github.io/)) — Runs unlimited `.ipa` apps inside a **single** signed app slot! Even better: use the official **`LiveContainer+SideStore`** combined `.ipa` so both take only **1 of your 3 free app slots**!
- **LocalDevVPN** ([App Store](https://apps.apple.com/us/app/localdevvpn/id6755608044)) — Free App Store loopback VPN that **replaced `StosVPN`** in 2025/2026 for both SideStore refreshing and StikDebug JIT.
- **iLoader** ([nab138/iloader](https://github.com/nab138/iloader)) or **idevice_pair** ([jkcoxson/idevice_pair](https://github.com/jkcoxson/idevice_pair)) — Desktop helper to install SideStore and generate/place the `.mobiledevicepairing` file in one click.

#### Quick Setup Walkthrough
1. Install **LocalDevVPN** from the official App Store on your iPhone/iPad.
2. Download **[iLoader](https://github.com/nab138/iloader/releases)** on Windows, macOS, or Linux, connect your device via USB, and tap **Trust** on your iPhone.
3. Use iLoader to install **SideStore** (or **`LiveContainer+SideStore`**) and click **Manage Pairing File → Place** to inject your pairing file. *(If SideStore reports an ambiguous/invalid pairing file format, generate a fresh pairing file using [idevice_pair](https://github.com/jkcoxson/idevice_pair) and import it manually in SideStore settings.)*
4. Enable **Developer Mode** (`Settings → Privacy & Security → Developer Mode`) and trust your Apple ID under `VPN & Device Management`.
5. Turn on **LocalDevVPN**, open **SideStore**, and tap **Refresh All** once every 7 days — you can even automate it with an iOS **Shortcuts** automation!

---

### 3. AltStore Classic & AltStore PAL
- **Official Repo:** [altstoreio/AltStore](https://github.com/altstoreio/AltStore) · **Website:** [altstore.io](https://altstore.io/)
- **AltStore Classic:** Requires `AltServer` running on a Windows PC or Mac on the same Wi-Fi network; rock-solid reliability and official home of Riley Testut's **Delta** & **Clip**.
- **AltStore PAL (EU):** Official Apple-notarized Alternative App Marketplace in the European Union (iOS 17.4+), hosting notarized apps (Delta, UTM SE, Epic Games Store, etc.) without 7-day expirations.

---

### 4. Sideloadly & Impactor (Desktop IPA Signers)
- **[Sideloadly](https://sideloadly.io/)** (macOS / Windows) — Feature-packed desktop signer supporting Wi-Fi auto-refresh, free or paid Apple IDs, custom Bundle IDs, Apple Silicon Mac app export, and **built-in `.dylib` / `.deb` tweak injection** into IPAs!
- **[claration/impactor](https://github.com/claration/impactor)** *(formerly **PlumeImpactor**, archived Nov 2026)* — Open-source Rust cross-platform desktop sideloader for macOS, Windows, and Linux supporting iOS 9.0+.

---

### 5. Feather, ESign, Scarlet & Paid Developer Certificates

If you want **unlimited apps**, **zero 7-day refreshes**, **push notifications**, and **CarPlay/HealthKit entitlements** on any iOS version without a jailbreak, you can use a 1-year Apple Developer Certificate (`.p12` + `.mobileprovision`):

- **[Feather](https://github.com/claration/feather)** *(Highly Recommended)* — 100% free, open-source, zero-telemetry on-device signer built for Apple Developer certificates. Supports AltStore JSON repos, ElleKit `.dylib`/`.deb` tweak injection, and iOS 26 Liquid Glass compatibility patching.
- **Paid Signing Certificates vs. Official \$99 Apple Developer Account:**
  - **Official Apple Developer Program (\$99/yr):** Zero revoke risk, works for up to 100 iPhones/iPads, includes Xcode + TestFlight + push notifications.
  - **Third-Party UDID Signing Services (e.g., Signulous, Kravasign, DxSign, MapleSign alternatives — typically \$7–\$20/yr):** Much cheaper, registers your UDID onto a shared developer/enterprise pool. **Tradeoff:** Apple periodically revokes shared third-party certificates (even paid ones), which can temporarily lock your sideloaded apps and trigger a 14–30 day Apple device cooldown blacklist.
- **ESign / Scarlet / Free Enterprise Cert + Anti-Revoke DNS Method:**
  - Works by installing a leaked/shared enterprise certificate and blocking Apple's OCSP revocation servers (`ocsp.apple.com`, `ocsp2.apple.com`, `ppq.apple.com`) via a custom DNS profile.
  - **Risks to Know:** If the DNS profile drops even for a second (VPN switch, reboot, captive portal), Apple blacklists the cert on your device; additionally, **ESign is closed-source** and has had historical community privacy concerns — prefer **open-source Feather** whenever using your own certificate.

---

## ⚡ On-Device JIT (Just-In-Time Compilation) on iOS 17.4 – iOS 26+

High-performance emulators (**DolphiniOS**, **UTM**, **MeloNX**, **Amethyst-iOS / Minecraft Java**, **Play!**) require **JIT** to run at full speed. Apple tightened JIT debugging rules in iOS 17.4+, breaking old AltJIT workflows — here is how JIT works in 2026:

| Tool | iOS Support | PC Needed? | Official Link | Notes |
|---|---|---|---|---|
| **[StikDebug](https://github.com/StikDebug/StikDebug)** | **iOS 17.4 – 26+** | ❌ **No** (on-device!) | [StikDebug/StikDebug](https://github.com/StikDebug/StikDebug) | **2026 Gold Standard.** Uses your pairing file + **LocalDevVPN** to attach a local debugger and enable JIT directly on your iPhone — even works inside **LiveContainer**! |
| **[SideJITServer](https://github.com/nythepegasus/SideJITServer)** | iOS 17+ | ✅ Yes (same Wi-Fi) | [nythepegasus/SideJITServer](https://github.com/nythepegasus/SideJITServer) | Lightweight Python server on Windows/macOS/Linux triggered by an iOS Shortcut. |
| **TrollStore / Jailbreak** | Supported versions | ❌ No | [opa334/TrollStore](https://github.com/opa334/TrollStore) | Native `get-task-allow` / unsandboxed JIT support without VPN tunneling. |

---

<div align="center">

[🏠 Home](../README.md) · [← 🛠️ Jailbreak Guides](03-JAILBREAK-GUIDES.md) · [Next: ✨ No-Jailbreak Customization →](05-NO-JAILBREAK-CUSTOMIZATION.md)

</div>
