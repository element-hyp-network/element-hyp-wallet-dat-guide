![Element HYP rescan transactions guide](assets/element-hyp-wallet-guide-article-banner.png)

# How to Rescan Missing Transactions in Element HYP

Start the wallet once with -rescan to look for missing wallet history.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


When your addresses appear but transactions do not, start Element HYP Wallet once with the `-rescan` option. The wallet describes it as "Rescan the block chain for missing wallet transactions". The rescan reads the chain again and looks for data that belongs to your keys. Close the wallet and make a copy of wallet.dat before you start.

<!-- ARTICLE-BODY-BEGIN -->

## When a rescan helps

A rescan fits a few clear cases: history missing after a wallet import, history missing after an upgrade, or a balance that looks too low while the chain is current. It also helps after a stuck sync clears. Start with the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-import-old-wallet-dat.md">import an old wallet.dat into Element HYP</a> if the file is new.

For a wallet that moved from HyperStake, use the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-zero-balance-after-upgrade.md">fix a zero balance after the upgrade</a>.

When the chain itself is not moving, use the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-stuck-on-block.md">fix a wallet stuck on a block</a> first.

## Start the wallet with -rescan

Close the wallet fully. Open a terminal or Command Prompt in the folder that holds the wallet program and start the program with the `-rescan` option added to the command. Install the official app from the <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">current Element HYP release</a> before you try a rescan. The install section on this page covers the normal launch command; add the option to that same command.

## Wait for the rescan to finish

The wallet reads the chain from the start and rebuilds its view of the transactions for your keys. This can take a long time, so leave the window open. The sync icon shows progress. Do not close the wallet in the middle of the rescan unless you have to.

## Add a rescan to a desktop shortcut

If you need a rescan more than once, create a desktop shortcut to the wallet program and add the `-rescan` option to the shortcut target. Keep the normal shortcut for everyday use. After the wallet opens with your full history, make a fresh backup with Backup Wallet....

## FAQ

### What does -rescan do?

The option asks the wallet to read the blockchain again and look for transactions that belong to your keys. It changes how the wallet reads history, not the coins on the chain.

### Can a rescan recover coins that are not in the wallet?

No. A rescan reveals transactions that belong to keys in your wallet file. It cannot bring back coins from a different wallet or a lost file.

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
- [fix a zero balance after the upgrade](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-zero-balance-after-upgrade.md)
- [fix a wallet stuck on a block](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-stuck-on-block.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
