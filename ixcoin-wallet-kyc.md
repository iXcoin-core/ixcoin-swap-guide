![iXcoin Wallet KYC guide](assets/ixcoin-wallet-article-banner.png)

# Ixcoin Wallet KYC and Identity Checks for Swaps

What needs identity documents and what works without them.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


The <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> keeps wallet use free of identity checks and applies them only to swap orders.

Holding IXC, receiving coins and sending a standard transaction need no identity check. The swap feature runs through a third-party provider, and that provider can ask for identity documents on some orders under its own rules. A document request appears inside the Swap screen, never in a message from outside the wallet.

<!-- ARTICLE-BODY-BEGIN -->

## What needs no identity check

A wallet is a tool for holding your own keys, not an account with a company. iXcoin Wallet does not ask for your name, address or a document when you install it, open it, receive IXC or send a standard transaction.

The same goes for the backup file, the fee estimator, the transaction history and the CSV export. The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-wallet-no-kyc.md">ixcoin wallet no KYC guide</a> lists these functions one by one.

## When a swap can ask for documents

The swap partner is a regulated provider. It can ask for identity documents when the order size, the country or the payment route triggers its rules. A request appears in the Swap screen before the trade continues. The provider reviews the documents and decides the outcome.

Documents a provider can request:

- A government photo ID such as a passport or a driving licence.
- A selfie or a short liveness check.
- Proof of address such as a recent utility bill or bank statement.

Never send documents to a person who contacts you outside the wallet. The provider collects them in the Swap screen. The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-guide.md">ixcoin swap guide</a> shows the order flow and the quote that comes before a check.

## Country rules and swap limits

Availability depends on the country where you live and on the licence the partner holds there. The wallet hides the Swap screen in countries the partner cannot serve. The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-restricted-countries.md">ixcoin swap country guide</a> explains a block and what stays available in the wallet.

A check can also appear on an order already started. The provider pauses the trade and shows the request inside the screen. The <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet release</a> shows the provider's notice and the trade reference in the same place.

## KYC questions

### Does Ixcoin Wallet need my ID to install it?

No. The download, install, wallet file and standard send need no identity documents. A swap provider can ask separately.

### Will someone from the project ask for documents?

No. The project never contacts you for identity documents. A document request belongs inside the Swap screen from the provider.

### Does a KYC check slow a swap?

A check can pause an order while the provider reviews it. The screen shows the status and the trade reference.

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

- [Ixcoin wallet no KYC guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-wallet-no-kyc.md)
- [Ixcoin swap guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-guide.md)
- [Ixcoin swap country guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-restricted-countries.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
