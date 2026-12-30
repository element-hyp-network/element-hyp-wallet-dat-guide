![Element HYP wallet.dat location guide](assets/element-hyp-wallet-guide-article-banner.png)

# Where Is the Element HYP wallet.dat File?

The default wallet folder on Windows, macOS and Linux.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


Element HYP Wallet keeps wallet.dat and Element.conf in a local data folder. On Windows the folder is AppData\Roaming\Element. On macOS it is ~/Library/Application Support/Element. On Linux it is ~/.Element. Close the wallet before you copy or replace the file.

<!-- ARTICLE-BODY-BEGIN -->

## Default wallet folder on Windows

On Windows, wallet.dat sits in your user folder under AppData\Roaming\Element. The AppData folder is hidden by default. Type the address `%APPDATA%\Element` into the File Explorer address bar to open it. The old HyperStake wallet used AppData\Roaming\HyperStake, so both folders can exist side by side. Install the official build from the <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">current Element HYP release</a> before you move files.

## Default wallet folder on macOS and Linux

On macOS, use Go to Folder in Finder and open `~/Library/Application Support/Element`. On Linux, open `~/.Element` in your file manager or terminal. The old HyperStake folders were `~/Library/Application Support/HyperStake` and `~/.HyperStake`. A wallet started with its own data folder setting keeps its files wherever that setting points, so if the default folder is missing, look for a shortcut or script that names another folder.

## Find the hidden AppData folder on Windows

Press the Windows key and R, type `%APPDATA%` and press Enter. The Roaming folder opens; look for the Element folder inside it. If you still do not see the folder, the wallet may not have created it yet; start the wallet once, let it close normally and look again. On macOS and Linux the paths are plain folders, not hidden by default.

## Make a backup before you move the file

Copy wallet.dat twice and keep one copy on a different drive before any change. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-backup.md">back up Element HYP Wallet with Backup Wallet</a> shows the menu method from inside the wallet.

To bring an older file into the Element folder, the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-import-old-wallet-dat.md">import an old wallet.dat into Element HYP</a> explains the copy and rename rules.

When a new install shows a zero balance, the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-zero-balance-after-upgrade.md">fix a zero balance after the upgrade</a> shows why a different folder is usually the cause.

## FAQ

### Why does the Windows AppData folder look hidden?

AppData is a hidden system folder by default. Type `%APPDATA%\Element` into the File Explorer address bar or show hidden items to view it.

### Can I move wallet.dat by cutting and pasting it?

Copy the file; do not move it. Keep the original in place until the wallet shows your expected balance with the new copy.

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
- [import an old wallet.dat into Element HYP](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-import-old-wallet-dat.md)
- [fix a zero balance after the upgrade](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-zero-balance-after-upgrade.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
