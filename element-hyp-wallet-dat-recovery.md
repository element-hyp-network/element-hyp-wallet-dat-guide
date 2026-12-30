![Element HYP wallet.dat recovery guide](assets/element-hyp-wallet-guide-article-banner.png)

# Element HYP wallet.dat Recovery: What Works and What Does Not

Safe steps for a damaged wallet file and the limits nobody can cross.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


If a wallet.dat file will not open, work on copies only. First try a clean backup of the same file, then try the built-in `-salvagewallet` option, which attempts to recover private keys from a corrupt wallet.dat. When the file is simply not from HyperStake or Element HYP, no repair will make it belong to this chain. Nobody can rebuild a lost file from nothing.

<!-- ARTICLE-BODY-BEGIN -->

## How a wallet.dat file gets damaged

A disk fault, a failed copy, a drive removed during a write or a file from another coin can stop a wallet from loading. The original file may still be fine in another copy. Start by installing the official wallet from the <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">current Element HYP release</a> and closing it fully before you touch any file.

## Try a clean backup copy first

If you made backups, test a copy from a different drive. Put the copy in the Element folder as `wallet.dat` and start the wallet. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-backup.md">back up Element HYP Wallet with Backup Wallet</a> explains how to make and check new copies. A copy that opens with the expected balance is your best path.

## Run -salvagewallet on a copy

The wallet has a startup option named `-salvagewallet`, described as "Attempt to recover private keys from a corrupt wallet.dat". Use it only on a copy, and only on your own computer. If the salvage run opens the wallet, make a new backup straight away and keep the original copies aside. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-import-old-wallet-dat.md">import an old wallet.dat into Element HYP</a> shows the copy and rename steps around this attempt.

## When the file belongs to another coin

An old wallet.dat can belong to a different coin, and the wallet will report an error or show no matching transactions. Put the wallet's own file back and check the file with the folder and age clues. Never upload the file to a website or send it to a person who offers to check it.

## Keep the file away from recovery services

Any service that asks for your wallet.dat, its passphrase or a fee is a risk. The file holds the private keys for your addresses, so anyone who has it can spend the coins. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-scams.md">spot Element HYP wallet scams</a> lists the patterns.

A forgotten passphrase is a separate problem; the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-forgot-passphrase.md">when the Element HYP passphrase is forgotten</a> covers it.

## FAQ

### Is wallet.dat recovery always possible?

No. If the private keys are missing from every copy, no tool or person can restore the coins. Recovery works only when enough of the key data survives in a copy you still hold.

### Can the project recover my file?

No. The project cannot access your wallet, your passphrase or your file. Keep your copies local and private.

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

- [import an old wallet.dat into Element HYP](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-import-old-wallet-dat.md)
- [back up Element HYP Wallet with Backup Wallet](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-backup.md)
- [when the Element HYP passphrase is forgotten](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-forgot-passphrase.md)
- [spot Element HYP wallet scams](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-scams.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
