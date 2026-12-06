<div align="center">

[🏠 Home](README.md) · [📜 History](docs/01-HISTORY-AND-TIMELINE.md) · [📱 Compatibility](docs/02-COMPATIBILITY-MATRIX.md) · [🛠️ Guides](docs/03-JAILBREAK-GUIDES.md) · [📦 Sideloading](docs/04-SIDELOADING-A-TO-Z.md)

</div>

# 📖 A–Z iOS Jailbreak & Power-User Glossary

A plain-English reference to every technical term, acronym, exploit class, and security mitigation you will encounter across the iOS jailbreak, sideloading, and firmware ecosystem.

---

## A

- **Anisette Server** — A service that generates Apple-compatible authentication headers (`X-Apple-I-MD`, `X-Apple-I-MD-M`) required when signing IPAs with a free Apple ID outside macOS/Windows Mail/iTunes environments. Used by SideStore and Linux/cross-platform sideloaders.
- **APFS Snapshot (RootFS Snapshot)** — An Apple File System point-in-time read-only image of the system volume. Modern jailbreaks avoid mutating the sealed system snapshot directly, and older rootful jailbreaks used snapshots for "Restore RootFS."
- **App ID Limit** — Free Apple Developer accounts can register at most **10 App IDs** over a rolling 7-day window and keep at most **3 sideloaded apps** active simultaneously (including SideStore/AltStore itself).
- **AppleDB** — Community-maintained database ([appledb.dev](https://appledb.dev/)) tracking every Apple device, iOS build number, signed status, and jailbreak compatibility.
- **APT / dpkg** — The Debian package management stack (`dpkg` + `apt`) ported to iOS (historically via Telesphoreo, now via Procursus) that powers Cydia, Sileo, and Zebra behind the scenes.
- **arm64 / arm64e** — 64-bit Apple Silicon architectures. `arm64` covers A7–A11 chips (iPhone 5s through iPhone X); `arm64e` starts at **A12 Bionic** (iPhone XS/XR and newer) and adds Pointer Authentication Codes (PAC).

## B

- **Baseband** — The cellular modem firmware running on a separate processor inside iPhones and cellular iPads. Baseband version compatibility matters during SHSH blob downgrades.
- **BookRestore** — An exploit technique (successor to SparseRestore on **iOS 18.2–26.1 / 26.2 beta 1**) used by customization tools like **Nugget** and **misaka26** to write specific system plist files such as `MobileGestalt` without a full jailbreak.
- **BootROM (SecureROM)** — Read-only first-stage boot code etched into the SoC silicon at the factory. BootROM vulnerabilities (like `limera1n` on A4 and `checkm8` on A5–A11) **cannot be patched by Apple via software updates**.
- **Bootstrap** — The core Unix/POSIX userland environment (shell, `dpkg`, `apt`, `sudo`, coreutils, libraries) installed by a jailbreak so package managers and tweaks can run. Modern jailbreaks use the **Procursus** bootstrap.

## C

- **checkm8** — Unpatchable USB BootROM use-after-free vulnerability disclosed by axi0mX in September 2019 affecting **A5 through A11** chips (iPhone 4s through iPhone X). Powers `checkra1n`, `palera1n`, and `Legacy iOS Kit` / `turdus merula` workflows.
- **CoreTrust Bug (CVE-2022-26766 & CVE-2023-41991)** — Vulnerabilities in Apple's code-signature verification framework (`CoreTrust`) that allow apps signed with a forged/special root certificate to stay **permanently signed** with arbitrary entitlements. Powers **TrollStore** (iOS 14.0–16.6.1, 16.7 RC, 17.0).
- **Cryptex1** — Cryptographically sealed disk image container introduced in **iOS 16** to deliver Rapid Security Responses and isolate Safari/WebKit/dyld shared cache components. On A12+ devices, Cryptex1 broke traditional `futurerestore` SHSH2 downgrades because older firmware cannot pair with newer Cryptex1 tickets.

## D

- **Daemon** — Background system process running without a UI (e.g., `SpringBoard`, `launchd`, `mediaserverd`). Full jailbreaks can inject tweaks into daemons; semi-jailbreaks and jailed injectors usually cannot.
- **DEB (`.deb`)** — Debian binary package format used to distribute jailbreak tweaks, themes, CLI utilities, and libraries through Sileo, Zebra, and Cydia.
- **DelayOTA (Supervised Delayed OTA)** — An enterprise Mobile Device Management (MDM) mechanism allowing supervised iOS devices to update to an unsigned firmware version up to **90 days** after Apple stops signing it. Only works for **upgrading**, never downgrading.
- **DFU Mode (Device Firmware Update)** — Lowest-level hardware recovery state where the device communicates directly with BootROM/iBoot without loading iOS or the recovery screen (screen stays completely black). Required for `checkm8`, `palera1n`, and low-level restores.
- **dylib (`.dylib`)** — Dynamic library file on Darwin/iOS. Tweaks are compiled into `.dylib` files and injected into target processes by a hooking engine (`ElleKit`, `libhooker`, `Substitute`, or `Cydia Substrate`).

## E

- **ECID (Exclusive Chip ID)** — Unique 64-bit hardware identifier burned into every Apple SoC. Apple's TSS signing servers cryptographically bind SHSH blobs to your device's exact ECID.
- **ElleKit** — Modern open-source tweak injection and hooking library (by Evelyn / `tealbathingsuit/ellekit`) used by **Dopamine**, **palera1n**, **Serotonin**, **NathanLR**, and **Feather**.
- **Entitlements** — XML key-value capabilities embedded in an app's code signature granting special OS permissions (e.g., `get-task-allow` for JIT, `com.apple.private.security.no-sandbox` for unsandboxed access).

## F

- **FakeFS / BindFS** — Rootful storage modes used by `palera1n` where a writable copy or bind-mount of the root filesystem is created on user storage to bypass iOS 15+ Signed System Volume (SSV) sealing.

## I

- **iBoot** — Second-stage Apple bootloader loaded by BootROM (via LLB on older devices) that verifies and boots the XNU kernel.
- **IPA (`.ipa`)** — iOS App Store Package — essentially a `.zip` archive containing a `Payload/*.app` bundle, binary, assets, and code signature.
- **IPSW (`.ipsw`)** — Official Apple firmware restore archive containing iOS filesystem images, kernelcache, iBoot, SEP, and Baseband firmware.

## J

- **Jailbreak Detection** — Checks implemented by banking, gaming, or enterprise apps to detect jailbreak files (`/var/jb`, Cydia/Sileo URL schemes), injected dylibs, sandbox escapes, or unexpected syscalls.
- **JIT (Just-In-Time Compilation)** — Runtime compilation of guest machine code into native ARM64 instructions. Essential for high-performance emulators (DolphiniOS, Play!, MeloNX, UTM, Amethyst-iOS). iOS restricts unsigned writable+executable memory (`W^X`), requiring a debugger attach (`StikDebug`, `SideJITServer`, or Xcode) or a jailbreak/TrollStore entitlement.

## K

- **Kernel Exploit** — A vulnerability that achieves arbitrary kernel read/write (`tfp0` / `krw`) in the XNU kernel, allowing a jailbreak to elevate privileges, patch policies, and bootstrap userland.
- **KPP / KTRR** — **Kernel Patch Protection** (software check on A7–A9) and **Kernel Text Readonly Region** (hardware memory controller lock on A10+), designed to prevent modifying executable kernel text in RAM.

## L

- **LiveContainer** — Open-source iOS app runner (`LiveContainer/LiveContainer`) that executes unsigned/multiple `.ipa` apps inside a single signed host container, bypassing Apple's 3-app free sideloading cap.
- **LocalDevVPN** — App Store loopback VPN utility (successor to `StosVPN`) that creates an on-device virtual network tunnel for `SideStore` app refreshing and `StikDebug` JIT activation without a PC.

## M

- **MacDirtyCow (CVE-2022-46689)** — Race-condition vulnerability on iOS 14.0–16.1.2 allowing limited overwriting of read-only files in memory without a kernel exploit. Powered `Cowabunga` and early jailed customization apps.
- **MobileGestalt (`com.apple.MobileGestalt.plist`)** — System cache storing device capability flags (Dynamic Island, Charge Limit, Stage Manager, Always-On Display, region shutter sound). Modified by **Nugget** and **misaka26** on supported versions.

## P

- **PAC (Pointer Authentication Codes)** — ARMv8.3 cryptographic pointer signing introduced on **A12 (arm64e)** to prevent ROP/JOP exploitation and unauthorized code execution in kernel and userland.
- **Pairing File (`.mobiledevicepairing`)** — Cryptographic trust certificate generated when pairing an iOS device to a PC (`iLoader`, `idevice_pair`, `pymobiledevice3`). Lets on-device tools like SideStore and StikDebug talk to `lockdownd` / `RemoteXPC` locally over a loopback VPN.
- **PPL (Page Protection Layer)** — Hardware-enforced memory protection on A12–A14+ chips separating normal kernel memory from hypervisor/PPL-owned page tables and code-signing structures. Replaced/evolved into **SPTM** on A15/M2+ (iOS 17+).
- **Procursus** — Modern, actively maintained open-source jailbreak bootstrap (`ProcursusTeam/Procursus`) used across Dopamine, palera1n, Taurine, Odyssey, and checkra1n (odysseyra1n).
- **Provisioning Profile** — Apple-signed file tying an Apple ID / Developer Certificate, App ID, device UDID, and expiration date (7 days for free Apple IDs, 1 year for paid developer certificates).

## R

- **Respring** — Restarting `SpringBoard` (the iOS Home Screen / UI shell) without rebooting the kernel. Applies tweaks quickly while preserving an active semi-untethered jailbreak.
- **Rootful Jailbreak** — Classic jailbreak model that remounts `/` as read-write and places tweaks in `/Library/MobileSubstrate/DynamicLibraries/`. Largely deprecated on iOS 15+ due to Signed System Volume (SSV).
- **RootHide** — Architecture (`roothide/Dopamine-roothide`) that randomizes the jailbreak root directory name inside `/var/containers/Bundle/Application/.jbroot-<random>` so apps scanning static paths like `/var/jb` cannot detect the jailbreak.
- **Rootless Jailbreak** — Modern iOS 15–26 standard (Dopamine, palera1n default) that leaves the sealed `/` system volume untouched and installs the entire jailbreak environment under `/var/jb`.
- **RootFS Restore / Remove Jailbreak** — Cleanly reverting jailbreak files and restoring the device to stock iOS without wiping personal data.

## S

- **Safe Mode** — Diagnostic state triggered when `SpringBoard` crashes due to a faulty tweak. Tweaks are temporarily disabled so you can open Sileo/Zebra and uninstall the culprit.
- **Semi-Jailbreak** — Hybrid environment (such as **Serotonin** and **NathanLR**) that combines TrollStore/CoreTrust and limited exploits to inject tweaks into `SpringBoard` and user apps without full kernel-level daemon injection.
- **Semi-Tethered Jailbreak** — Reboots normally into stock iOS, but requires a **computer** to re-enable the jailbreak (e.g., `checkra1n`, `palera1n`).
- **Semi-Untethered Jailbreak** — Reboots normally into stock iOS, and re-enables the jailbreak directly via an **on-device app** without a computer (e.g., `Dopamine`, `Taurine`, `unc0ver`).
- **SEP (Secure Enclave Processor)** — Dedicated hardware security co-processor handling Face ID, Touch ID, Apple Pay, and filesystem encryption keys. Downgrades require a compatible signed SEP firmware — unless bypassed by a SEP exploit like **turdus merula** (A9–A10X).
- **SHSH / SHSH2 / SHSH3 Blobs** — Cryptographically signed Apple TSS tickets saved while an iOS version is still signed, proving Apple authorized that build for your specific ECID.
- **Sideloading** — Installing `.ipa` applications onto iOS outside the official App Store using Apple Developer signing (`SideStore`, `AltStore`, `Sideloadly`, `Feather`), permanent CoreTrust signing (`TrollStore`), or EU Alternative App Marketplaces (`AltStore PAL`).
- **SparseRestore** — Backup-restore path-traversal vulnerability (`iOS 17.0–18.1.1`) enabling arbitrary file writes during partial backup restore — used by **TrollRestore** (for TrollStore on 17.0) and **Nugget**.
- **SpringBoard** — The iOS system application managing the Home Screen, Lock Screen, App Switcher, Control Center, and app launching.
- **SPTM (Secure Page Table Monitor)** — Apple's next-generation hardware/monitor-level security layer introduced on A15/M2+ devices running iOS 17+, replacing PPL and raising the bar for full kernel jailbreaks.
- **SSV (Signed System Volume)** — Introduced in iOS 15: the entire `/` root filesystem is cryptographically hashed into a Merkle tree verified at boot. Modifying `/` directly causes a boot failure (kernel panic), which is why modern jailbreaks are **rootless**.

## T

- **Tethered Jailbreak** — Historical model where the device **cannot boot at all** without being connected to a computer running the jailbreak tool.
- **Theos & Orion** — Cross-platform developer toolchain ([theos/theos](https://github.com/theos/theos)) for compiling iOS tweaks in Objective-C/Logos or pure Swift ([theos/orion](https://github.com/theos/orion)) on macOS, Linux, or Windows WSL.
- **TrollStore** — Permanent jailed `.ipa` installer ([opa334/TrollStore](https://github.com/opa334/TrollStore)) exploiting CoreTrust bugs on iOS `14.0–16.6.1`, `16.7 RC`, and `17.0`. Apps installed via TrollStore never expire, ignore the 3-app limit, and can hold root/unsandboxed entitlements.
- **TubeRepair** — Legacy iOS tweak (`cydia.bag-xml.com`) that restores video playback inside classic skeuomorphic YouTube apps (`1.0–2.2.0`) via self-hostable or community backend servers.
- **Tweak** — A modification (typically a `.dylib` + `.plist` filter packaged as a `.deb`) that hooks into iOS system components or apps to add features, customize UI, or alter behavior.
- **TXM (Trusted Execution Monitor)** — Strict Apple code-signing & dynamic-memory monitor on modern Apple Silicon (`iOS 26+`) that restricts JIT allocation, requiring updated emulator allocators cooperating with `StikDebug` automation scripts.

## U

- **UDID (Unique Device Identifier)** — Unique hardware identifier required when registering an iPhone/iPad to an Apple Developer provisioning profile or paid signing service.
- **Untethered Jailbreak** — The "holy grail" jailbreak type: persists automatically across every reboot with no app and no computer needed (e.g., `evasi0n`, `Pangu 7/8/9`, `Fugu14`, `EverPwnage`, `Carbon + iocaste`).
- **Userspace Reboot** — Soft restart of all iOS userland processes (`launchd` onward) without rebooting the XNU kernel, preserving an active semi-untethered jailbreak while cleanly reloading all daemons.

## V

- **Veteris** — Community legacy App Store client (open-source revival at [victorlobe/Veteris](https://github.com/victorlobe/Veteris)) allowing vintage `iOS 5–8` devices to browse and install archived 32-bit `.ipa` apps and games.
