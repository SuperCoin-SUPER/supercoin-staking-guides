![SuperCoin staking guides hub](assets/supercoin-wallet-guides-hub-banner.png)

# SuperCoin Staking Guides

Stake SUPER from your own wallet and read the rewards with care.

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |


> SuperCoin has run on pure Proof-of-Stake since version 2.1.2 in August 2014. These guides cover the rules that decide when your balance produces a block.

## What this guide set solves

Staking on SuperCoin is done by the desktop wallet, not by a pool or a website. The wallet uses the SUPER you hold as your stake, signs a block when your stake is chosen, and adds the reward to your balance. That sounds simple until the wallet sits silent: the app needs a full sync, an unlocked wallet, mature coins and a computer that stays awake. These guides cover each of those conditions in plain language, with the numbers from the network specification. Rewards are never a fixed rate, so the pages explain what the rate has been, what your own balance can expect and why a small stake waits longer between blocks. Start with the staking routine, then use the fix pages whenever the status in your wallet looks wrong.

## Staking guides

- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-guide.md">How to stake SuperCoin</a> is the starting routine, from a synced wallet and mature coins to the first block your stake produces.
- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-not-working.md">SuperCoin wallet not staking</a> checks the four causes in order: sync, lock, maturity and a sleeping computer.
- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-rewards.md">SuperCoin staking rewards</a> explains the variable rate, why small balances stake less often and what the specification set.
- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-stake-maturity.md">SuperCoin stake maturity and coin age</a> covers the 1 day minimum hold, the 60 day coin age limit and the 50 confirmation wait.
- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-unlock-for-staking.md">Unlock SuperCoin wallet for staking only</a> lets the wallet sign blocks without leaving your coins open to a send.
- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-orphaned-stake.md">Orphaned stake in SuperCoin</a> explains the message that appears when another block reached the network first.
- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-pos-vs-pow.md">SuperCoin Proof-of-Stake vs Proof-of-Work</a> compares the two consensus models and explains why mining ended.
- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-superblocks.md">SuperCoin superblocks</a> describes the Proof-of-Work bonus schedule and the 1,024-coin Proof-of-Stake bonus block.

## Staking rules worth knowing

- Proof-of-Stake blocks arrive about every 20 seconds.
- Coins must be held in the wallet for at least 1 day before they can stake.
- Coin age stops growing after 60 days, so very old coins gain no extra weight.
- A newly minted stake needs 50 block confirmations before it can be spent.
- Staking stops when the wallet closes, the computer sleeps or the connection drops.
- A Proof-of-Stake superblock adds a 1,024-coin bonus with roughly a 1 in 5 million coin-day chance.

## Common problems and quick fixes

- The wallet is synced but nothing stakes. Unlock the wallet for staking, which the unlock guide covers step by step.
- Rewards did not start after a deposit. The coins are still maturing; the maturity guide explains the one-day wait.
- The computer was asleep overnight. Staking paused with it, and the staking routine brings it back once the wallet stays awake.
- The wallet shows an orphaned stake. Nothing is lost, and the orphan page explains why the balance carries on.
- Staking still does not start. Use the current release from the download block above and check the four causes in the not-staking guide.

## Questions people ask

### Do I need a stake pool or a staking service?

No. SuperCoin-Qt stakes directly from your own wallet. Never send your wallet file or coins to a service that offers to stake for you.

### Is the staking reward a fixed percentage?

No. The specification set 100% in the first year and 50% in the second, and the rate has been about 1% a year since the third year. Your own rewards also depend on your balance, coin age and how much other people stake.

### Can I stake with coins left on an exchange?

No. Coins on an exchange are held by the exchange and do not stake for you.

### What happens to my coins if a block is orphaned?

Nothing. Another block won the race, the network keeps that block and your wallet returns to staking.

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


## About these guides

These pages describe staking in the official SuperCoin Wallet for SuperCoin (SUPER). They are general information, not investment advice, and no return is promised. For install, backup and security tasks, see the <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides">SuperCoin Wallet guides repository</a>. For the wallet download, start at the <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet">SuperCoin Wallet repository</a>.
