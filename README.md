![iXcoin Wallet guides for swaps and exchanges](assets/ixcoin-wallet-guides-how-to-hub-banner.png)

# Ixcoin Swap Guide: Exchange IXC for BTC and USDT

Guides for swapping IXC with BTC and USDT inside iXcoin Wallet, fees, networks, country limits and wallet moves.

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


> Swap from the wallet you already control, read the quote before you confirm and check the network before any USDT send.

## What this guide set solves

Ixcoin Wallet includes a swap screen that exchanges IXC for BTC and USDT through a partner. The swap runs inside the desktop wallet, and your keys stay in your wallet for the whole trade. That makes the trade simple, and it also means the user has to understand the quote, the fee, the country check and the USDT network before anything is sent.

This repository answers those questions in task guides. Each guide opens with the short answer, then gives the steps with the names of the screens and buttons you see in the app. The set covers trades in both directions, the fees and slippage that shape the rate, what to check when a swap fails, the country availability check, and why holding and swapping do not need an identity document.

The guides also cover the choices around the swap: the difference between a non-custodial wallet and an exchange account, the criteria for comparing desktop wallets, USDT on TRC20 compared with ERC20, and how to move IXC from an older wallet into the current release. Start with the [Ixcoin swap guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-guide.md) if you want the end-to-end flow.

## Guides by need

### Swap steps and core flow

- [Ixcoin swap guide](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-guide.md) walks through the swap screen from the amount you type to the asset you receive.
- [Swap IXC to BTC](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-to-btc.md) shows the IXC to Bitcoin trade, the quote and the confirmation step in order.
- [Swap IXC to USDT](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-to-usdt.md) shows the IXC to USDT trade and the balance check after the order completes.

### Fees, rates and failed swaps

- [Ixcoin swap fees](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-fees.md) explains the partner fee, the network fee and slippage in the quote before you confirm.
- [Ixcoin swap failed](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-failed.md) lists what to check when a swap fails or stays pending, and when a retry is safe.

### Country limits, KYC and ID

- [Ixcoin swap restricted countries](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-swap-restricted-countries.md) explains how the partner checks your country and what to do when a region is blocked.
- [Ixcoin Wallet KYC](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-wallet-kyc.md) explains when the swap partner asks for an identity check and which checks the wallet itself runs.
- [Ixcoin Wallet without KYC](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-wallet-no-kyc.md) separates holding and sending coins from the swap partner's checks.

### USDT networks and wallet choice

- [USDT TRC20 in Ixcoin Wallet](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-usdt-trc20.md) explains how TRC20 USDT shows in the wallet and how to check the network label.
- [USDT ERC20 vs TRC20](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-usdt-erc20.md) compares the two networks and explains which one iXcoin Wallet supports.
- [Ixcoin Wallet is non-custodial](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-wallet-non-custodial.md) explains how the wallet signs transactions locally and why the provider never holds your keys.
- [Best Bitcoin desktop wallet](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-best-desktop-wallet.md) gives six checks to compare wallets on keys, releases, fees and features.

### Move coins from other wallets

- [Move IXC from Coinomi](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-wallet-from-coinomi.md) covers a Coinomi wallet after the delisting and the sweep into iXcoin Wallet.
- [Move IXC from Electrum](https://github.com/iXcoin-core/ixcoin-swap-guide/blob/HEAD/ixcoin-wallet-from-electrum.md) covers an Electrum-style fork and the import and sweep into the official wallet.

## Common problems and quick fixes

A swap is refused for your country. The partner decides availability by region, and the screen shows the notice. The country guide explains the check and what a VPN does not change.

A swap failed after you confirmed. Check the transaction history and the status of the order before you try again. The swap-failed guide lists the common causes and the safe retry order.

The USDT is not in your wallet after the trade. Check that the wallet shows the network label for the asset you selected. The TRC20 guide explains the address check and the network label.

You are not sure what the fee is. Open the quote before you confirm and read the partner fee and the network fee. The fees guide explains each line and how slippage changes the result.

## Questions people ask

### Does the wallet swap without an account?

The swap runs in the desktop wallet with no wallet account login. You confirm each order in the app, and the quote appears before you confirm.

### Which USDT network does the wallet use?

The wallet shows USDT on TRC20 and labels the network next to the asset. The ERC20 guide explains the difference between the two networks.

### Can I send IXC to BTC directly?

No. The swap converts one asset to the other inside the wallet. A direct send between chains is a wrong-chain transfer and cannot be recovered.

### Where do the swapped coins go?

The received asset appears in the wallet after the order completes. Your keys stay in your wallet for the whole trade.

## About and license

These guides are maintained on the [iXcoin-core account](https://github.com/iXcoin-core) for the official iXcoin Wallet. The code is open under the [MIT license](https://github.com/iXcoin-core/ixcoin-core-wallet/blob/HEAD/LICENSE). Use the [release page](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest) for the current version and every file hash, and read the [network status guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-network-status.md) for the state of the Ixcoin chain.
