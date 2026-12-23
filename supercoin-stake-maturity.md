![SuperCoin stake maturity coin age guide](assets/supercoin-wallet-article-banner.png)

# SuperCoin Stake Maturity and Coin Age Explained

One day to start, sixty days of growth, fifty confirmations to spend.

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |


Download <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the official SuperCoin wallet release</a> and watch the staking status in the wallet.

SuperCoin has three timing rules for staked coins. Coins must be held for at least 1 day before they can stake. Coin age stops growing after 60 days, so very old coins gain no extra weight. A newly minted stake needs 50 block confirmations before it can be spent.

<!-- ARTICLE-BODY-BEGIN -->

## The 1 day minimum hold

A wallet that just received coins cannot stake them straight away. The coins have to sit in the wallet for at least 1 day, which is why a fresh deposit does not earn at once. Leave the wallet open and connected while the coins mature, as the <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-guide.md">SuperCoin staking guide</a> sets out.

## The 60 day coin age limit

Coin age is the weight a coin builds while it waits. It stops accumulating after 60 days, so holding a coin that has already passed 60 days does not make it stronger. That limit is why splitting a balance across several addresses can spread the weight and why a single old address is not automatically the best staking setup.

## The 50 confirmation wait

When your stake produces a block, the reward is new coins that must mature. A new stake needs 50 block confirmations before it can be spent, which is longer than the 3 confirmations a normal payment needs. The confirmation rules are in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-confirmations-time.md">how many confirmations a SuperCoin transaction needs</a>.

## Why the rules shape your reward

Rewards depend on stake size, coin age and the share of the supply that others are staking, as the <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-rewards.md">SuperCoin staking rewards guide</a> explains. A wallet that goes offline during the maturation window delays the start.

If the wallet is stuck, the steps in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-not-syncing.md">SuperCoin wallet not syncing</a> come first.

Install <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the latest SuperCoin-Qt release</a> and check the wallet's staking status after any large deposit.

## FAQ

### Why does a new deposit not stake at once?

The coins must be held for at least 1 day before they can stake.

### Do old coins earn more?

Coin age stops growing after 60 days, so coins older than that carry no extra weight.

### Why can I not spend a staking reward yet?

A newly minted stake needs 50 confirmations before it can be spent.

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

- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-rewards.md">SuperCoin staking rewards</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-guide.md">SuperCoin staking guide</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-confirmations-time.md">SuperCoin confirmations guide</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-not-syncing.md">SuperCoin wallet not syncing</a>
