<div align="center">

[Home](../README.md) · [← 10 Troubleshooting & Safety](10-TROUBLESHOOTING-AND-SAFETY.md) · **11 Dev & Security Research** · [12 Legacy iOS Survival →](12-LEGACY-IOS-SURVIVAL-GUIDE.md) · [Glossary](../GLOSSARY.md)

</div>

# Chapter 11 — Tweak Development, Reverse Engineering & iOS Security Research

Ready to go beyond installing tweaks and start **building your own tweaks, inspecting live iOS apps, reversing Apple firmware, and exploring XNU internals**? This chapter covers the complete modern 2026 developer & security-research toolchain.

---

## 1. Building iOS Tweaks (`Theos`, `Logos` & `Orion`)

| Tool | Language | Official Link | Purpose |
|---|---|---|---|
| **[Theos](https://github.com/theos/theos)** | Objective-C / C / C++ / Swift | [theos/theos](https://github.com/theos/theos) · [theos.dev](https://theos.dev/) | Cross-platform build toolchain (macOS, Linux, Windows WSL) for compiling iOS tweaks, PreferenceBundles, CLI tools, and `.deb` packages. |
| **[Orion](https://github.com/theos/orion)** | **Pure Swift** | [theos/orion](https://github.com/theos/orion) | Official Theos Swift hooking framework — write clean modern Swift tweaks without Objective-C boilerplate. |
| **[ldid (Procursus)](https://github.com/ProcursusTeam/ldid)** | CLI Utility | [ProcursusTeam/ldid](https://github.com/ProcursusTeam/ldid) | Link Identity Editor — inject pseudo-signatures and custom XML entitlements directly into Mach-O binaries. |

### Modern Rootless & RootHide Theos `Makefile` Example
```makefile
# Build for modern Rootless (/var/jb) — Dopamine 3 / palera1n
THEOS_PACKAGE_SCHEME = rootless
# Or uncomment for RootHide:
# THEOS_PACKAGE_SCHEME = roothide

TARGET := iphone:clang:latest:15.0
INSTALL_TARGET_PROCESSES = SpringBoard

include $(THEOS)/makefiles/common.mk

TWEAK_NAME = MyFirstTweak
MyFirstTweak_FILES = Tweak.x
MyFirstTweak_CFLAGS = -fobjc-arc

include $(THEOS_MAKE_PATH)/tweak.mk
```

### Minimal Logos Hook (`Tweak.x`)
```objc
#import <UIKit/UIKit.h>

%hook SBHomeScreenViewController
- (void)viewDidAppear:(BOOL)animated {
    %orig;
    NSLog(@"[MyFirstTweak] Home Screen appeared!");
}
%end
```
Compile and deploy straight to a jailbroken iPhone over USB/Wi-Fi SSH:
```bash
export THEOS_DEVICE_IP=127.0.0.1
export THEOS_DEVICE_PORT=2222   # paired with: iproxy 2222 44
make package install
```

---

## 2. Runtime Inspection & Dynamic Analysis

| Tool | Purpose | Official Link |
|---|---|---|
| **[Frida](https://github.com/frida/frida)** | Dynamic instrumentation toolkit — inject JavaScript hooks into live iOS processes to trace Objective-C/Swift methods, dump memory, and inspect network/crypto calls | [frida/frida](https://github.com/frida/frida) |
| **[Objection](https://github.com/sensepost/objection)** | High-level Frida-powered mobile runtime explorer (Keychain dumping, SSL pinning analysis, plist/SQLite browsing, class hooking) | [sensepost/objection](https://github.com/sensepost/objection) |
| **[FLEX](https://github.com/FLEXTool/FLEX) & [FLEXing](https://github.com/NSExceptional/FLEXing)** | In-app visual UI hierarchy inspector, live Objective-C object browser, heap explorer, and network logger right on the iPhone screen! | [FLEXTool/FLEX](https://github.com/FLEXTool/FLEX) · [FLEXing](https://github.com/NSExceptional/FLEXing) |
| **`lldb` + `debugserver`** | Full native ARM64 debugger for stepping through assembly instructions, setting watchpoints, and analyzing crashes | Included in Xcode / Procursus |

```bash
# Quick Frida examples over USB
frida-ps -Ua                                         # List running iOS apps
frida-trace -U -f com.example.app -m "*[*Login* *]"  # Trace Obj-C methods matching Login
```

---

## 2.5. FairPlay IPA Decryption & Personal App Archival (Research / DIY Injection)

App Store binaries are encrypted with Apple's **FairPlay DRM** (`LC_ENCRYPTION_INFO_64`) on disk and decrypted in RAM by the kernel when launched. Security researchers and power users building their own tweaked IPAs (e.g., injecting `YTLite` or `BHTwitter` into an app they legally downloaded from the App Store) decrypt their own installed binaries on a jailbroken or TrollStore device:

| Tool | Environment | Official Repo | How It Works |
|---|---|---|---|
| **[TrollDecrypt](https://github.com/donato-fiore/TrollDecrypt)** | **TrollStore** (`14.0–17.0`, no JB needed!) | [donato-fiore/TrollDecrypt](https://github.com/donato-fiore/TrollDecrypt) | One-tap on-device GUI that dumps a clean decrypted `.ipa` from any app you installed from the App Store. |
| **[frida-ios-dump](https://github.com/AloneMonkey/frida-ios-dump)** | Jailbroken + Frida (`macOS`/`Linux`/`Windows`) | [AloneMonkey/frida-ios-dump](https://github.com/AloneMonkey/frida-ios-dump) | Attaches via Frida over USB (`iproxy`) to dump decrypted Mach-O binaries & package them directly into an `.ipa`. |
| **[bagbak](https://github.com/ChiChou/bagbak)** | Jailbroken + Frida *(archived)* | [ChiChou/bagbak](https://github.com/ChiChou/bagbak) | Frida-based dumper that also decrypts embedded App Extensions & Watch plugins. |
| **Apple XNU Source** | Reference | [apple-oss-distributions/xnu](https://github.com/apple-oss-distributions/xnu) | Official open-source XNU kernel for studying Mach-O loading & sandbox internals. |

---

## 3. Firmware Extraction & Binary Reverse Engineering

| Tool | Purpose | Official Link |
|---|---|---|
| **[blacktop/ipsw](https://github.com/blacktop/ipsw)** *(Essential!)* | The modern iOS/macOS research Swiss-army knife: download IPSWs/OTAs, extract & decompress `kernelcache`, split `dyld_shared_cache`, diff entitlements between iOS builds, dump Objective-C/Swift headers, and disassemble Mach-O binaries! | [blacktop/ipsw](https://github.com/blacktop/ipsw) |
| **Ghidra / IDA Pro / Binary Ninja / Hopper** | Static disassemblers & decompilers for reversing ARM64 Mach-O executables, XNU kexts, and private frameworks | [ghidra-sre.org](https://ghidra-sre.org/) |
| **`otool` / `nm` / `codesign`** | Native macOS/LLVM CLI tools to inspect Mach-O load commands (`LC_LOAD_DYLIB`), symbols, and code-signing entitlements | Xcode Command Line Tools |
| **Apple Open Source (XNU)** | Official Apple-published XNU kernel & Darwin userland source releases for studying memory/sandbox internals | [github.com/apple-oss-distributions](https://github.com/apple-oss-distributions) |

```bash
# Practical blacktop/ipsw research commands
ipsw download ipsw --device iPhone16,2 --latest         # Fetch latest IPSW
ipsw kernel dec kernelcache.release.iphone16            # Decompress XNU kernelcache
ipsw mach-o info --ent TargetBinary                     # Dump Mach-O entitlements
ipsw dyld objc dyld_shared_cache_arm64e --class SpringBoard  # Inspect private Obj-C headers
```

---

## 4. Low-Level BootROM, SEP & Hardware Research

| Tool / Program | Scope | Official Link |
|---|---|---|
| **[gaster](https://github.com/0x7ff/gaster)** | Clean `checkm8` pwned-DFU utility & AES GID key decryption tool for AP/SEP firmware analysis (A5–A11) | [0x7ff/gaster](https://github.com/0x7ff/gaster) |
| **[SSHRD_Script](https://github.com/verygenericname/SSHRD_Script)** | Boots a custom `checkm8` SSH RAMDisk on A7–A11 devices for filesystem inspection, onboard SHSH extraction, and bootchain testing | [verygenericname/SSHRD_Script](https://github.com/verygenericname/SSHRD_Script) |
| **[pymobiledevice3](https://github.com/doronz88/pymobiledevice3)** | Deep programmatic access to `lockdownd`, `RemoteXPC`, `syslog`, `diagnostics`, `pcapd`, and Apple DDI services on iOS 17–26 | [doronz88/pymobiledevice3](https://github.com/doronz88/pymobiledevice3) |
| **Apple Security Research Device (SRD)** | Apple's official special-fused research iPhone granting SSH shell, custom kernel execution, and elevated entitlements for responsible vulnerability research | [security.apple.com](https://security.apple.com/research-device/) |

---

<div align="center">

[Home](../README.md) · [← 10 Troubleshooting & Safety](10-TROUBLESHOOTING-AND-SAFETY.md) · [Next: 12 Legacy iOS Survival →](12-LEGACY-IOS-SURVIVAL-GUIDE.md)

</div>
