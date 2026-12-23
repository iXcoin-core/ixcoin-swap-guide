![iXcoin Wallet USDT TRC20 guide](assets/ixcoin-wallet-article-banner.png)

# USDT TRC20 in Ixcoin Wallet: Support and Network Checks

Hold and receive USDT on TRC20, and check the network before every send.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Use the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> for USDT TRC20 balances and swaps.

Ixcoin Wallet supports USDT on the TRC20 network next to Ixcoin (IXC). A TRC20 address starts with the letter T. USDT also runs on other networks, and coins sent to the wrong network can be lost. Check the network on the send screen and in the swap quote before you confirm.

<!-- ARTICLE-BODY-BEGIN -->

## USDT on TRC20 inside iXcoin Wallet

USDT is a stablecoin issued by a company and tracked on several blockchains. TRC20 is the token standard on the Tron network. Ixcoin Wallet handles USDT on TRC20 with its own balance, receive address and send screen.

The wallet shows the network next to the asset name. A TRC20 address begins with T, and the wallet rejects an address that belongs to a different network before the send. The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-usdt-erc20.md">USDT ERC20 and TRC20 comparison</a> explains how the two networks differ.

## Check the network before any USDT transfer

1. Open the receive screen for USDT and confirm that the network line says TRC20.
2. Copy the T address. The wallet also shows a QR code for the same address.
3. When you send USDT, paste the recipient address and read the network line again.
4. Compare the first characters and the last characters of the address with the source.
5. Confirm the amount and the network fee, then send a small test amount first.

A network mistake cannot be reversed. The sender and the recipient must use the same network. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-fees.md">ixcoin wallet fees guide</a> explains the network fee shown before the send.

## Swap BTC or IXC to USDT TRC20

The Swap screen converts IXC or BTC to USDT on TRC20. Pick the source asset and USDT as the target, then check that the target line says TRC20. The quote shows the rate, the provider spread and the network fee. The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-guide.md">ixcoin swap guide</a> covers the full order flow.

The <a href="https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-to-usdt.md">ixcoin to USDT swap steps</a> walk through an IXC trade from the amount screen to the balance check.

The <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet release</a> keeps the network label visible in every USDT field.

## USDT TRC20 questions

### Does Ixcoin Wallet hold USDT?

Yes. The wallet holds USDT on TRC20 and shows its balance next to IXC.

### How to swap btc to usdt trc20?

Open Swap, pick BTC as the source and USDT as the target, and check that the USDT line says TRC20 before you confirm.

### Why does the wallet reject my USDT address?

The address belongs to a different network. USDT on TRC20 needs a T address on the Tron network.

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

- [USDT ERC20 and TRC20 comparison](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-usdt-erc20.md)
- [Ixcoin swap guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-guide.md)
- [Ixcoin to USDT swap steps](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-to-usdt.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
