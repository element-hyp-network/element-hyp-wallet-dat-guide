![Element HYP identify wallet.dat guide](assets/element-hyp-wallet-guide-article-banner.png)

# Which Coin Is My Element HYP wallet.dat?

Clues to check on your own computer before you open an old wallet file.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


A wallet.dat file can belong to any coin. To judge whether it is from HyperStake or Element HYP, look at where it came from, check its age and match it with a wallet folder named HyperStake or Element. Never upload the file anywhere to find out. When the clues fit, open a copy in a clean Element HYP install.

<!-- ARTICLE-BODY-BEGIN -->

## Clues from the folder and the file date

A file found inside a folder named HyperStake or Element is a good sign for this project. Check the file date and the date of the folder around it. Files from 2014 to 2021 are likely candidates for HYP. If the file sits inside a whole old HyperStake install, handle it as an upgrade rather than a single-file import.

## Files from 2014 to 2021 that match HYP

Element HYP comes from HyperStake, and the wallet has kept the wallet.dat format through the rename. A file from the HyperStake years can still hold your keys. Install the official desktop wallet from the <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">current Element HYP release</a> and test a copy of the file.

The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-import-old-wallet-dat.md">import an old wallet.dat into Element HYP</a> shows the copy rules for a clean install.

## Never upload the file to identify it

A wallet.dat file holds the private keys for your addresses. Anyone who has the file, and its passphrase when encrypted, can spend the coins. Do not upload it to a website, a scanner or a chat, and do not send it to a person who offers to check it. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-scams.md">spot Element HYP wallet scams</a> explains why such offers appear.

## Test a copy in a clean Element HYP install

Put a copy in the Element folder as `wallet.dat` and let the wallet load it. When the file belongs to this project, the wallet syncs and shows the matching addresses and transactions. When the wallet reports an error on load, put its own file back and follow the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-recovery.md">Element HYP wallet.dat recovery steps</a> on another copy. The original file stays untouched.

## FAQ

### Can I upload my wallet.dat to find out which coin it is?

No. Any upload sends your private keys to another computer. Use the folder name, the file date and a local test on a copy instead.

### What if the file belongs to another coin?

The wallet reports an error or shows no matching transactions. Put the wallet's own file back, keep the unknown file safe and do not send it to anyone.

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
- [Element HYP wallet.dat recovery steps](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-recovery.md)
- [spot Element HYP wallet scams](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-scams.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
