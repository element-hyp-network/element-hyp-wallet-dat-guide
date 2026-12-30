![Element HYP new computer guide](assets/element-hyp-wallet-guide-article-banner.png)

# How to Move Element HYP Wallet to a New Computer

Back up on the old computer, install on the new one and copy wallet.dat across.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


To move Element HYP Wallet to a new computer, make a fresh backup of wallet.dat on the old computer, install release v2.0.0.2 on the new one, copy wallet.dat into the Element folder and let the new wallet sync. Keep the old computer untouched until the new one shows your addresses and balance. Copy the file; never move the original.

<!-- ARTICLE-BODY-BEGIN -->

## Make a fresh backup on the old computer

Open the old wallet and choose Backup Wallet... from the menu. Save the copy to a USB drive and a second place. If you prefer the manual path, the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-backup.md">back up Element HYP Wallet with Backup Wallet</a> shows how to check that each copy opens. Close the old wallet before you copy anything.

## Install Element HYP on the new computer

Get the correct file for the new system from the official page and <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">download the current Element HYP release</a>. Run the installer and start the wallet once so it creates its data folder. Close the wallet completely before you place the old wallet.dat in that folder. The same release works on Windows, macOS and Linux.

## Copy wallet.dat into the Element folder

On the new computer, open the Element data folder and put a copy of wallet.dat there with the exact name `wallet.dat`. If the folder already holds a wallet.dat, rename that file instead of deleting it. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-location.md">locate the Element HYP wallet.dat file</a> gives the folder path on each system.

The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-import-old-wallet-dat.md">import an old wallet.dat into Element HYP</a> covers passwords and the rename rules in more detail.

## Let the new computer sync and check the balance

Open the wallet and leave it online until the sync icon reads "Up to date". The balance can look lower before the sync finishes. When your addresses and coins appear, make a new backup on the new computer and keep the old computer's files for a while longer. If transactions are missing, start the wallet once with `-rescan`.

## Keep only one main wallet

You can run the wallet on more than one computer, but each copy needs its own sync, and copying wallet files between computers is how coins get lost. Use one computer as the main wallet and keep backup copies on drives, not as live wallets. If you must run two wallets, write down which file is current.

## FAQ

### Can I run Element HYP on more than one computer?

Yes, but each copy needs its own sync, and moving wallet files between computers is how coins get lost. Keep one main wallet unless you know why you need another.

### Do I need to remove the old wallet from the old computer?

No. Keep the old computer's wallet and backups until the new computer shows the expected balance. Removing it later is your choice, not a required step.

<!-- ARTICLE-BODY-END -->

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


## Related guides

- [back up Element HYP Wallet with Backup Wallet](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-backup.md)
- [locate the Element HYP wallet.dat file](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-location.md)
- [import an old wallet.dat into Element HYP](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-import-old-wallet-dat.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
