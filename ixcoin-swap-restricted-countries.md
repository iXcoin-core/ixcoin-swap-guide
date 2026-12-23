![iXcoin Wallet swap countries](assets/ixcoin-wallet-article-banner.png)

# Ixcoin Swap Availability by Country

Where the swap option appears, what a block looks like and why it happens.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


The <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> applies the swap partner's country rules before it shows the Swap screen.

The swap feature is offered through a third-party partner and follows the licences held for each market. The wallet hides the Swap option in countries where the partner is not licensed, including sanctioned jurisdictions. A block is a rule of the operator, not a fault in your wallet. Sending and receiving IXC stay available in every country.

<!-- ARTICLE-BODY-BEGIN -->

## Why the swap option depends on your country

The swap partner must hold a licence or an exemption to offer exchange services in a country. The rules differ from market to market. The wallet checks your country before it shows the Swap screen, and it hides the option when the partner cannot serve you.

The check also applies while a trade is open. When your location changes to a blocked country, the screen stops new orders. A trade that already confirmed stays on the chain. The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-guide.md">ixcoin swap guide</a> shows the normal order flow in an available country.

## What a country block looks like

- The Swap screen does not appear in the main window.
- The menu entry is greyed out with a short notice.
- A quote shows a notice that the country is not served.
- An open order stops with a location notice.

Sending and receiving IXC, the transaction history, the fee estimator and the CSV export do not depend on the swap partner. They stay available. The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-wallet-no-kyc.md">ixcoin wallet no KYC guide</a> lists the functions that need no identity check.

## Checks on identity and market rules

In countries the partner serves, the provider can still ask for identity documents on some orders under its own rules. The request appears inside the Swap screen and the provider answers it. The wallet does not ask for documents for a hold or a send. The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-wallet-kyc.md">ixcoin wallet KYC guide</a> explains what a provider can ask for.

Do not change your location or use a hidden network to reach a blocked swap. A trade placed that way breaks the provider's terms and can be reversed or held. The <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet release</a> shows the notice from the partner when a country is blocked.

## Swap availability questions

### Why do I not see the Swap screen?

The swap partner is not licensed in your country, so the wallet hides the option. Sending and receiving IXC stay available.

### Can I swap if the feature is blocked where I live?

No. The wallet blocks the Swap screen for the whole country. Do not use a hidden network to bypass the block.

### Does a country block affect my coins?

No. Your keys and coins stay in your wallet. A country block only hides the swap feature.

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
- [Ixcoin wallet KYC guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-wallet-kyc.md)
- [Ixcoin wallet no KYC guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-wallet-no-kyc.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
