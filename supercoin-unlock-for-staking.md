![SuperCoin unlock for staking only guide](assets/supercoin-wallet-article-banner.png)

# Unlock SuperCoin Wallet for Staking Only

Stake without leaving your coins open to a send.

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |


Run <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the current SuperCoin wallet release</a>, which offers the staking unlock on an encrypted wallet.

An encrypted SuperCoin wallet has to be unlocked before it can stake. When the wallet offers the option to unlock for staking only, use it: the app can sign new blocks but cannot send your coins. Lock the wallet fully again before you leave the computer unattended for a long time.

<!-- ARTICLE-BODY-BEGIN -->

## Why an encrypted wallet cannot stake while locked

Locking the wallet removes the passphrase from memory, so the app cannot sign anything. Staking needs a signature for every block your stake produces, which is why the wallet asks you to unlock. Encrypting first is still the right order, and the steps are in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-encrypt.md">encrypt your SuperCoin wallet</a>.

## Unlock for staking, step by step

1. Open SuperCoin-Qt and wait until it is fully synchronised.
2. Open the unlock option for the wallet.
3. Choose unlock for staking only when the option is offered, and enter your passphrase.
4. Leave the app open and the computer awake while it stakes. The routine is in <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-guide.md">how to stake SuperCoin</a>.
5. Lock the wallet fully again when you step away for a long period.

## What staking-only unlock protects

A staking-only unlock keeps the spending side of the wallet shut while the staking side works, so a person at your keyboard cannot empty the balance during the session. The wider protection steps are in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-wallet-safe.md">is the SuperCoin wallet safe</a>.

## When no staking-only option appears

If a build offers only a full unlock, unlock it only for the hours you plan to stake, then lock it again. Keep the passphrase on paper and away from the computer. Staking stops when the wallet locks, so a full unlock that you lock again after an hour only pauses rewards for that time. Install <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the latest SuperCoin-Qt release</a> and check the unlock options on the wallet menu.

## FAQ

### Why does my wallet need to be unlocked for staking?

Because the app signs each block your stake produces, and a locked wallet cannot sign.

### Is staking-only unlock as safe as a full lock?

It is safer than a full unlock, and still weaker than a locked wallet. Lock the wallet fully when you step away for a long time.

### Does locking stop my rewards?

It pauses staking while the wallet is locked. Unlock again when you are back.

<!-- ARTICLE-BODY-END -->

## How to install SuperCoin

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe">supercoin-wallet-v2.01.12-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `99c2a3e050cdaedec00e7782bb59eb442e5edd89fa7c348e1aae76988a896c15`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg">supercoin-wallet-v2.01.12-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `3435a5f44e96419b9dc03d85269b4ab6dfa04ae6da007498fa0a37079acd5d31`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip && unzip -o app.zip && chmod +x supercoin-wallet && ./supercoin-wallet
```

Manual install:
1. Download <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip">supercoin-wallet-v2.01.12-linux.zip</a>.
2. Extract the archive.
3. Run `supercoin-wallet`.

Check the download: run the command below and compare the result with `ecf6d8bb8cc666110f1c34ed128225b21ef6cd1766907901442a368265fbf585`.

```bash
sha256sum app.zip
```


## Related guides

- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-encrypt.md">Encrypt the SuperCoin wallet</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-guide.md">SuperCoin staking guide</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-wallet-safe.md">SuperCoin wallet safety</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-not-working.md">SuperCoin wallet not staking</a>
