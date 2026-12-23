![iXcoin Wallet from Electrum guide](assets/ixcoin-wallet-article-banner.png)

# Move IXC from an Electrum Fork to Ixcoin Wallet

Export the key, sweep it into the official wallet and leave the old file behind.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Move to the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> and keep your IXC on the official desktop client.

An Electrum-style IXC fork holds keys in its own file and can export a private key for an address. Use that export to sweep the coin into iXcoin Wallet, then check the balance and retire the old file. The sweep is a normal on-chain send from the old key to an address in your new wallet.

<!-- ARTICLE-BODY-BEGIN -->

## When an Electrum fork holds your IXC

An Electrum-style fork is a separate wallet program with a separate file format. It reads the Ixcoin chain but does not use the wallet.dat file format of the official client. The Ixcoin Wallet team publishes the official desktop app on the iXcoin-core GitHub account. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-guide.md">ixcoin wallet guide</a> covers the official install.

If the old fork still opens and shows your balance, export the private key for each funded address. A seed phrase from another wallet is not a key for this chain, and you never send that phrase to a website or a person.

## Export the key from the old wallet

1. Open the old Electron-style wallet on a computer you trust.
2. Find the private key export for the funded IXC address.
3. Copy the key to an encrypted note or a password manager.
4. Do not paste the key into a website or a chat.
5. Close the old wallet.

Keep the old wallet file until the sweep confirms. A copy of the old file is a backup of the key you are about to move.

## Import the key into iXcoin Wallet and sweep it

1. Install iXcoin Wallet on a clean computer and let it sync.
2. Back up the new wallet file before you import anything.
3. Open the File menu and choose Import Private Key.
4. Paste the exported key and confirm the sweep to a fresh address in iXcoin Wallet.
5. Wait for the transaction to confirm and check the balance.
6. Repeat for each funded address, then mark the old file as retired.

The import tool sweeps the funds to a fresh address so the old key cannot spend again. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-backup-guide.md">ixcoin wallet backup guide</a> shows the backup and restore test for the new file.

The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-restore-guide.md">ixcoin wallet restore steps</a> explain how to bring the file to another computer.

The <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet release</a> is the wallet that receives the swept coins.

## Electrum migration questions

### Can I use my Electrum seed phrase in iXcoin Wallet?

No. iXcoin Wallet uses a wallet file and has no seed phrase screen. Import the private key for each funded address instead.

### Is the old wallet fork still safe to use?

Treat it as a migration source only. Move the keys to the official wallet, check the balance and stop using the old file for new coins.

### What if the sweep does not show the full balance?

Check that the exported key covers every funded address in the old wallet. Each address needs its own export.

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

- [Ixcoin wallet restore steps](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-restore-guide.md)
- [Ixcoin wallet backup guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-backup-guide.md)
- [Ixcoin wallet guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-guide.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
