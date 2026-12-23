![SuperCoin proof of stake vs proof of work guide](assets/supercoin-wallet-article-banner.png)

# SuperCoin Proof-of-Stake vs Proof-of-Work

X11 mining ended in 2014. Staking has secured the chain since then.

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |


Download <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the current SuperCoin wallet release</a> to stake on the pure Proof-of-Stake network.

SuperCoin launched in May 2014 on a hybrid network that used X11 Proof-of-Work alongside Proof-of-Stake. Version 2.1.2 in August 2014 moved the chain to pure Proof-of-Stake. Since then holders who keep their wallet online produce the blocks, and mining hardware no longer creates new SUPER.

<!-- ARTICLE-BODY-BEGIN -->

## What proof-of-work did

Proof-of-work asked computers to solve a hash puzzle before they could add a block. SuperCoin used X11, a chain of eleven hash functions, and Proof-of-Work blocks arrived every 90 seconds. That phase also carried superblocks: one every 3 hours paid 4 times the normal reward, one a day paid 16 times, and one every 5 days paid 128 times. The launch funding was a mini-IPO of 5% of the Proof-of-Work coins, with no other premine. The wider coin history is in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-what-is.md">what SuperCoin is</a>.

## What proof-of-stake does today

Proof-of-Stake uses the coins a holder keeps in the wallet as the stake. When the stake is chosen, the wallet signs a block and the holder earns a reward. Proof-of-Stake blocks arrive about every 20 seconds, and the network no longer needs mining hardware. The day-to-day routine is in <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-guide.md">how to stake SuperCoin</a>.

## X11 and mining today

X11 belongs to the Proof-of-Work years. Since August 2014 new coins have come from staking, so a miner costs electricity and produces nothing on the SuperCoin network. A computer running the desktop wallet with a balance can stake; a mining rig cannot.

## Bonus blocks after the switch

The Proof-of-Stake superblock adds a 1,024-coin bonus to a normal stake with roughly a 1 in 5 million coin-day chance. The reward structure for both eras is in <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-superblocks.md">SuperCoin superblocks</a>.

The reward rate that followed the switch is in <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-rewards.md">SuperCoin staking rewards</a>.

Install <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the latest SuperCoin-Qt release</a> to start staking on the current chain today.

## FAQ

### Can I mine SuperCoin?

No. The chain has run on pure Proof-of-Stake since August 2014.

### What is X11?

X11 is the hashing algorithm SuperCoin used in its Proof-of-Work phase, chaining eleven hash functions.

### Why did SuperCoin change to staking?

Proof-of-Stake secures the chain with the coins holders already keep in their wallets, and the change shipped in version 2.1.2.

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

- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-guide.md">SuperCoin staking guide</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-what-is.md">What SuperCoin is</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-superblocks.md">SuperCoin superblocks</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-rewards.md">SuperCoin staking rewards</a>
