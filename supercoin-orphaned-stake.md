![SuperCoin orphaned stake guide](assets/supercoin-wallet-article-banner.png)

# Orphaned Stake in SuperCoin: What It Means

Another block reached the network first. Your coins are fine.

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |


Keep <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the current SuperCoin wallet release</a> running and the orphaned-stake status clears on its own.

An orphaned stake means the block your wallet produced lost a race: another producer reached the network with a valid block for the same height first. The network keeps the winning block and your wallet returns to staking. No coins are lost, and there is nothing to fix.

<!-- ARTICLE-BODY-BEGIN -->

## How an orphan happens

Proof-of-Stake blocks arrive about every 20 seconds. On a global network, two producers can occasionally solve the same block at nearly the same moment. Nodes follow one chain and discard the other block, which becomes an orphan. Your stake keeps working as long as the wallet is open, unlocked and synced, as the <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-pos-vs-pow.md">proof-of-stake compared with proof-of-work guide</a> explains.

## What to do after an orphaned message

Check that the wallet is still synchronised and unlocked for staking. Give it time: rewards return when your stake is chosen for a later block. The routine that the wallet follows is in <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-guide.md">how to stake SuperCoin</a>.

If rewards stay paused after the message clears, the other causes are in <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-not-working.md">SuperCoin wallet not staking</a>.

## What an orphan is not

It is not a lost stake, not a double spend and not a reason to reinstall anything. Your balance stays visible in the wallet and the coins remain yours. Only a wallet that is closed, sleeping or behind the chain stops staking for a real reason, and then the message says something different.

## Keep the wallet healthy

Leave <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the latest SuperCoin-Qt release</a> open on a connected computer, unlocked for staking, and orphaned messages stay what they are: a normal part of a busy network.

## FAQ

### Are my coins lost when a stake is orphaned?

No. The network chose another block, and your coins stay in your wallet.

### Do I need to restake after a message about an orphan?

No. Staking continues while the wallet stays open, unlocked and synced.

### How often do orphans happen?

Rarely. Two valid blocks at the same height must reach the network almost together.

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

- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-not-working.md">SuperCoin wallet not staking</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-pos-vs-pow.md">Proof-of-Stake vs Proof-of-Work</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-guide.md">SuperCoin staking guide</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-rewards.md">SuperCoin staking rewards</a>
