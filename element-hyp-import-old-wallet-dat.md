![Element HYP old wallet.dat import guide](assets/element-hyp-wallet-guide-article-banner.png)

# How to Import an Old wallet.dat into Element HYP

Check the file, work on a copy and open it in the Element folder.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


To import an old wallet.dat, first work out whether it comes from HyperStake or Element HYP. Copy the file twice, never touch the original, place one copy in the Element data folder with the exact name wallet.dat and start release v2.0.0.2. Let the wallet sync before you judge the balance. Never upload the file to find out what it is.

<!-- ARTICLE-BODY-BEGIN -->

## Work out whether the file is HYP first

A folder named HyperStake or Element is a good sign, and files from 2014 to 2021 are likely candidates. A whole old HyperStake install is better handled as an upgrade. When you only have the file and do not know its coin, use the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-identify-wallet-dat.md">which coin a wallet.dat belongs to</a> before you open anything. Do not guess and do not send the file anywhere.

## Copy the file twice and keep the original

Copy wallet.dat to two places and keep the original untouched. One copy goes into the Element folder for the test; the second stays on a different drive. Start from a clean install of the official desktop wallet in the <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">current Element HYP release</a>. These copies are your safety net if anything goes wrong.

## Place the copy in the Element folder

Close the wallet completely. Copy your file into the Element data folder and rename the copy to exactly `wallet.dat`. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-location.md">locate the Element HYP wallet.dat file</a> lists the folder path for Windows, macOS and Linux. If a wallet.dat already sits there, rename that file instead of deleting it.

## Start the wallet and let it sync

Open Element HYP and let it download the chain. The balance stays incomplete until the sync finds the transactions that belong to your keys. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-first-sync.md">finish the Element HYP first sync</a> shows the sync icon and the "Up to date" message. An encrypted wallet asks for its passphrase when you unlock or send.

## If transactions are missing after the import

Start the wallet once with the `-rescan` option, which rescans the blockchain for missing wallet transactions. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-rescan.md">rescan missing transactions in Element HYP</a> gives the startup steps. If the wallet reports an error when it loads the file, put the wallet's own file back and try the salvage steps on a copy.

## FAQ

### What does a wallet.dat file hold?

It holds the private keys for your addresses, and its passphrase when encrypted. The coins are recorded on the blockchain, not in the file, which is why an old file can still be worth opening years later.

### Why is my balance zero after importing an old wallet.dat?

The wallet has not reached the blocks that contain your transactions yet, or the file belongs to a different coin. Let the sync finish first, then check your addresses and try `-rescan`.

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

- [which coin a wallet.dat belongs to](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-identify-wallet-dat.md)
- [locate the Element HYP wallet.dat file](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-location.md)
- [finish the Element HYP first sync](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-first-sync.md)
- [rescan missing transactions in Element HYP](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-rescan.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
