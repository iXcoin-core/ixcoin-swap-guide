![iXcoin Wallet to USDT swap](assets/ixcoin-wallet-article-banner.png)

# How to Swap Ixcoin (IXC) to USDT in the Wallet

Swap IXC to USDT and check the network before you confirm.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Use the Swap screen in the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> and check the USDT network first.

To swap Ixcoin to USDT in the wallet, open Swap, pick IXC as the source and USDT as the target, enter the amount, read the quote and confirm. Check that the USDT side uses TRC20 before you confirm. The wallet shows the rate, the spread and the network fee in the quote.

<!-- ARTICLE-BODY-BEGIN -->

## Pick the right USDT network

USDT runs on several blockchains. Ixcoin Wallet uses USDT on the TRC20 network. A TRC20 address starts with the letter T. An address on another network uses a different format, and coins sent to the wrong network can be lost.

The Swap screen shows the network next to the asset name. Read it before you confirm. When the screen says TRC20, the receiving address is a T address. The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-usdt-trc20.md">USDT TRC20 wallet guide</a> explains the format and the network check in more detail.

## Swap IXC to USDT step by step

1. Open the Swap screen in iXcoin Wallet.
2. Choose IXC as the source and USDT as the target.
3. Confirm that the USDT line shows TRC20.
4. Enter the IXC amount and read the rate, spread and network fee.
5. Check the minimum received amount, then confirm the trade.
6. Wait for the status to show complete and check the USDT balance.

The quote is valid for a short window. When the market moves, the wallet shows a fresh quote before you confirm. The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-guide.md">ixcoin swap guide</a> covers BTC, USDT and the steps for each direction.

## Checks, fees and documents

The provider can ask for identity documents on some orders and blocks the feature in countries where it is not licensed. The wallet needs no identity check for a normal send. The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-wallet-kyc.md">ixcoin wallet KYC guide</a> lists the documents a provider can request and where the request appears.

A swap quote includes the provider spread and the network fee for both legs. Read the total before you confirm. The swap partner is a third party and your keys stay in your wallet. The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-fees.md">ixcoin swap fees guide</a> explains each line of the quote.

The <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> shows the quote and the USDT network inside the Swap screen.

## IXC to USDT questions

### Does Ixcoin Wallet hold USDT?

Yes. The wallet holds USDT on the TRC20 network and shows the balance next to IXC. The swap feature converts between IXC, BTC and USDT.

### How to swap usdt to btc?

Choose USDT as the source and BTC as the target on the same Swap screen. Check that the USDT side uses TRC20 before you confirm.

### Why is the USDT address different from my BTC address?

The two assets run on different networks and use different address formats. Use the address shown for the asset and network you selected.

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
- [Ixcoin swap guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-guide.md)
- [Ixcoin wallet KYC guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-wallet-kyc.md)
- [Ixcoin swap fees guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-fees.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
