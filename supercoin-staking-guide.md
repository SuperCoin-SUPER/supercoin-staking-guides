![SuperCoin staking guide](assets/supercoin-wallet-article-banner.png)

# How to Stake SuperCoin and Earn Rewards

Keep the wallet open, unlocked and synced, and the balance stakes.

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |


Install <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the official SuperCoin wallet release</a> on a computer that can stay on and connected.

To stake SuperCoin, hold SUPER in SuperCoin-Qt, let the wallet sync, unlock it for staking and leave the app open and online. The network uses your balance to produce blocks, and the wallet signs a block and earns a reward each time your stake is chosen. Coins need at least 1 day in the wallet before they can stake.

<!-- ARTICLE-BODY-BEGIN -->

## What staking needs

SuperCoin has run on pure Proof-of-Stake since version 2.1.2, so the holders who stake secure the whole chain. Four things have to be true at the same time: the wallet is fully synchronised, the coins are mature, the wallet is unlocked for staking, and the app is running on a connected computer.

## Stake from your own wallet

1. Install the current release and wait for the wallet to download the full blockchain.
2. Receive SUPER to an address from the Receive tab, or open a wallet file that already holds coins.
3. Leave the coins in the wallet for at least 1 day so they mature and can stake.
4. Unlock the wallet for staking, or for staking only when the option is offered. The steps are in <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-unlock-for-staking.md">unlock SuperCoin wallet for staking only</a>.
5. Keep SuperCoin-Qt open, connected and the computer awake.

## How the rewards work

Rewards depend on how many coins you stake, how long they have matured and how much of the total supply other people are staking. The original specification set a variable rate: 100% in the first year, 50% in the second, and about 1% a year since the third year. That is not a fixed promise, and the <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-stake-maturity.md">SuperCoin stake maturity guide</a> explains coin age and the 50-confirmation wait.

## When staking stops

Staking halts when the wallet closes, the computer sleeps, the connection drops or the wallet falls behind the chain. A new stake also needs 50 confirmations before it can be spent. If the balance does not produce rewards, the fixes are in <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-not-working.md">SuperCoin wallet not staking</a>.

## Staking safely

Encrypt the wallet and back up the wallet file before you start. Never send your wallet file to a staking service, a pool or a person who offers to stake for you. Install <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the latest SuperCoin-Qt release</a> and check that the wallet shows the staking status before you walk away.

## FAQ

### Can I stake with the wallet closed?

No. Staking happens only while the wallet is open, unlocked for staking and synchronised.

### How soon do new coins stake?

Coins must be held for at least 1 day before they can stake.

### Do I need a stake pool?

No. SuperCoin-Qt stakes your balance directly from your own wallet.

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

- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-stake-maturity.md">SuperCoin stake maturity</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-unlock-for-staking.md">Unlock for staking only</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-not-working.md">SuperCoin wallet not staking</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-rewards.md">SuperCoin staking rewards</a>
