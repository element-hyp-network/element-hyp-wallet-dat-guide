![Element HYP wallet backup guide](assets/element-hyp-wallet-guide-article-banner.png)

# How to Back Up Element HYP Wallet with Backup Wallet

Use the wallet menu, keep a copy on a second drive and check each file.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


Backup Wallet... in the Element HYP menu saves a copy of your wallet data to a folder you choose. Make one copy on a second drive and another somewhere outside the house. Check each copy after you make it, and write the date on it. The wallet.dat file cannot be made again if it is lost.

<!-- ARTICLE-BODY-BEGIN -->

## Back up from the wallet menu

Start the official desktop app from the <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">current Element HYP release</a> and open the wallet. Choose Backup Wallet... in the menu and pick a folder you can find again. The wallet saves a copy of the wallet data there. Do this before any install, upgrade or file change, and again after you receive new coins.

## Keep one copy on a second drive

Save one backup to a second drive and one to a place away from the computer. Keep backup drives unplugged between uses, so a fault on the computer cannot reach them. If you prefer to copy the file by hand, the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-location.md">locate the Element HYP wallet.dat file</a> lists the default data folder on every system. Copy the file; never move the original.

## Check each backup copy

Confirm that the file is on the drive and that the drive opens on another computer. Write the date on the file name or the drive label and note whether the wallet was encrypted at the time. A backup that cannot be opened is not a backup. Test a copy before you depend on it.

## Back up again after encryption or a new deposit

After you encrypt the wallet, the old backups no longer match the new encrypted wallet file. Make a fresh backup right away. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-encrypt-passphrase.md">encrypt your Element HYP wallet</a> explains how the wallet closes after encryption and asks for new backups. A backup of an encrypted wallet needs the passphrase to open.

## Moving to another computer

A fresh backup is the first step when you change computers. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-move-to-new-computer.md">move Element HYP Wallet to a new computer</a> shows how to carry the copy and open it in the Element folder. Keep the old computer's files until the new one shows the expected balance.

## FAQ

### Where should I keep my wallet.dat backup?

Keep one copy on a second drive and one away from your home, with the second drive unplugged between uses. Never store a copy in a shared folder, a chat or an email draft.

### Is a backup of an encrypted wallet useful without the passphrase?

No. The encrypt step encrypts the backup too, so the copy only opens together with the passphrase. Store the passphrase on paper, separately from the drives.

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

- [locate the Element HYP wallet.dat file](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-location.md)
- [encrypt your Element HYP wallet](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-encrypt-passphrase.md)
- [move Element HYP Wallet to a new computer](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-move-to-new-computer.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
