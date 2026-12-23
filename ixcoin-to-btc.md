![iXcoin Wallet to BTC swap](assets/ixcoin-wallet-article-banner.png)

# How to Swap Ixcoin (IXC) to BTC in the Wallet

Turn IXC into BTC with a quote and a confirmation you control.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Open the Swap screen in the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> after you back up your wallet file.

To swap Ixcoin to BTC in the wallet, open the Swap screen, choose IXC as the source and BTC as the target, enter the amount, read the quote and confirm. The wallet sends the IXC leg from your address, the provider sends BTC to the address shown in the order, and the balance updates after the trade completes.

<!-- ARTICLE-BODY-BEGIN -->

## Before the first IXC to BTC swap

Back up wallet.dat and test the restore before you trade. A swap is an on-chain send, and a confirmed send cannot be reversed. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-backup-guide.md">ixcoin wallet backup guide</a> covers the copy and the restore check.

Check the wallet version from the About screen. The swap feature is part of the current release and appears in the main window next to Send and Receive.

Get the swap screen from the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> before you plan a trade.

## Swap IXC to BTC step by step

1. Open the Swap screen.
2. Choose IXC in the source field and BTC in the target field.
3. Enter the IXC amount. The quote shows the rate, the spread, the network fee and the minimum received BTC.
4. Read the total and the minimum received amount.
5. Confirm the trade and wait for the status to change to complete.
6. Check the BTC balance and the order reference in the wallet.

Keep the wallet open until the status moves past pending. The trade history keeps the reference for each order. The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-guide.md">ixcoin swap guide</a> explains the fee parts and the short validity window of the quote.

## When the swap asks for more

The provider can ask for identity documents on some orders and can block the feature in countries where it is not licensed. The wallet itself needs no identity check for holding or sending IXC. The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-wallet-kyc.md">ixcoin wallet KYC guide</a> explains when a document request appears and how to answer it inside the wallet.

The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-fees.md">ixcoin swap fees guide</a> covers the spread and the fee you see before you confirm. Never send coins to an address a person gives you outside the Swap screen.

## IXC to BTC questions

### How to swap btc to usdt?

Use the same Swap screen with BTC as the source and USDT as the target. The quote and the steps match the IXC to BTC flow.

### Can I cancel a swap after I confirm?

The on-chain leg cannot be cancelled once it confirms. Check the quote before you confirm the trade.

### Where does the BTC go?

The provider sends BTC to the address shown in the order details. Check that address before you confirm the trade.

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
- [Ixcoin wallet backup guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-backup-guide.md)
- [Ixcoin wallet KYC guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-wallet-kyc.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
