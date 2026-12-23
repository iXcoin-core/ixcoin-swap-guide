![iXcoin Wallet from Coinomi guide](assets/ixcoin-wallet-article-banner.png)

# Move IXC from Coinomi to Ixcoin Wallet

Your IXC stayed on the chain after the Coinomi delisting. Sweep it out.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Bring the coins to the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> and hold them with your own keys again.

Coinomi delisted Ixcoin in October 2020, and the app no longer shows an IXC balance for many users. The coins stayed on the Ixcoin chain. Coinomi published the derivation path for the coins it held in its delisting notice. Use that path to export the key, then sweep it into iXcoin Wallet.

<!-- ARTICLE-BODY-BEGIN -->

## Your IXC still exists after the Coinomi delisting

A delisting removes an asset from a wallet's interface. It does not remove coins from the chain. If you held IXC in Coinomi, the keys that control those coins were derived from your recovery phrase and the IXC path.

Open your Coinomi records and the delisting notice, and check that you still have the recovery phrase for the wallet. You will use that phrase only inside a recovery workflow you control, never on a website. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-guide.md">ixcoin wallet guide</a> explains how the official wallet stores keys.

## Export the IXC key from Coinomi

1. Confirm the Coinomi recovery phrase from your own backup.
2. Follow Coinomi's documented recovery steps for a delisted coin, using the IXC derivation path from its notice.
3. Recover the IXC address and find the private key export in the recovery workflow.
4. Copy the private key to an encrypted note on a device you control.
5. Close the recovery session and clear temporary files.

A derivation path is a short code that tells the wallet which keys to build from the phrase. The path in the Coinomi notice produces the addresses that held your IXC.

## Sweep the key into iXcoin Wallet

1. Install iXcoin Wallet on a clean computer and let it sync.
2. Back up the new wallet file first.
3. Open the File menu and choose Import Private Key.
4. Paste the exported key and sweep it to a fresh address in iXcoin Wallet.
5. Wait for the confirmation and compare the balance with your records.
6. Repeat for every address that held IXC.

The sweep moves the coins from the old key to a fresh address, so the old key cannot spend them again. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-backup-guide.md">ixcoin wallet backup guide</a> shows the copy and restore test for the new file.

The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-restore-guide.md">ixcoin wallet restore steps</a> cover a move to a second computer.

The <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet release</a> is the wallet that receives the swept coins.

## Coinomi migration questions

### My Coinomi wallet no longer shows IXC. What now?

Your coins are on the chain. Follow the Coinomi delisting notice, export the key for the IXC path and sweep it into iXcoin Wallet.

### Can I send IXC from Coinomi to iXcoin Wallet directly?

When the Coinomi build still offers an IXC send, send a small test amount to an address from iXcoin Wallet first. When it does not, use the key export and sweep.

### Is the sweep safe?

The sweep is a normal on-chain send signed by the old key. Keep the new wallet file backed up and never share the private key.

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
