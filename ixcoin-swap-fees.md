![iXcoin Wallet swap fees](assets/ixcoin-wallet-article-banner.png)

# Ixcoin Swap Fees, Rates and Slippage Explained

Read the total in the quote, not only the headline rate.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Check the quote in the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> before you confirm a swap.

An iXcoin swap quote has three parts: the provider spread, the network fee and the slippage limit. The rate you see is the rate for a short window. A swap fee differs from a standard send fee, which carries only the network fee and no provider spread.

<!-- ARTICLE-BODY-BEGIN -->

## Parts of an iXcoin swap quote

The provider spread is the gap between the market rate and the rate the provider offers. It is the provider's charge for the service. The network fee pays the miners for the on-chain transaction. The slippage limit sets how far the rate can move before the trade stops.

The quote screen lists the rate, the spread, the network fee and the minimum received amount. Read the minimum received amount first. It is the smallest amount you accept for the trade. If that number is not right for you, refresh the quote or change the amount.

## Why the final amount can differ from the headline

Markets move, and a swap takes time to complete. The rate can change between the quote and the final fill. The slip page explains the range you accept, and the provider settles inside that range. When the market moves beyond your limit, the trade fails and the coins return to your wallet.

A large trade can move the rate more than a small one. Split a large order into smaller parts, or accept a wider slippage limit only when you understand the risk. The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-failed.md">ixcoin swap failed or stuck guide</a> lists the checks for a trade that does not complete.

## Compare a swap fee with a send fee

A standard IXC send pays only the network fee. The wallet adds no fee of its own, and the fee goes to the miners. A swap adds the provider spread on top of the network fee. Both quotes show the total before you confirm. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-fees.md">ixcoin wallet fees guide</a> covers the send fee in detail.

The <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet release</a> shows fees from the provider and the network in one quote. The project does not set the spread and does not keep any part of it.

The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-guide.md">ixcoin swap guide</a> shows the full order flow from asset choice to confirmation.

## Swap fee questions

### What fees will I pay on a swap?

You pay the provider spread plus the network fee for the on-chain leg. The quote shows both amounts and the total before you confirm.

### Why does the rate change before I confirm?

The quote is valid for a short window. If the market moves, the screen refreshes the rate so you confirm the current number.

### Can I set a lower fee?

The network fee follows the chain conditions. A lower fee can take longer to confirm. The provider spread is set by the partner.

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

- [Ixcoin swap guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-guide.md)
- [Ixcoin swap failed or stuck guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-failed.md)
- [Ixcoin wallet fees guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-fees.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
