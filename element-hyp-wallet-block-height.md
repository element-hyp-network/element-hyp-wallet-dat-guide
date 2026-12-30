![Element HYP block height and peers guide](assets/element-hyp-wallet-guide-article-banner.png)

# How to Check Element HYP Block Height and Peers

Read your block count, compare it with the explorer and count your peers.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


Open Debug in the Element HYP wallet menu and type `getblockcount` to read your height. Compare that number with the block shown on the public cryptoID explorer. Then type `getconnectioncount` to count peers and `getpeerinfo` to list them. Together these checks show whether the wallet is on the chain and talking to the network.

<!-- ARTICLE-BODY-BEGIN -->

## Read the block count in the Debug console

Open the desktop wallet from the official page with the <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">current Element HYP release</a> and choose Debug from the menu. Type `getblockcount` and press Enter. The answer is the number of the last block your wallet holds. Run it again a few minutes later to see whether the number rises.

## Compare with the public explorer

Open the public cryptoID explorer and read the current block height. Blocks arrive about every 90 seconds, which is roughly 960 a day. A wallet that is a few blocks behind is simply waiting for the next block. A wallet that is thousands of blocks behind is still syncing or was switched off for days. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-not-syncing.md">fix Element HYP wallet not syncing</a> covers the next steps in order for a stalled wallet.

Normal first sync time is in the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-first-sync.md">finish the Element HYP first sync</a>.

## Read connections with getconnectioncount

Type `getconnectioncount` in the same Debug window. A count of zero means the wallet has nobody to receive blocks from, and the problem is the connection rather than the chain. Hovering over the connections icon at the bottom of the window gives the same number. When the count is zero, use the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-no-connections.md">fix Element HYP wallet no connections</a>.

## List peers with getpeerinfo

Type `getpeerinfo` to see each wallet you are connected to. The list shows the peers that are feeding blocks to your wallet. A stable list with several entries is a good sign. When the list is empty or changes constantly, check your internet connection, firewall and time settings.

## Use the same check to confirm the network is running

A rising block count in your own wallet shows that the chain is producing blocks. Combine it with the official release page and the repository history in the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-still-active.md">check if Element HYP is still active</a>. Your own block count is the most direct evidence you can collect.

## FAQ

### How far behind can a synced wallet be?

A few blocks behind the explorer is normal because blocks arrive about every 90 seconds. Thousands of blocks behind means the wallet is still syncing or has been offline for a long time.

### Does getblockcount show the explorer height exactly?

It shows the height of your wallet at the moment you run the command. Run it again later; a rising number shows your wallet is following the chain.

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
- [finish the Element HYP first sync](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-first-sync.md)
- [fix Element HYP wallet no connections](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-no-connections.md)
- [check if Element HYP is still active](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-still-active.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
