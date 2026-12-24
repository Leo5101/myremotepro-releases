# MyRemotePro — Security & Offline Architecture Whitepaper

> **中文重點摘要**：MyRemotePro 是專為網路工程師與企業內網維運打造的 **100% 離線優先（Air-Gapped Ready）** 終端機管理工具。本文件公開說明本產品的零遙測／零雲端保證、真實加密參數（`Argon2id` + `AES-256-GCM` + `zeroize`）、本地分檔 Atomic JSON 儲存、`TOFU known_hosts` 防中間人機制、沙盒化 Mini TFTP/HTTP 檔案伺服器，以及**可供網工親自用 Windows Firewall 驗證「零外網連線」的實測步驟**。

**Document Version**: 1.0 (App Baseline: `v0.1.9`)  
**Last Updated**: 2026-12-23

---

## 1. Zero Telemetry & Zero Cloud Guarantee

MyRemotePro is built on a simple security principle: **your infrastructure credentials and terminal output never leave your machine.**

- **No Cloud Sync**: There are no user accounts, no cloud vaults, and no hosted relays.
- **No Telemetry / No Analytics**: `Cargo.toml` and `package.json` contain zero analytics, crash-reporting, or tracking SDKs.
- **Air-Gapped Ready**: Every feature — including vault unlocking, session management, batch inspection, output diff, log search, and future Ed25519 license verification — operates **100% offline** with no phone-home requirement.
- **Network Traffic Scope**: The only network sockets MyRemotePro opens are the ones you explicitly trigger (SSH2, SFTP, Telnet, TCP port checks, ICMP ping via NetTools, or user-started local Mini TFTP / HTTP servers).

---

## 2. Cryptographic Vault Design

All saved credentials are protected by a user-chosen **Master Password** rather than OS-locked opaque blobs, enabling secure portable usage across machines without cloud dependency.

### 2.1 Key Derivation (`Argon2id`)
Implemented in `crates/myremotepro-core/src/crypto/vault.rs`:
- **Algorithm**: `Argon2id` (`Version::V0x13`)
- **Production Cost Parameters**:
  - Memory: `65,536 KiB` (**64 MiB**)
  - Iterations: `3`
  - Parallelism: `1`
  - Output Key Length: `256 bits` (32 bytes)
- **Salt**: Fresh cryptographically random **16-byte** salt generated via OS CSPRNG (`OsRng`), stored per workspace alongside KDF parameters in `vault.meta.json`.

### 2.2 Authenticated Encryption (`AES-256-GCM`)
- **Cipher**: `AES-256-GCM` (AEAD)
- **Nonce**: Fresh random **96-bit (12-byte)** nonce per encrypted secret via `OsRng`
- **AAD Binding**: Associated Authenticated Data binds each ciphertext to its owning record context, preventing silent ciphertext swapping between entries.
- **Cross-Machine Portability**: Moving the data directory (e.g., Portable `data/` folder) to another workstation requires only your Master Password to unlock.

### 2.3 Memory Hygiene & Redaction
- Derived master keys (`MasterKey`) derive `Zeroize` + `ZeroizeOnDrop` so key material is wiped from memory on drop.
- Decrypted secrets are returned inside `Zeroizing<String>` buffers.
- All secret-bearing types mask their `std::fmt::Debug` output as `[REDACTED]`, preventing accidental leakage into logs or error messages.
- Interactive terminal credential prompts (`login as:` / `password:`) and one-time overrides stay strictly in memory and are never written to disk.

---

## 3. Local Storage, Integrity & Portable Isolation

MyRemotePro persists configuration in human-inspectable split JSON files with explicit schema versioning (`schema_version`):

- `connections.json` — Tree folders, sessions, inheritance flags, environment tags
- `credentials.json` — Shared Credential Vault entries (ciphertexts only)
- `buttons.json` — Custom Button Bar sets
- `highlights.json` — Keyword Highlighting rulesets
- `settings.json` — Global preferences, shortcuts, layouts, snippets
- `vault.meta.json` — Argon2id KDF parameters and salt
- `known_hosts.json` — TOFU SSH host-key SHA-256 fingerprints

**Atomic Write Protection**: Every write goes to a temporary file, calls `sync_all()` to flush to disk, creates a `.bak` backup of the previous file, and atomically replaces the target file — reducing corruption risk during unexpected power loss or crashes.

**Portable Mode**: When `portable.flag` or a `data/` directory sits beside `MyRemotePro.exe` (or when `MYREMOTEPRO_DATA_DIR` is set), all workspace files remain self-contained in that folder with zero writes to `%APPDATA%`.

---

## 4. SSH Host-Key Verification (TOFU) & Protocol Safety

- **TOFU `known_hosts.json`**: On first SSH connection, MyRemotePro computes the OpenSSH-style `SHA256:...` fingerprint of the server's public key and prompts the user (`Accept Once`, `Accept & Save`, or `Reject`).
- **MITM Mismatch Interception**: If a previously saved host presents a different fingerprint, connection is intercepted with a prominent mismatch warning before any authentication credentials are sent.
- **Legacy Device Support (Opt-In)**: Support for older network gear (including 1024-bit RSA host keys via `russh 0.54` and optional per-folder/per-node `Allow Legacy SSH Algorithms`) is explicitly configurable so modern hosts keep modern defaults.
- **Clean Logging**: Keyword Highlighting renders ANSI color solely in the terminal display pipeline; Auto-Logging writes clean, uncolored plain text to `.log` files.

---

## 5. Production Guardrails & Local Server Sandboxing

- **Session Lock**: Read-only lock blocks keyboard input, paste, Button Bar actions, and Broadcast commands to prevent accidental edits on production consoles.
- **Multi-line Paste Confirmation & Slow Paste**: Previews multi-line pastes with line count and optional per-line/per-char pacing + mid-paste `Stop`.
- **Environment Banners**: Inheritable `PROD` / `DR` / `LAB` tab colors and top warning banners.
- **Mini TFTP / HTTP File Server Sandboxing**: Strictly confined to the user-selected root directory; blocks `..` traversal, absolute paths, and terminates cleanly when stopped or on application exit.
- **Safe Inventory Export**: CSV / JSON inventory exports strip all passwords, ciphertexts, and credential references.

---

## 6. Verify Zero Outbound Traffic Yourself (Windows Firewall)

Don't take our word for it — verify with Windows Firewall that MyRemotePro makes **zero** connections to the public internet while continuing to manage all your lab/internal RFC1918 devices normally.

Run in an **elevated PowerShell** (replace the exe path with your actual path):

```powershell
$exe = "C:\Path\To\MyRemotePro-Portable\MyRemotePro.exe"

# 1. Block all outbound connections to non-private (public internet) IP ranges
New-NetFirewallRule -DisplayName "MyRemotePro - Block Public Outbound" `
  -Direction Outbound -Program $exe -Action Block -Profile Any `
  -RemoteAddress @(
    "0.0.0.0-9.255.255.255",
    "11.0.0.0-100.63.255.255",
    "100.128.0.0-126.255.255.255",
    "128.0.0.0-169.253.255.255",
    "169.255.0.0-172.15.255.255",
    "172.32.0.0-192.167.255.255",
    "192.169.0.0-255.255.255.255"
  )
```

Expected result:
- Unlocking the vault, managing connections, SSH/Telnet/Serial/SFTP to RFC1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) and loopback (`127.0.0.1`) work 100% identically.
- Zero blocked-outbound alerts or broken features appear in Event Viewer / Firewall logs.

To remove the test rule afterwards:
```powershell
Remove-NetFirewallRule -DisplayName "MyRemotePro - Block Public Outbound"
```

---

## 7. Zero Vendor Lock-In Commitment

Your data belongs to you:
- Workspace data is stored locally in documented split JSON files encrypted with standard `Argon2id` + `AES-256-GCM`.
- Safe inventory export (CSV / JSON) is always available.
- Prior to commercial GA release (Stage 2), MyRemotePro will publish a standalone **MIT-licensed escape-hatch decryption script** enabling full credential recovery with your Master Password independent of the desktop application.
- Every public binary release is accompanied by **SHA-256 checksums** and a **VirusTotal scan link**.
