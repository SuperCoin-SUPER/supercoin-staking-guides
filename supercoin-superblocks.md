![SuperCoin superblocks guide](assets/supercoin-wallet-article-banner.png)

# SuperCoin Superblocks: Bonus Blocks Explained

Bonus rewards from the mining years and a 1,024-coin stake bonus.

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |


Install <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the official SuperCoin wallet release</a> to stake on the network that pays the Proof-of-Stake bonus.

A superblock is a SuperCoin block that pays a bonus on top of the normal reward. In the Proof-of-Work phase the schedule was fixed by time. On the Proof-of-Stake chain a superblock adds a 1,024-coin bonus to a normal stake, with roughly a 1 in 5 million coin-day chance.

<!-- ARTICLE-BODY-BEGIN -->

## The Proof-of-Work schedule

During the X11 mining years a block every 3 hours paid 4 times the normal reward. One block a day paid 16 times, and one every 5 days paid 128 times. Those bonuses were part of the original coin design, and the mining phase ended when version 2.1.2 moved the chain to pure Proof-of-Stake. The switch is explained in <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-pos-vs-pow.md">SuperCoin Proof-of-Stake vs Proof-of-Work</a>.

## The Proof-of-Stake bonus

On the current chain a superblock adds 1,024 coins to a normal stake. The chance is roughly 1 in 5 million per coin-day, which makes it rare for any single wallet. You do not opt in or do anything extra: the wallet stakes as usual, and the bonus arrives if the block qualifies. The normal reward rules sit in <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-rewards.md">SuperCoin staking rewards</a>.

## Superblocks and the coin history

The schedule belongs to the design SuperCoin launched with in May 2014, and only the mini-IPO of 5% of the Proof-of-Work coins was ever sold. The wider timeline is in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-what-is.md">what SuperCoin is</a>.

## What a holder should expect

Treat a superblock as a rare bonus, not income you plan around. Keep the wallet open and unlocked for staking, and check the transaction history after any block your stake produces. Install <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the latest SuperCoin-Qt release</a> and leave the rest to the network.

## FAQ

### What were superblocks?

Bonus blocks in the SuperCoin design. The Proof-of-Work phase paid 4, 16 and 128 times the normal reward on a set schedule.

### How much is the Proof-of-Stake superblock bonus?

It adds 1,024 coins to a normal stake.

### How often does a superblock happen?

Roughly once in 5 million coin-days, so it is rare and random.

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

- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-pos-vs-pow.md">Proof-of-Stake vs Proof-of-Work</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-rewards.md">SuperCoin staking rewards</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-what-is.md">What SuperCoin is</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-guide.md">SuperCoin staking guide</a>
