# 🛡️ Slow-Shield (`slow-shield-dist`) — Layer 7.5 Velocity Governor & Argon2id Timing Equalizer

[![Release](https://img.shields.io/badge/Release-v0.2.0-brightgreen.svg)](https://github.com/rmediatech/slow-shield-dist/releases/tag/v0.2.0)
[![Provenance](https://img.shields.io/badge/Provenance-GPG%20Signed%20(4E428019A109578B)-blueviolet.svg)](SOVEREIGN_RELEASE_KEY.asc)
[![Platform](https://img.shields.io/badge/Platform-Linux%20(Static%20Linux%20x86__64)-blue.svg)](https://github.com/rmediatech/slow-shield-dist/releases)
[![Zero-Cloud](https://img.shields.io/badge/Privacy-100%25%20Zero--Cloud-success.svg)](https://rmediatech.com)

> **Distribution Hub:** Official Pre-Compiled Static Linux Binaries & Cryptographic Signatures  
> **Source Custody:** Proprietary core (`rmediatech/slow-shield`) • Compiled binary freely downloadable & verifiable  
> **What It Does:** Constant-time Argon2id timing equalization (blinds username enumeration), cross-IP account-velocity governance, and residential-proxy swarm simulation. *(Pair with [`propylea`](https://github.com/rmediatech/propylea), [`phylax`](https://github.com/rmediatech/phylax), and [`bastion-dist`](https://github.com/rmediatech/bastion-dist) for full web/TLS/L3-L7 website defense.)*

---

## ⚡ 1. Download, Verify & Install (Linux `x86_64`)

```bash
mkdir -p /tmp/slow-shield-install && cd /tmp/slow-shield-install

# 1. Download the static binary, checksums, and GPG signature
curl -fsSLO https://github.com/rmediatech/slow-shield-dist/releases/download/v0.2.0/slow-shieldd-0.2.0-x86_64-unknown-linux-musl
curl -fsSLO https://github.com/rmediatech/slow-shield-dist/releases/download/v0.2.0/SHA256SUMS
curl -fsSLO https://github.com/rmediatech/slow-shield-dist/releases/download/v0.2.0/SHA256SUMS.asc
curl -fsSLO https://raw.githubusercontent.com/rmediatech/slow-shield-dist/main/SOVEREIGN_RELEASE_KEY.asc

# 2. Verify cryptographic provenance (RMediaTech Key: 4E428019A109578B)
gpg --import SOVEREIGN_RELEASE_KEY.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum -c SHA256SUMS

# 3. Install to PATH (or ~/.local/bin for non-root)
chmod +x slow-shieldd-0.2.0-x86_64-unknown-linux-musl
sudo mv slow-shieldd-0.2.0-x86_64-unknown-linux-musl /usr/local/bin/slow-shieldd
```

*(Non-root users can `mkdir -p ~/.local/bin && mv slow-shieldd-0.2.0-x86_64-unknown-linux-musl ~/.local/bin/slow-shieldd`.)*

---

## 🚀 2. Quickstart Usage

```bash
# View all commands and flags
slow-shieldd --help

# 1. Benchmark constant-time Argon2id equalization latency
slow-shieldd bench --iterations 5

# 2. Simulate a distributed residential-proxy credential-stuffing swarm
slow-shieldd simulate-swarm --target "admin@example.com" --attempts 12

# 3. Run the standalone monitor daemon
slow-shieldd daemon --listen 127.0.0.1:8089
```

---

## 🛡️ 3. Full Website Protection Stack

`slow-shieldd` is the Layer 7.5 credential-velocity & timing-equalization component. To protect a public website or web server end-to-end:
1. **[`bastion-dist`](https://github.com/rmediatech/bastion-dist)** — L3/L4/L7 firewall & packet shield.
2. **[`propylea`](https://github.com/rmediatech/propylea)** — TLS reverse proxy & outer perimeter gateway.
3. **[`phylax`](https://github.com/rmediatech/phylax)** — In-process Layer 7 WAF, bot tarpit & PoW defense.
4. **`slow-shieldd`** — Cross-IP login velocity & Argon2id timing equalizer.


---

## 🛡️ License & Provenance

Dual-licensed under [MIT](LICENSE-MIT) OR [Apache-2.0](LICENSE-APACHE). Copyright © 2026 RMediaTech LLC. Cryptographically sealed by RMediaTech LLC (`4E428019A109578B`).
