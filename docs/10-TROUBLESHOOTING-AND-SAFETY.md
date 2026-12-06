<div align="center">

[🏠 Home](../README.md) · [← ⏪ Downgrading & Firmware](09-DOWNGRADING-AND-FIRMWARE.md) · [📖 Glossary](../GLOSSARY.md)

</div>

# 🩺 Chapter 10 — Troubleshooting, Recovery, Detection Bypass & Scam Prevention

When a tweak causes a respring loop, a banking app blocks launch, or a website claims to offer a "1-click iOS 26.5 Online Jailbreak," use this chapter to recover safely without losing your firmware.

---

## 🛟 Safe Mode & Respring-Loop Recovery

Most "bootloops" after installing a tweak are actually **SpringBoard respring loops** — **DO NOT panic-restore in iTunes/Finder**, because restoring forces you onto the latest unsigned/unjailbreakable iOS!

### How to Escape a Respring Loop Safely (Semi-Untethered / Dopamine / Taurine)
1. **Wait 60 seconds** — `ElleKit` / `libhooker` usually catches repeated SpringBoard crashes automatically and drops you into **Safe Mode** (grey wallpaper, tweaks disabled).
2. If it keeps spinning endlessly, **force-restart** your iPhone (see button combos below). Because Dopamine/Taurine/unc0ver are semi-untethered, your phone will boot cleanly into **stock unjailbroken iOS**!
3. Open **Dopamine** → tap **Settings** → toggle **Enable Tweak Injection OFF** (Safe Mode boot) → tap **Jailbreak**.
4. Open **Sileo / Zebra** → uninstall the last tweak you installed (or disable it in **iCleaner Pro**).
5. Re-enable **Tweak Injection** in Dopamine and run a **Userspace Reboot**.

### How to Escape a palera1n Respring Loop
- Re-run `palera1n -s` (Safe Mode flag) from your computer, open Sileo, remove the culprit tweak, and re-run `palera1n` normally.

---

## 🔘 DFU & Recovery Mode Button Combinations (Every iPhone Generation)

> [!TIP]
> **DFU vs. Recovery Mode:** In **Recovery Mode**, the screen shows a cable/computer icon. In **DFU Mode**, the screen stays **completely pitch black** while your Mac/PC detects an "iPhone in DFU mode."

| iPhone Generation | Force Restart | Enter DFU Mode |
|---|---|---|
| **iPhone 2G – iPhone 6s / SE (1st Gen)** *(Physical Home Button)* | Hold **Power + Home** until Apple logo appears | Plug into USB → Hold **Power + Home** for 8s → Release **Power**, keep holding **Home** for 8–10s (screen stays black) |
| **iPhone 7 / 7 Plus** *(Solid-State Home Button)* | Hold **Power + Volume Down** until Apple logo appears | Plug into USB → Hold **Power + Volume Down** for 8s → Release **Power**, keep holding **Volume Down** for 8–10s (screen stays black) |
| **iPhone 8 / X / XS / 11 / 12 / 13 / 14 / 15 / 16 / 17 / Air / SE 2–3** | Quick press **Vol Up**, quick press **Vol Down**, then hold **Side (Power)** until Apple logo | Plug into USB → Quick press **Vol Up** → Quick press **Vol Down** → Hold **Side** until screen goes black → Hold **Side + Vol Down** for 5s → Release **Side**, keep holding **Vol Down** for 10s (screen stays black) |

*Note for `checkm8` (`palera1n` / `turdus merula`): Use a **USB-A to Lightning** cable rather than USB-C to Lightning whenever possible — USB-C controllers frequently drop DFU timing handshakes.*

---

## 🥷 Layered Jailbreak Detection Bypass Strategy

Banking apps, fintech wallets, corporate MDM apps, and competitive mobile games use progressively aggressive checks. Apply bypasses from lightest to strongest:

1. **Level 1 — Disable Tweak Injection (`Choicy`):**
   - Open `Settings → Choicy → Applications → [Target App]` → enable **Disable Tweak Injection**.
   - Fixes ~60% of apps that only check for loaded `.dylib` libraries without crashing or flagging the OS.
2. **Level 2 — Hooking Bypass (`Shadow`):**
   - Install **[Shadow](https://github.com/jjolano/shadow)** (`https://ios.jjolano.me/`), enable it for the target app, and enable basic/standard hooks (don't enable every aggressive toggle blindly unless needed, as extra hooks can cause crashes).
3. **Level 3 — Architectural Stealth (`Dopamine-roothide`):**
   - For the strictest banking/gaming apps that scan filesystem symlinks or `/var/jb` paths directly, migrate to **[Dopamine-roothide](https://github.com/roothide/Dopamine-roothide)** and blacklist the app inside **RootHide Manager**.
4. **Level 4 — Unjailbroken / Reboot Check:**
   - Remember: on a clean **rootless** jailbreak, rebooting into stock iOS leaves `/` completely untouched (though some ultra-aggressive apps still probe `/var/jb` even while unjailbroken — RootHide avoids this).

---

## 🔋 Troubleshooting Battery Drain & Random Reboots

- **Install `CocoaTop` (rootless) or check `Settings → Privacy & Security → Analytics & Improvements → Analytics Data`:** Look for repeated `JetsamEvent` or `panic-full` logs to identify leaking daemons or crashing tweaks.
- **Bisect with `iCleaner Pro`:** Disable half of your tweak `.dylib`s under the `+` tab → `Cydia Substrate Addons`, respring, and narrow down the offending tweak in 3–4 steps without uninstalling everything.
- **Check `MobileGestalt` edits (`Nugget` / `misaka26`):** Always-On Display forced on non-LTPO OLED/LCD panels increases standby battery drain significantly.

---

## 🚨 Fake Jailbreaks & Scam Sites — Red Flags Warning List

There are **dozens of SEO-farmed scam websites** claiming to offer "online no-PC jailbreaks" for the newest unjailbreakable iOS versions (e.g., *"iOS 26.5 / iOS 27 Virtual Jailbreak — 100% Working!"*). **Every single one is fake.**

### Instant Scam Red Flags
- ❌ **"Download 2 free apps / complete a human verification survey to unlock Cydia/Sileo"** — 100% CPA ad-scam.
- ❌ **Paid jailbreaks ("Pay \$29.99 to unlock iOS 26.4 jailbreak")** — **Every legitimate iOS jailbreak in history has been 100% FREE.**
- ❌ **"Online WebClip / Configuration Profile Jailbreak" installing a fake Cydia/Sileo web shortcut** — Configuration profiles *cannot* exploit the XNU kernel or install real tweaks. *(Real browser jailbreaks like JailbreakMe 1–3 and Carbon for 32-bit iOS 8–9.3.6 are rare, open-source, and listed on [ios.cfw.guide](https://ios.cfw.guide/).)*
- ❌ **"Virtual Jailbreak" / "Jailbreak Extractor" blogs** (e.g., sites impersonating classic names like `pangu8`, `checkra1n-mirror`, `unc0ver-vip`, `zeejb` fake tool pages) — Only download tools from the **developer's verified GitHub repository** or **[ios.cfw.guide](https://ios.cfw.guide/)**.

### The 3 Golden Truth Sources
Whenever you hear news of a "new jailbreak," verify it against these three authoritative community sources before touching your device:
1. **[ios.cfw.guide](https://ios.cfw.guide/)**
2. **[AppleDB](https://appledb.dev/)**
3. **[r/jailbreak](https://www.reddit.com/r/jailbreak/)** & **[r/sideloaded](https://www.reddit.com/r/sideloaded/)**

---

<div align="center">

[🏠 Home](../README.md) · [← ⏪ Downgrading & Firmware](09-DOWNGRADING-AND-FIRMWARE.md) · [📖 Glossary](../GLOSSARY.md)

</div>
