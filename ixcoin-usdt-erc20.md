![iXcoin Wallet USDT ERC20 comparison](assets/ixcoin-wallet-article-banner.png)

# USDT ERC20 vs TRC20: What Ixcoin Wallet Supports

Two USDT networks, two address formats and one rule: match the network.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Open the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> to hold USDT on the network the wallet supports.

USDT runs on several blockchains. Ixcoin Wallet holds USDT on TRC20. ERC20 is the token standard on Ethereum, with a different address format and different fees. The two networks do not read the same addresses, so a send on the wrong network can lose the coins.

<!-- ARTICLE-BODY-BEGIN -->

## TRC20 and ERC20: two USDT networks

TRC20 lives on the Tron network. Its addresses start with the letter T, and the network fee is paid in TRX or in the token, depending on the wallet. ERC20 lives on Ethereum. Its addresses start with 0x, and the network fee is paid in ETH and follows Ethereum gas prices.

The token price is close to one dollar on both networks, but the coins are not interchangeable across networks. Moving USDT from one network to the other needs a bridge or an exchange, not a plain wallet send. The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-usdt-trc20.md">USDT TRC20 wallet guide</a> shows how the wallet handles TRC20 addresses and network checks.

## What iXcoin Wallet supports today

Ixcoin Wallet holds USDT on TRC20 and swaps IXC or BTC against it. The wallet rejects an ERC20 address in the TRC20 field so the send cannot go to the wrong network.

For a swap, the quote line shows the target network. For a send, the network line sits above the address field. The wallet lists supported assets on the main screen, and USDT appears with its network label. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-guide.md">ixcoin wallet guide</a> covers the other supported assets and tools.

## Fees, addresses and network mistakes

A TRC20 send pays a network fee in the wallet's fee display. The fee is usually lower and more stable than an Ethereum gas fee, but it still changes with network load. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-fees.md">ixcoin wallet fees guide</a> explains how the fee is shown and paid.

A USDT send to an ERC20 address from a TRC20 field is not a valid route. The wallet stops it before broadcast. If you copy an address from an exchange page, read the network label on that page and match it to TRC20. The <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet release</a> shows a network warning for each USDT transfer.

## USDT network questions

### Can I hold ERC20 USDT in Ixcoin Wallet?

No. The wallet holds USDT on TRC20. An ERC20 token is outside the supported list.

### Why is my USDT address different from my BTC address?

The assets run on different networks. Each asset has its own address format, and the wallet shows the right one for the selected asset.

### How does a TRC20 fee compare with an ERC20 fee?

A TRC20 send uses Tron network rules and an ERC20 send uses Ethereum gas. Both are shown before the send in the wallet for the network it supports.

<!-- ARTICLE-BODY-END -->

## How to install iXcoin Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe">ixcoin-core-wallet-v0.14.2-win.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `23ad0d87c4ffe57e59171f19f7636efc3a14e25baab5d8b508d4983391324487`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg">ixcoin-core-wallet-v0.14.2-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `1fb294ba96df76e4b517a008b3d9cd075c593505561f9a26aefcc14d15c84887`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.tar.gz https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz && tar -xf app.tar.gz && chmod +x ixcoin-qt && ./ixcoin-qt
```

Manual install:
1. Download <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz">ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz</a>.
2. Extract the archive.
3. Run `ixcoin-qt`.

Check the download: run the command below and compare the result with `0b9cc80afa3fa48833004617fc867cd2c9ce8d835f5b462b87243a0138e92231`.

```bash
sha256sum app.tar.gz
```


## Related guides

- [USDT TRC20 wallet guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-usdt-trc20.md)
- [Ixcoin wallet guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-guide.md)
- [Ixcoin wallet fees guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-fees.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
