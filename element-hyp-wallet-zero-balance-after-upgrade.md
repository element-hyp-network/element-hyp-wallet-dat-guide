![Element HYP zero balance after upgrade](assets/element-hyp-wallet-guide-article-banner.png)

# Element HYP Wallet Shows Zero Balance After Upgrade

Why the new wallet opens empty and how to bring your old coins into view.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


A zero balance right after the upgrade usually means Element HYP is reading a different wallet file, not that your coins are gone. HyperStake 1.1.x stored its files in a folder named HyperStake; Element HYP stores them in a folder named Element. Close the new wallet, copy your old wallet.dat into the Element folder and let the wallet sync.

<!-- ARTICLE-BODY-BEGIN -->

## Why the new wallet opens empty

The two wallets use separate folders by default: AppData\Roaming\HyperStake against AppData\Roaming\Element on Windows, and matching pairs on macOS and Linux. A freshly installed Element HYP wallet can therefore start with a new, empty wallet of its own. The files of the old wallet stay safe in the HyperStake folder. Install the official build from the <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">current Element HYP release</a> before you move anything.

## Put a copy of the old wallet.dat in the Element folder

Close Element HYP completely. Copy your old wallet.dat to a second place first, then put one copy into the Element folder. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-upgrade-from-hyperstake.md">upgrade from HyperStake to Element HYP</a> shows the safe order from backup to install.

The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-location.md">locate the Element HYP wallet.dat file</a> lists the exact path for each system.

## Rename the new wallet.dat instead of deleting it

If the Element folder already holds a wallet.dat created by the new wallet, rename that file, for example to `wallet-new.dat`. Do not delete it. Then place your old wallet.dat in the folder with the exact name `wallet.dat`. Start the wallet again and let it sync. Your old HyperStake folder and your backup copies stay where they are.

## Wait for the sync before you judge the balance

The wallet must download the chain and find the transactions for your keys before the balance is complete. A lower number before the sync finishes is normal. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-first-sync.md">finish the Element HYP first sync</a> explains the sync icon and the "Up to date" message. Check your receiving addresses; one you recognise from the old wallet is a good sign.

## Bring back missing transactions with -rescan

When the addresses appear but transactions do not, start the wallet once with the `-rescan` option. The wallet describes it as "Rescan the block chain for missing wallet transactions". For a wallet file that will not open at all, the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-import-old-wallet-dat.md">import an old wallet.dat into Element HYP</a> covers the copy rules and the salvage option.

## FAQ

### Where did my old HyperStake.conf settings go?

Settings do not move by themselves. The old wallet read HyperStake.conf and the new one reads Element.conf in the Element folder. Copy any node or setting lines you added into Element.conf.

### Do I need to delete the old HyperStake folder?

No. Keep the old folder and your backups until the new wallet shows the expected balance and addresses. Nothing in the upgrade requires you to delete anything.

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

- [upgrade from HyperStake to Element HYP](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-upgrade-from-hyperstake.md)
- [locate the Element HYP wallet.dat file](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-location.md)
- [finish the Element HYP first sync](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-first-sync.md)
- [import an old wallet.dat into Element HYP](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-import-old-wallet-dat.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
