![Element HYP forgotten passphrase guide](assets/element-hyp-wallet-guide-article-banner.png)

# Element HYP Wallet Passphrase Forgotten: Your Options

What a forgotten passphrase means and the real steps you can take.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


No person or service can reset a forgotten Element HYP wallet passphrase. The passphrase protects the encrypted wallet.dat file, and the wallet itself warns that a lost passphrase means lost coins. Check every backup you hold for an older or unencrypted copy, and keep the encrypted file safe in case you remember the passphrase later.

<!-- ARTICLE-BODY-BEGIN -->

## What the passphrase protects

When you encrypt the wallet with Encrypt Wallet..., the passphrase locks wallet.dat. The file still holds the keys, but you need the passphrase to unlock the wallet for sending or for staking. A backup of an encrypted wallet is encrypted too, so it only works together with the passphrase. Install the official app from the <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">current Element HYP release</a> when you test a copy.

## No person can reset the passphrase

The wallet has no account system and no server-side recovery. Element HYP support cannot access your wallet and cannot reset the passphrase. Any message or service that offers to unlock your file for a fee is trying to take your coins. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-scams.md">spot Element HYP wallet scams</a> lists the common offers.

## Check your backups for a version you know

Look for older copies of wallet.dat made before encryption, or a copy made with a passphrase you still remember. Keep each copy in its own folder and test them one at a time in a clean wallet install. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-backup.md">back up Element HYP Wallet with Backup Wallet</a> shows how backups are made and checked. If a copy opens without a passphrase, move its coins to a new encrypted wallet with a passphrase you store on paper.

## Protect the coins you can still reach

If some coins sit in an unencrypted wallet or on a backup you can open, move them to a new wallet and write the new passphrase on paper at once. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-encrypt-passphrase.md">encrypt your Element HYP wallet</a> includes the reminder to replace old backups after encryption. Never type a passphrase into a web page, chat or third-party program.

## When the file itself is damaged

A file that will not load is a different problem from a lost passphrase. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-recovery.md">Element HYP wallet.dat recovery steps</a> explains the copy rules and the `-salvagewallet` option. Neither path can recover data that no longer exists in any copy.

## FAQ

### Can someone reset my wallet passphrase?

No. There is no reset link, no support override and no recovery service that can unlock the file. Keep the passphrase on paper and away from the computer.

### Is the passphrase the same as a seed phrase?

No. Element HYP Wallet uses the local wallet.dat file and its passphrase; this wallet has no seed phrase to enter. Treat the passphrase as the key to the file and never share it.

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
- [Element HYP wallet.dat recovery steps](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-recovery.md)
- [encrypt your Element HYP wallet](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-encrypt-passphrase.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
