![Element HYP no connections guide](assets/element-hyp-wallet-guide-article-banner.png)

# Element HYP Wallet No Connections: Fix Peers and Nodes

Why the connection count reads zero and how to reach the network again.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


When Element HYP Wallet shows zero connections, it has no peers and cannot sync or stake. Check your internet connection and firewall first, then add nodes to Element.conf if the wallet still finds nobody. The wallet creates no config file by default, so you add the file yourself.

<!-- ARTICLE-BODY-BEGIN -->

## Confirm the wallet has zero peers

Hover over the connections icon at the bottom of the wallet; it shows the number of active connections. You can also open Debug and type `getconnectioncount` for the same count. When the number is zero, the problem is the connection, not the chain. Start from the official app in the <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">current Element HYP release</a> before you change settings.

## Check your internet connection and firewall

Confirm that the computer reaches the internet and that your firewall allows the wallet program. A strict network or a VPN can block outgoing connections. Allow the wallet in your firewall, then restart the wallet and watch the connection count. When other sites work but the wallet stays at zero, move on to adding nodes.

## Add nodes in Element.conf with addnode

The wallet reads `Element.conf` from its data folder. Open the file in a plain text editor; the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-location.md">locate the Element HYP wallet.dat file</a> shows the folder path for each system. Add one line per node in the form `addnode=host`. Restart the wallet after you save the file. Only use node addresses you trust from people you know or from public project discussions.

## Restart and watch the connection count

Close the wallet, open it again and hover over the connections icon after a minute. When peers connect, the wallet starts or resumes syncing. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-block-height.md">check Element HYP block height and peers</a> shows how to list each peer with `getpeerinfo`. If the count stays at zero, review the firewall rule again.

## Open port 18775 for more peers

The upstream README gives TCP port 18775 for incoming connections and explains that the wallet works without incoming connections. Forwarding port 18775 on your router helps the network and can give you more peers. Incoming connections are optional; outgoing connections are enough to sync. If the chain stops moving with peers present, see the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-stuck-on-block.md">fix a wallet stuck on a block</a>.

## FAQ

### Does the wallet open port 18775 automatically?

The README describes optional Universal Plug and Play for your router and forwarding TCP 18775 for incoming connections. Outgoing connections work without any router change, so port forwarding is optional.

### Can I sync with one peer?

Yes. One good peer is enough to receive blocks. More peers make the connection more stable.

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

- [locate the Element HYP wallet.dat file](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-location.md)
- [check Element HYP block height and peers](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-block-height.md)
- [fix an Element HYP wallet stuck on a block](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-stuck-on-block.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
