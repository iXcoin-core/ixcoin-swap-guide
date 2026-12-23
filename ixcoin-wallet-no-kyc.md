![iXcoin Wallet no KYC guide](assets/ixcoin-wallet-article-banner.png)

# Ixcoin Wallet Without KYC: What Needs ID

Hold, send and receive IXC without an identity check, and know when a swap asks.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Get the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> and start using the wallet with no account and no identity check.

Holding Ixcoin (IXC), receiving coins, sending a standard transaction and backing up the wallet need no identity check. The wallet does not ask for a name, an address or a document. The swap feature is different because a third-party provider can ask for documents on some orders under its own rules.

<!-- ARTICLE-BODY-BEGIN -->

## Which wallet tasks need no identity check

iXcoin Wallet is a self-custody tool, not an account with a company. You download it, open it and create your wallet file. No server records a name for you.

These tasks need no documents:

- Receiving IXC on an address from your wallet.
- Sending a standard IXC transaction.
- Holding and receiving USDT on TRC20.
- Backing up wallet.dat, setting a passphrase and restoring on a second computer.
- Checking the transaction history and exporting it as a CSV file.

## When a swap adds a check

The swap provider is a regulated partner. It can ask for a photo ID, a selfie or proof of address when the order size, the country or the payment route triggers its rules. The request appears inside the Swap screen, and the provider reviews it. The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-wallet-kyc.md">ixcoin wallet KYC guide</a> lists the documents a provider can request.

The provider can also block the swap feature in countries where it is not licensed. That check runs on your country, not on your name. The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-guide.md">ixcoin swap guide</a> shows the order flow and the quote that comes before any check.

## Keep your privacy while you hold IXC

Keep the wallet file and the passphrase on devices you control. Do not post your address together with your name on public forums. A public address can be followed on the chain by anyone who knows it.

For a USDT transfer, check the network before you send. A TRC20 address starts with T and the wallet shows the network label next to the asset. The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-usdt-trc20.md">USDT TRC20 wallet guide</a> explains the network check.

The <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet release</a> keeps the wallet functions separate from the swap provider's checks, so you can hold and send without a document.

## No-KYC questions

### Can I use the wallet without an account?

Yes. The wallet has no sign-up, no email and no account. It creates a wallet file on your computer at first launch.

### Does receiving IXC need a document?

No. Give the sender an address from your wallet. No identity check is involved.

### How to swap usdt to btc no kyc?

The swap provider decides whether it asks for a document. The wallet shows the request before the trade continues. The wallet's own sends need no identity check.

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

- [Ixcoin wallet KYC guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-wallet-kyc.md)
- [USDT TRC20 wallet guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-usdt-trc20.md)
- [Ixcoin swap guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-guide.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
