<div align="center">

[Home](../README.md) · [← 09 Downgrading & Firmware](09-DOWNGRADING-AND-FIRMWARE.md) · **10 Troubleshooting & Safety** · [11 Dev & Security Research →](11-DEVELOPER-AND-SECURITY-RESEARCH.md) · [Glossary](../GLOSSARY.md)

</div>

# Chapter 10 — Troubleshooting, Recovery, Sideloading Fixes, Detection Bypass & Scam Prevention

When a tweak throws SpringBoard into a loop, SideStore refuses a pairing file, a banking app blocks launch, or a website advertises a "1-click iOS 26.5 Online Jailbreak," use this playbook to fix it cleanly without losing your firmware.

---

## 1. Safe Mode & Respring-Loop Rescue Playbook

> [!CAUTION]
> **NEVER panic-restore in Finder or iTunes after a bad tweak!** Restoring forces your iPhone onto the latest signed iOS version, permanently destroying your jailbreak or TrollStore window. Almost all post-tweak loops are harmless **SpringBoard respring loops** that take 60 seconds to escape.

### Escaping a Loop on Semi-Untethered Jailbreaks (`Dopamine 3`, `Taurine`, `Odyssey`, `unc0ver`)
1. **Wait 60 seconds first:** `ElleKit` / `libhooker` auto-detects repeated SpringBoard crashes and drops you into **Safe Mode** (grey wallpaper, tweaks paused). Open Sileo/Zebra and uninstall the last tweak.
2. **If spinning endlessly → Force Restart** using your device's button combo below. Because semi-untethered jailbreaks do not persist across kernel reboots, your iPhone will boot cleanly into **stock iOS**!
3. Open **Dopamine** → tap **Settings** → toggle **Enable Tweak Injection OFF** → tap **Jailbreak** (this boots jailbroken with zero tweaks injected).
4. Open **Sileo / Zebra** → uninstall the culprit tweak (or disable it in **iCleaner Pro**).
5. Re-enable **Tweak Injection** in Dopamine and perform a **Userspace Reboot**.

### Escaping a Loop on `palera1n`
- Force restart, reconnect via USB-A cable, and run **`palera1n -s`** (Safe Mode flag). Open Sileo, uninstall the faulty tweak, reboot, and re-run `palera1n` normally.

### Escaping a Bad `Nugget` / `misaka26` MobileGestalt Edit
- If your device still boots to SpringBoard or Lock Screen with broken UI, connect to your PC and use Nugget's **Reset MobileGestalt** option (or re-apply your saved clean original `com.apple.MobileGestalt.plist`). If stuck in a true hard bootloop on modern A12+ iOS, a DFU restore is the last resort — which is why keeping a clean backup & avoiding experimental flags like "iPadOS Mode on iPhone" is essential.

---

## 2. DFU & Recovery Mode Button Combinations (Every Device)

> **DFU vs. Recovery Mode:** **Recovery Mode** displays a USB cable + laptop/iTunes icon on screen. **DFU Mode** keeps the screen **completely pitch black** while your PC/Mac recognizes an iDevice in DFU mode. Always prefer a **USB-A** cable over USB-C-to-Lightning for `checkm8` DFU timing!

| Device Generation | Force Restart | Enter DFU Mode |
|---|---|---|
| **iPhone 2G – iPhone 6s / SE (1st Gen)** *(Physical Home Button)* | Hold **Power + Home** until Apple logo appears | Connect USB → Hold **Power + Home** for 8s → Release **Power**, keep holding **Home** for 8–10s (screen stays black) |
| **iPhone 7 / 7 Plus** *(Solid-State Home Button)* | Hold **Power + Volume Down** until Apple logo appears | Connect USB → Hold **Power + Volume Down** for 8s → Release **Power**, keep holding **Volume Down** for 8–10s (screen stays black) |
| **iPhone 8 / X / XS / 11 / 12 / 13 / 14 / 15 / 16 / 17 / Air / SE 2–3** | Quick press **Vol Up**, quick press **Vol Down**, hold **Side** until Apple logo | Connect USB → Quick press **Vol Up** → Quick press **Vol Down** → Hold **Side** until black → Hold **Side + Vol Down** for 5s → Release **Side**, keep holding **Vol Down** for 10s (screen stays black) |
| **iPads with Home Button** | Hold **Top (Power) + Home** until Apple logo | Connect USB → Hold **Top + Home** for 8s → Release **Top**, hold **Home** for 8–10s |
| **Face ID / Touch ID Power-Button iPads** | Quick press **Vol Up** (nearest Power), quick press **Vol Down**, hold **Top (Power)** | Connect USB → Quick press **Vol Up** → Quick press **Vol Down** → Hold **Top** until black → Hold **Top + Vol Down** for 5s → Release **Top**, hold **Vol Down** for 10s |
| **iPod touch (7th Gen)** | Hold **Top + Volume Down** until Apple logo | Connect USB → Hold **Top + Volume Down** for 8s → Release **Top**, hold **Volume Down** for 8–10s |

---

## 3. Common SideStore, LiveContainer & StikDebug Error Fixes

| Error Message / Symptom | Root Cause | Exact Fix |
|---|---|---|
| **`Pairing file format is ambiguous` / `UDID not found`** | Stale or dual-format `.mobiledevicepairing` file after an iOS or SideStore update | Delete stored pairing in **[iLoader](https://github.com/nab138/iloader)**, re-trust PC via USB, and click **Place** — OR generate a fresh pairing file using **[idevice_pair](https://github.com/jkcoxson/idevice_pair)** and import manually in SideStore Settings. |
| **`Heartbeat failed` in StikDebug** | Loopback tunnel not active or old `StosVPN` used | Replace `StosVPN` with **[LocalDevVPN](https://apps.apple.com/us/app/localdevvpn/id6755608044)** from the App Store, toggle LocalDevVPN **ON**, ensure Wi-Fi is connected, and retry. |
| **`Anisette Server Error` / `-22411`** | Default public Anisette server overloaded or offline | Inside SideStore → `Settings → Anisette Server` → switch to a different listed public Anisette v3 server (or self-host one via Docker). |
| **`Maximum 3 apps` / `10 App IDs limit reached`** | Free Apple ID caps (app extensions also consume App IDs!) | Always select **"Remove App Extensions"** when installing IPAs, wait for expired App IDs to roll off (7 days), and run extra apps inside **[LiveContainer](https://github.com/LiveContainer/LiveContainer)**. |
| **`Developer Mode Required` missing in Settings** | Toggle stays hidden until at least one developer-signed app is installed | Sideload SideStore/AltStore/Sideloadly app first, then go to `Settings → Privacy & Security → Developer Mode` (scroll to the very bottom). |
| **Sideloaded apps crash immediately after 7 days** | Free provisioning profile expired | Turn ON **LocalDevVPN** → open **SideStore** → tap **Refresh All** (if SideStore itself expired, reinstall SideStore via `iLoader` using the **same Apple ID** — your app data stays intact!). |

---

## 4. Layered Jailbreak Detection Bypass Playbook

Apply bypasses from **lightest to strongest** (stacking 4 bypass tweaks at once causes crashes and makes detection *worse*):

1. **Layer 1 — Disable Tweak Injection (`Choicy`):**
   - `Settings → Choicy → Applications → [App]` → enable **Disable Tweak Injection**.
   - Solves ~60% of banking/retail apps that only scan loaded `.dylib`s.
2. **Layer 2 — Targeted Hooking Bypass (`Shadow`):**
   - Install **[Shadow](https://github.com/jjolano/shadow)** (`https://ios.jjolano.me/`), enable it ONLY for the target app, and start with Standard/Basic hooks (add Dynamic Linker / URL Scheme hooks only if needed).
3. **Layer 3 — Architectural Stealth (`Dopamine-roothide`):**
   - For ultra-strict fintech, banking, or anti-cheat gaming apps that probe `/var/jb` via direct syscalls (`stat` / `access`), migrate to **[Dopamine-roothide](https://github.com/roothide/Dopamine-roothide)** and blacklist the app in **RootHide Manager**.
4. **Layer 4 — Clean Stock Reboot Check:**
   - Reboot into stock iOS to test whether the app detects static `/var/jb` files vs. live runtime injection — if it still blocks while unjailbroken, RootHide (plus `varClean`) is the cleanest fix.

---

## 5. Battery Drain, Jetsam & Crash Diagnostics

- **Install [Cr4shed](https://github.com/Muirey03/Cr4shed):** Automatically names the exact `.dylib` responsible for SpringBoard or app crashes.
- **Inspect Native Panic Logs:** `Settings → Privacy & Security → Analytics & Improvements → Analytics Data` → check for repeating `JetsamEvent` (memory pressure) or `panic-full` logs.
- **Binary Search with `iCleaner Pro`:** Open iCleaner Pro → `+` tab → `Cydia Substrate Addons` → disable **half** of your tweaks → Respring. Test if the drain/crash disappears; repeat 3–4 times to pinpoint the exact offender in under 5 minutes without uninstalling anything!
- **Check `CocoaTop`:** Watch for daemons pinned above 30% CPU (`SpringBoard`, `backboardd`, `mediaserverd`, `aggregated`).

---

## 6. Fake Jailbreaks & Scam Sites — Red Flags Warning List

Search engines are flooded with fake SEO blogs claiming "Online No-PC Jailbreak for iOS 26.5 / iOS 27 — Working 2026!" **Every single one of them is a scam.**

### Instant Scam Red Flags
- **"Complete 2 free app offers / human verification survey to unlock Sileo/Cydia"** — 100% CPA ad-scam.
- **Paid jailbreaks ("Pay \$29.99 to download iOS 26.4 jailbreak")** — **Every genuine iOS jailbreak in 20 years of history has been 100% FREE.**
- **"Online Configuration Profile / Virtual Jailbreak" (`WebClip` bookmarks)** — Configuration profiles **cannot** exploit the XNU kernel or install real tweaks. *(Real browser jailbreaks like JailbreakMe 1–3 and Carbon for 32-bit iOS 8–9.3.6 are rare, open-source, and documented on [ios.cfw.guide](https://ios.cfw.guide/).)*
- **Imposter domains hijacking legendary names** (sites posing as "Pangu8", "Unc0ver VIP", "Checkra1n Online", "NathanLR 27 Virtual") — Always verify against the developer's real GitHub repository!

### The 3 Authoritative Truth Sources
Before touching any newly announced tool, cross-check it on all three:
1. **[ios.cfw.guide](https://ios.cfw.guide/)**
2. **[AppleDB](https://appledb.dev/)**
3. **[r/jailbreak](https://www.reddit.com/r/jailbreak/)** · **[r/sideloaded](https://www.reddit.com/r/sideloaded/)** · **[r/LegacyJailbreak](https://www.reddit.com/r/LegacyJailbreak/)**

---

<div align="center">

[Home](../README.md) · [← 09 Downgrading & Firmware](09-DOWNGRADING-AND-FIRMWARE.md) · [Next: 11 Dev & Security Research →](11-DEVELOPER-AND-SECURITY-RESEARCH.md)

</div>
