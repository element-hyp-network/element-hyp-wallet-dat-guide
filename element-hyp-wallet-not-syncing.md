![Element HYP wallet not syncing guide](assets/element-hyp-wallet-guide-article-banner.png)

# Element HYP Wallet Not Syncing: How to Fix It

Read the icons, fix zero peers and clear a block that never moves.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


When Element HYP Wallet will not sync, first read the sync icon and your block count. Then check for peers: zero connections stops sync completely. If the block count stops rising with peers present, restart the wallet once and compare your height with the public explorer. Start from release v2.0.0.2 before you change any settings.

<!-- ARTICLE-BODY-BEGIN -->

## Check the sync icon and block count

Hover over the sync icon at the bottom of the window. "Catching up..." shows the time of the last received block; "Up to date" means the wallet has caught up. Open Debug and type `getblockcount` to read your height. Install the official build from the <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">current Element HYP release</a> before you diagnose a sync problem.

## Fix zero peers first

A wallet with zero connections cannot download blocks. Hover over the connections icon to read the number. When it shows zero, work through the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-no-connections.md">fix Element HYP wallet no connections</a> to check your internet connection, firewall and node settings. The first task is one good peer.

## Clear a stuck block

When the block count stops rising for a long time, restart the wallet once and let it reconnect. Avoid restarting it every few minutes. If the wallet stays on the same block with peers present, the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-stuck-on-block.md">fix a wallet stuck on a block</a> lists the next steps, including a fresh start of the data folder.

## Compare your height with the explorer

Compare your `getblockcount` number with the block shown on the public cryptoID explorer. A few blocks behind is normal because blocks arrive about every 90 seconds. Thousands of blocks behind means the wallet is still syncing or was switched off for days. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-block-height.md">check Element HYP block height and peers</a> shows the full comparison.

## When a fresh install syncs faster

A very old wallet install can hold a large backlog. In that case a clean install of the current release with a copied wallet.dat is often the fastest path. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-first-sync.md">finish the Element HYP first sync</a> explains normal sync time and the icon messages.

## FAQ

### Why does the sync icon say Catching up?

The wallet has not reached the latest block yet. The message includes the time of the last received block, so you can see that progress is happening.

### Can I use the wallet while it syncs?

You can open it, but the balance stays incomplete and the wallet cannot stake until the sync finishes. Let it catch up before you judge the balance.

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

- [fix Element HYP wallet no connections](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-no-connections.md)
- [fix an Element HYP wallet stuck on a block](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-stuck-on-block.md)
- [check Element HYP block height and peers](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-block-height.md)
- [finish the Element HYP first sync](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-first-sync.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
