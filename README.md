# RootVault: Releases & Bug Reports

**RootVault** is a closed-source, offline-first family tree vault, Ancestry.com duplicator, record cleaner, and free-source AI genealogy researcher — built solo by a disabled U.S. Navy veteran.

🌐 Learn more & download: [veteranprepper.org — Browser Tools](https://www.veteranprepper.org/p/social-media-signature.html)
🔑 Buy a Lifetime License for Linux ($14.99, one payment): [Guides and Gadgets store](https://guides.veteranprepper.org/b/9NpgB)

---

## What this repository is for

This repository is **strictly for compiled RootVault releases and community feedback**. It contains **no application source code** — the source is kept private.

Use it to:

- ⬇️ **Download compiled releases** (Linux x86-64 and ARM64 portable archives, and a Windows x64 MSI) from [Releases](https://github.com/venuspcs/rootvault/releases)
- 🐞 **File Bug Reports** — crashes, import glitches, UI issues, or anything that misbehaves
- 🖥️ **Submit Hardware & OS Compatibility Reports** — how RootVault runs on your machine
- 💡 **Request Features** — ideas for new free genealogy sources, exports, or workflow improvements

## Latest Release for Linux: v2.2.0 (7-Day Free Trial)

- **Free for 7 days** with everything turned on. After that you can still view your tree and save copies of it (GEDCOM export and ZIP backup). A one-time Lifetime License turns editing, importing and research back on.
- **Linux x86-64 (regular PCs):** [RootVault-2.2.0-linux-x86_64.tar.gz](https://github.com/venuspcs/rootvault/releases/download/v2.2.0/RootVault-2.2.0-linux-x86_64.tar.gz)
- **Linux ARM64 (Raspberry Pi 5 and similar):** [RootVault-2.2.0-linux-aarch64.tar.gz](https://github.com/venuspcs/rootvault/releases/download/v2.2.0/RootVault-2.2.0-linux-aarch64.tar.gz)
- **Checksums:** [SHA256SUMS](https://github.com/venuspcs/rootvault/releases/download/v2.2.0/SHA256SUMS)
- **Lifetime License:** [$14.99, one payment, no subscription](https://guides.veteranprepper.org/b/9NpgB). Your key is checked on your own computer, with no account needed.

**To run it:** unpack the archive, open the folder and run `./RootVault`.

## Windows: v2.1.0

- **Windows x64 Installer:** [RootVault-2.1.0-win-x64.msi](https://github.com/venuspcs/rootvault/releases/download/v2.1.0/RootVault-2.1.0-win-x64.msi)
- **Checksums:** [SHA256SUMS.txt](https://github.com/venuspcs/rootvault/releases/download/v2.1.0/SHA256SUMS.txt)
- License keys do not work in version 2.1.0.

### Verify SHA-256 Checksums

**Linux:**
```bash
sha256sum -c SHA256SUMS --ignore-missing
```

**Windows (PowerShell):**
```powershell
Get-FileHash .\RootVault-2.1.0-win-x64.msi -Algorithm SHA256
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
