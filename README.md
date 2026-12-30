![Element HYP wallet.dat guide](assets/element-hyp-wallet-guide-hub-banner.png)

# Element HYP wallet.dat Guide

Find, back up and import wallet.dat, upgrade from HyperStake and fix a stuck sync.

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


> Your keys live in wallet.dat on your own computer. These guides keep that file safe.

## What this guide set covers

This repository holds 14 guides about the wallet.dat file, the move from HyperStake to Element HYP, and the sync and network checks in the desktop wallet. A wallet.dat file holds the private keys for your addresses; the coins themselves are recorded on the blockchain. That is why an old file can still hold the way to coins years later, and why the file is the one thing you must copy and protect. The guides explain the default folders on Windows, macOS and Linux, the upgrade from the HyperStake folder to the Element folder, and the rename rule that protects a new wallet file. They cover the `-rescan` and `-salvagewallet` startup options, what recovery can and cannot do, and why a forgotten passphrase has no reset.

## Guides by task

### Upgrade and wallet.dat files

- [Upgrade from HyperStake to Element HYP](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-upgrade-from-hyperstake.md) gives the backup, install, copy and settings order for the rename.
- [Fix a zero balance after the upgrade](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-zero-balance-after-upgrade.md) explains why the new wallet opens empty and how to bring the old coins into view.
- [Locate the Element HYP wallet.dat file](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-location.md) lists the default folder on Windows, macOS and Linux, including the hidden AppData folder.
- [Import an old wallet.dat into Element HYP](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-import-old-wallet-dat.md) covers the copy and rename rules and the first sync after an import.
- [Which coin is my Element HYP wallet.dat](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-identify-wallet-dat.md) shows the folder, age and local test clues that identify a file without uploading it.

### Backup, passphrase and recovery

- [Back up Element HYP Wallet with Backup Wallet](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-backup.md) shows the menu method, where to keep the copies and how to check each one.
- [Element HYP wallet.dat recovery steps](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-recovery.md) explains clean copies and the `-salvagewallet` option, and where recovery stops.
- [When the Element HYP passphrase is forgotten](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-forgot-passphrase.md) lists the real options and warns against unlock services.

### Sync, connections and a new computer

- [Fix Element HYP wallet not syncing](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-not-syncing.md) starts from the sync icon, zero peers and the block count.
- [Fix Element HYP wallet no connections](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-no-connections.md) covers firewall checks, `addnode` lines in Element.conf and port 18775.
- [Fix a wallet stuck on a block](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-stuck-on-block.md) lists the peer, restart and fresh sync steps in order.
- [Rescan missing transactions in Element HYP](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-rescan.md) shows how to start the wallet once with `-rescan` and what the option does.
- [Check Element HYP block height and peers](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-block-height.md) uses `getblockcount`, `getconnectioncount` and `getpeerinfo` in the Debug console.
- [Move Element HYP Wallet to a new computer](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-move-to-new-computer.md) gives the backup, install and copy path for a new machine.

## Common problems and quick fixes

A wallet that opens with the wrong balance is often reading the wrong file. Compare the folder in [locate the Element HYP wallet.dat file](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-location.md) with the file you copied, and check the rename rule in [import an old wallet.dat](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-import-old-wallet-dat.md).

A wallet that stays on one block with peers present needs one clean restart, then a rescan. Follow [fix Element HYP wallet not syncing](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-not-syncing.md) and [rescan missing transactions](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-rescan.md).

A wallet file that will not open at all is a recovery case, not a sync case. Stop, make copies, and read [Element HYP wallet.dat recovery steps](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-recovery.md) before you try any tool.

## Questions people ask

### Where is wallet.dat on Windows?

It sits in AppData\Roaming\Element inside your user folder. Type `%APPDATA%\Element` into the File Explorer address bar; the old HyperStake wallet used AppData\Roaming\HyperStake.

### Can I recover coins without the wallet.dat file?

No. If no copy of the file exists, the private keys are gone and no person or service can rebuild them. Keep two copies on separate drives so this never happens.

### Does the project hold a copy of my wallet?

No. The wallet keeps keys in a local wallet.dat file on your computer, with no account and no server-side recovery. The project cannot access your wallet or file.

### How do I check my block height?

Open Debug from the menu and type `getblockcount`. Compare the number with the public cryptoID explorer and run it again a few minutes later.

## How to install Element HYP

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe">element-HYP-wallet-v2.0.0.2-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `d327cc9fc378d3ef8cef497423d4752b0e103c8e65d7b2c824d67aa9d2007a76`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg">element-HYP-wallet-v2.0.0.2-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `51e92be1e9a87597ebcc5c157a03ce4d17537d4e42d9f19720b0351429141554`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Manual install:
1. Download <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip">element-HYP-wallet-v2.0.0.2-linux.zip</a>.
2. Extract the archive.
3. Open the extracted folder and start the Element HYP Wallet program inside it.

Check the download: run the command below and compare the result with `ae59e2c8e46dc47d9952cfcd93683e1220c8c7830df65fd2bba10a0c99e72b1a`.

```bash
sha256sum element-HYP-wallet-v2.0.0.2-linux.zip
```


## About and license

Element HYP Wallet is the official desktop wallet for Element (HYP), formerly HyperStake, for Windows, macOS and Linux. The repository README states the MIT/X11 license. Main repository: [Element-HYP](https://github.com/element-hyp-network/Element-HYP). This hub belongs to the same project account as the [Element HYP wallet guide](https://github.com/element-hyp-network/element-hyp-wallet-guide) and the [Element HYP staking guide](https://github.com/element-hyp-network/element-hyp-staking-guide). The project never asks for your wallet.dat file, passphrase or private keys.
