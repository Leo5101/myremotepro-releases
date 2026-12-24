# MyRemotePro Releases & Community

Official download hub, changelogs, security verification info, and issue tracker for **MyRemotePro** — the offline-first terminal workspace for network engineers.

> **Why is source code private?** MyRemotePro is a commercial indie desktop app (similar to MobaXterm / SecureCRT). We earn trust through **zero telemetry**, **verifiable offline operation**, **code signing** (for GA releases), **public SHA-256 + VirusTotal scans**, and a **MIT-licensed standalone decryption escape script** (releasing prior to v1.0 GA).

## Latest Release (`v0.1.10`)
| Platform | File | Size | Status |
| :--- | :--- | :--- | :--- |
| Windows x64 (Portable) | `MyRemotePro-Portable-v0.1.10-win-x64.zip` | 5.98 MB ZIP | 60-Day Unsigned Preview (Expires `2027-02-22`) |
| macOS Universal | Coming soon | — | Planned |
| Linux AppImage / `.deb` | Coming soon | — | Planned |

> **Preview Evaluation Policy**: Like an EAP build, this preview unlocks all features for **60 days** for lab evaluation and feedback. When the preview expires, **your connections, encrypted vault, and session logs are never locked** — you can export your data or transition directly to the official Free (unlimited sessions) or Pro build.
>
> **Unsigned Preview Notice**: During Stage 1 validation, this Windows binary is not yet code-signed. We recommend evaluating in a lab VM first, verifying SHA-256 / VirusTotal below, and blocking public outbound traffic via Windows Firewall (see `SECURITY_WHITEPAPER.md`). Formal Windows Code Signing and macOS Notarization will be added for v1.0 GA.

## Verify Integrity
- **SHA-256 (`MyRemotePro-Portable-v0.1.10-win-x64.zip`)**: `992eeab869b2cda2e36a7cd6f3431b1e19d72a1ee3d6db39f00c43a1f480e607`
- **SHA-256 (`MyRemotePro.exe`)**: `43d762aad2884ae6b7171e65044e668a92242b35eb0b195320d931ee5105b23b` (also in `SHA256SUMS.txt`)
- **VirusTotal Scan (`MyRemotePro.exe`)**: https://www.virustotal.com/gui/file/43d762aad2884ae6b7171e65044e668a92242b35eb0b195320d931ee5105b23b
- **VirusTotal Scan (`MyRemotePro-Portable-v0.1.10-win-x64.zip`)**: https://www.virustotal.com/gui/file/992eeab869b2cda2e36a7cd6f3431b1e19d72a1ee3d6db39f00c43a1f480e607

## Verify Zero Outbound Traffic
Block `MyRemotePro.exe` from reaching public IPs in Windows Firewall — see `SECURITY_WHITEPAPER.md` for copy-paste PowerShell rules.

## Support & Feedback
- Bug reports & device compatibility: open an Issue in this repo (never paste real IPs, credentials, or logs!).
- Feature requests: start a Discussion.
