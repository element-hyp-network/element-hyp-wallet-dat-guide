![Element HYP stuck on a block guide](assets/element-hyp-wallet-guide-article-banner.png)

# Element HYP Wallet Stuck on a Block: Fixes

What to do when the block count stops rising for hours or days.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


A wallet that stays on the same block needs three checks in order: peers, a restart and the explorer height. When the wallet has peers and still will not move, restart it once and compare your block count with the public explorer. If the count still stays still, a clean data folder with a copied wallet.dat is the next step.

<!-- ARTICLE-BODY-BEGIN -->

## Spot a block count that stops rising

Read your height in Debug with `getblockcount`, wait a few minutes and read it again. Blocks arrive about every 90 seconds, so a number that never changes is a clear sign. Install the official app from the <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">current Element HYP release</a> before you diagnose the problem.

## Check connections before anything else

Zero peers is the most common cause of a stuck sync. Hover over the connections icon or type `getconnectioncount` in Debug. When the count is zero, the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-not-syncing.md">fix Element HYP wallet not syncing</a> walks through the first checks. A wallet with a good peer often resumes on its own.

## Restart the wallet and let it reconnect

Close the wallet fully, wait a moment, then open it again. Leave it running and watch the sync icon. Avoid repeated restarts every few minutes, because each start begins the connection process again. If the block count starts rising, let the sync finish before you change anything else.

## Use -rescan for missing wallet data

When the chain is current but transactions are missing, start the wallet once with the `-rescan` option. It asks the wallet to read the blockchain again for missing wallet transactions. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-rescan.md">rescan missing transactions in Element HYP</a> shows the startup steps. Use it on a copy if you are unsure about the file.

## When to try a fresh sync

If the wallet stays on the same block for a long time with peers present, stop the wallet and make a fresh backup of wallet.dat. Install a clean data folder with the current release, then put the wallet.dat copy back in the Element folder. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-block-height.md">check Element HYP block height and peers</a> helps you confirm that the new folder reaches the explorer height.

## FAQ

### What are CheckProofOfStake errors?

Older reports on HyperStake wallets describe sync problems with CheckProofOfStake errors on Linux and macOS. Start from the current Element HYP release, a clean data folder and a copied wallet.dat, then let the sync run.

### Will a restart lose my coins?

No. Your coins stay on the blockchain and your keys stay in wallet.dat. A restart only drops the current network connections.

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

- [fix Element HYP wallet not syncing](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-not-syncing.md)
- [rescan missing transactions in Element HYP](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-rescan.md)
- [check Element HYP block height and peers](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-block-height.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
