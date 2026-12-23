![iXcoin Wallet swap guide](assets/ixcoin-wallet-article-banner.png)

# Ixcoin Swap Guide: Exchange IXC for BTC and USDT

Swap coins inside the wallet with a quote you can read before you confirm.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Use the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> with the built-in Swap screen.

iXcoin Wallet includes a swap feature for IXC, BTC and USDT. You choose the two assets, enter an amount and review a quote with the rate, the provider spread and the network fee before you confirm. The swap partner is a third party, and your keys stay in your wallet throughout the trade.

<!-- ARTICLE-BODY-BEGIN -->

## What the swap screen does

The Swap screen connects the wallet to a swap provider. It does not send your coins to the project or hold them in a custodial account. When you confirm a trade, the wallet sends one asset from your address and receives the other at the quoted rate.

The screen supports three jobs: swap IXC to BTC, swap IXC to USDT, and convert BTC and USDT between each other. The quote is valid for a short window. When the market moves before you confirm, the screen refreshes the quote so you see the current total. The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-to-btc.md">ixcoin to BTC swap steps</a> walk through the first job in detail.

Use the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> so the Swap screen is present in the main window.

## Swap IXC to BTC or USDT step by step

1. Open iXcoin Wallet and go to the Swap screen.
2. Pick the asset you hold and the asset you want.
3. Enter the amount. The screen shows the rate, the spread and the network fee.
4. Check the total and the minimum received amount, then confirm.
5. Wait for the trade to complete and check the balance in the wallet.

The wallet shows the rate you get at the moment of the trade. A price shown on another site does not apply to a quote in your wallet. The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-to-usdt.md">ixcoin to USDT swap steps</a> cover the USDT route, including the TRC20 network check.

## Manage fees, slippage and country checks

Every swap quote has three parts: the provider spread, the network fee for the on-chain step and the slippage limit you accept. The total appears before you confirm. The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-fees.md">ixcoin swap fees and slippage guide</a> explains how each part changes the final amount.

Some countries block the swap feature where the partner is not licensed. A swap order can also ask for identity documents when the provider's rules require them. The wallet's own send and receive functions do not ask for documents. The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-wallet-non-custodial.md">ixcoin wallet non-custodial guide</a> explains why the swap never needs your wallet file or your keys.

## Swap questions

### Can I swap BTC and USDT inside the wallet?

Yes. The Swap screen converts BTC and USDT between each other as well as trading IXC against both. The swap uses the third-party provider and shows the quote before you confirm.

### How to swap cryptocurrency in Ixcoin Wallet?

Open Swap, choose the source and target asset, enter the amount and confirm the quote. The wallet signs the on-chain leg locally and the provider completes the other leg.

### How do I swap Ixcoin?

Choose IXC as the source asset and BTC or USDT as the target. Review the total in the quote, then confirm the trade.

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

- [Ixcoin to BTC swap steps](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-to-btc.md)
- [Ixcoin to USDT swap steps](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-to-usdt.md)
- [Ixcoin swap fees and slippage guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-fees.md)
- [Ixcoin wallet non-custodial guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-wallet-non-custodial.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
