# RootVault: Releases & Bug Reports

**RootVault** is a closed-source, offline-first family tree vault, Ancestry.com duplicator, record cleaner, and free-source AI genealogy researcher — built solo by a disabled U.S. Navy veteran.

🌐 Learn more & download: [veteranprepper.org — Browser Tools](https://www.veteranprepper.org/p/social-media-signature.html)
🔑 Buy a Lifetime License for Linux & Windows ($14.99, one payment): [veteranprepper.org store](https://store.veteranprepper.org/buy/rootvault)

---

## What this repository is for

This repository is **strictly for compiled RootVault releases and community feedback**. It contains **no application source code** — the source is kept private.

Use it to:

- ⬇️ **Download compiled releases** (Linux x86-64 and ARM64 portable archives, and Windows x64 MSI installer) from [Releases](https://github.com/venuspcs/rootvault/releases)
- 🐞 **File Bug Reports** — crashes, import glitches, UI issues, or anything that misbehaves
- 🖥️ **Submit Hardware & OS Compatibility Reports** — how RootVault runs on your machine
- 💡 **Request Features** — ideas for new free genealogy sources, exports, or workflow improvements

## Latest Release: v2.3.0 for Linux (7-Day Free Trial), Windows stays on v2.2.1

- **7-day free trial** with everything turned on. After that you can still view your tree and save copies of it (GEDCOM export and ZIP backup). A one-time Lifetime License turns editing, importing and research back on.
- **Linux x86-64 (regular PCs):** [RootVault-2.3.0-linux-x86_64.tar.gz](https://github.com/venuspcs/rootvault/releases/download/v2.3.0/RootVault-2.3.0-linux-x86_64.tar.gz)
- **Linux ARM64 (Raspberry Pi 5 and similar):** [RootVault-2.3.0-linux-aarch64.tar.gz](https://github.com/venuspcs/rootvault/releases/download/v2.3.0/RootVault-2.3.0-linux-aarch64.tar.gz)
- **Windows x64 Installer (v2.2.1, the newest Windows build):** [RootVault-2.2.1-win-x64.msi](https://github.com/venuspcs/rootvault/releases/download/v2.2.1/RootVault-2.2.1-win-x64.msi)
- **Checksums:** [SHA256SUMS for Linux v2.3.0](https://github.com/venuspcs/rootvault/releases/download/v2.3.0/SHA256SUMS) and [SHA256SUMS for Windows v2.2.1](https://github.com/venuspcs/rootvault/releases/download/v2.2.1/SHA256SUMS)
- **Lifetime License:** [$14.99, one payment, no subscription](https://store.veteranprepper.org/buy/rootvault). Your license key is shown on your order page after checkout. The same license key works on both Linux and Windows, and is checked on your own computer with no account needed.

**To run it:**
- **Linux:** unpack the archive, open the folder and run `./RootVault`.
- **Windows:** run `RootVault-2.2.1-win-x64.msi`, then launch **RootVault** from the Start Menu or Desktop shortcut. Upgrading from v2.2.0 keeps your existing family tree, photos, trial and license intact.

### Verify SHA-256 Checksums

**Linux:**
```bash
sha256sum -c SHA256SUMS --ignore-missing
```

**Windows (PowerShell):**
```powershell
Get-FileHash .\RootVault-2.2.1-win-x64.msi -Algorithm SHA256
```

## File a report

Pick the form that fits:

- [🐞 Bug Report](https://github.com/venuspcs/rootvault/issues/new?template=bug_report.yml)
- [🖥️ Hardware & OS Compatibility Report](https://github.com/venuspcs/rootvault/issues/new?template=hardware_report.yml)
- [💡 Feature Request](https://github.com/venuspcs/rootvault/issues/new?template=feature_request.yml)

Or start from the [issue chooser](https://github.com/venuspcs/rootvault/issues/new/choose).

**Tip:** Use the in-app **Report Bug** button in the top bar or About tab — it copies your build version, OS, architecture, and runtime diagnostics to your clipboard and opens the issue chooser in your browser (with zero background network calls or telemetry). Please remove any personal information before posting.

## What happens next

Every report is reviewed. When an issue is fixed, we'll comment on it with the fix and the release it shipped in, then close it. Thank you for helping make RootVault better — and if you spot any more problems, feel free to reopen the issue.
