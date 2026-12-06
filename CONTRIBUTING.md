<div align="center">

[🏠 Home](README.md) · [📖 Glossary](GLOSSARY.md) · [📜 History](docs/01-HISTORY-AND-TIMELINE.md) · [📱 Compatibility](docs/02-COMPATIBILITY-MATRIX.md)

</div>

# Contributing to EverythingApplePro

Thanks for helping keep **EverythingApplePro** accurate, comprehensive, and genuinely useful for the iOS jailbreak, sideloading, and power-user community.

---

## What Makes a Great Contribution

- **Verified version & chip accuracy:** Always confirm exact iOS/iPadOS versions and SoC support (`A4`–`A19`, `M1`–`M4`) against official developer repositories, release notes, [ios.cfw.guide](https://ios.cfw.guide/), or [AppleDB](https://appledb.dev/).
- **Direct official links:** Prefer canonical upstream URLs (official GitHub repositories, official project sites, official documentation, and verified JSON source URLs) rather than third-party re-upload blogs or ad-ridden mirrors.
- **Honest status labels:** Clearly distinguish between **active**, **legacy/archived**, **semi-jailbreak**, **full jailbreak**, **jailed customization**, and **deprecated** tools. Never present a scam site or fake "online jailbreak" as legitimate.
- **Preserving history:** When a tool is superseded (for example, `StosVPN` → `LocalDevVPN`, `PojavLauncher_iOS` → `Amethyst-iOS`, or `Cydia Impactor` → `Sideloadly` / `AltStore` / `SideStore`), keep the historical entry clearly labeled rather than deleting it.

---

## How to Submit Changes

1. **Fork** the repository and create a descriptive branch:
   ```bash
   git checkout -b update/dopamine-compatibility
   ```
2. **Edit or add** content in the appropriate chapter under `docs/` (or `GLOSSARY.md` / `README.md`).
3. **Check all links and anchors:** Ensure relative links (`docs/...`, `../README.md`, `#section-anchor`) and external URLs resolve cleanly.
4. **Update dates where relevant:** If you verify new compatibility or releases, note the verification month/year.
5. **Open a Pull Request** summarizing what changed and linking the upstream release/commit/announcement as proof.

---

## Content Standards & Guardrails

- **No fake jailbreaks or paid scam sites:** Links to known survey scams, fake configuration-profile "jailbreaks," or malicious certificate resellers will be rejected.
- **No stolen/leaked private keys or malware:** Never submit raw private developer certificates, leaked Apple internal binaries, or unverified binary executables.
- **Clear risk disclosures:** Whenever documenting enterprise certificates, DNS-blocking signing workarounds, MobileGestalt edits, or downgrades, explicitly call out revoke risks, bootloop risks, and backup prerequisites.
- **Clean formatting:** Use Markdown tables, concise callouts (`> [!NOTE]`, `> [!WARNING]`, `> [!TIP]`), and consistent section navigation bars.

---

## Reporting Outdated Info or Broken Links

Found a dead link, archived repository, new jailbreak release, or newly patched exploit? Open a GitHub Issue with:

- The file path and section name
- The outdated detail or broken URL
- The official upstream reference for the correction
