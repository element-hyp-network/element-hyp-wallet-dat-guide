![Element HYP HyperStake upgrade guide](assets/element-hyp-wallet-guide-article-banner.png)

# How to Upgrade from HyperStake to Element HYP

Back up, install the new release and move a copy of wallet.dat into Element.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


Element HYP is the new name of the HyperStake protocol, not a hard fork or a swap, so your old wallet.dat still holds the way to your coins. To upgrade, close HyperStake, copy wallet.dat twice, install release v2.0.0.2, place a copy of the old wallet.dat in the Element folder, then let the new wallet sync.

<!-- ARTICLE-BODY-BEGIN -->

## Back up the HyperStake wallet first

Close the old HyperStake wallet and let it shut down completely. Copy wallet.dat to two places, with one copy on a different drive. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-backup.md">back up Element HYP Wallet with Backup Wallet</a> shows how to check that each copy opens. Keep the original HyperStake folder exactly where it is.

## Install Element HYP Wallet v2.0.0.2

Download the release file for your platform with the <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-download.md">Element HYP wallet download page</a> guidance, then run the installer. Do not delete the HyperStake folder.

After setup, open the official release page to <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">confirm the current Element HYP release</a> and the file names for Windows, macOS and Linux.

## Move wallet.dat into the Element folder

Element HYP uses a folder named Element, while HyperStake 1.1.x used a folder named HyperStake. Close the new wallet completely, then put a copy of your old wallet.dat into the Element folder. If a wallet.dat already sits there, rename it instead of deleting it. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-location.md">locate the Element HYP wallet.dat file</a> lists all the default folders.

## Copy settings from HyperStake.conf to Element.conf

The old wallet read HyperStake.conf and the new wallet reads Element.conf in its own folder. If you added nodes or other lines to HyperStake.conf, copy those lines into Element.conf. Keep the old file as a reference. Your old folder and backups stay untouched through the whole process.

## Check the balance after the upgrade

Start Element HYP and let it finish syncing. A zero balance right after the upgrade does not mean your coins are gone; it usually means the wallet is reading a new, empty file or the chain has not reached the right block yet. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-zero-balance-after-upgrade.md">fix a zero balance after the upgrade</a> shows the checks in order.

## FAQ

### Is Element HYP a fork or a swap from HyperStake?

The project describes Element HYP as the same protocol under a new name, not a hard fork or a swap. You do not need new coins; your old wallet.dat holds your keys.

### Do I need to resync after the HyperStake upgrade?

Let the new wallet sync normally. You do not need to rebuild your wallet by hand; place the old wallet.dat in the Element folder and let the new wallet catch up with the chain.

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
- [Element HYP wallet download page](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-download.md)
- [locate the Element HYP wallet.dat file](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-location.md)
- [fix a zero balance after the upgrade](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-zero-balance-after-upgrade.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
