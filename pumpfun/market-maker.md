---
description: Run timed buys and sells from your own wallet set, with delay and slippage controls.
icon: wand-magic-sparkles
---

# Market Maker

The **Market Maker** page lets you run buy and sell activity for any token from a set of wallets. You can generate new wallets or import your own, fund them from a mother wallet, then buy and sell with a delay between transactions.

<figure><img src="../.gitbook/assets/market-maker.png" alt="Market Maker page"><figcaption><p>PumpFun → Market Maker</p></figcaption></figure>

{% hint style="info" %}
The page header may read **MANUAL BUY**. It is the same page as **Market Maker** in the sidebar.
{% endhint %}

## Settings

<figure><img src="../.gitbook/assets/market-maker-settings.png" alt="Market Maker settings and wallet buttons"><figcaption><p>Settings and wallet buttons</p></figcaption></figure>

| Setting | Description |
| --- | --- |
| **TOKEN ADDRESS** | The address of the token you want to trade. |
| **DELAY TIME (S)** | Seconds to wait between transactions, for example `1`. |
| **SLIPPAGE (%)** | The largest price movement you accept while a trade executes, for example `15`. If the price moves further, the trade fails instead of filling at a worse price. |
| **PRIVATE KEY OF MOTHER WALLET** | The wallet that funds your market-maker wallets when you click **DISPERSE SOL**. Click the key icon to show or hide the value. |

{% hint style="danger" %}
Use a **dedicated** mother wallet that holds only the SOL you plan to use. Never enter the private key of your main wallet. See [Security &#x26; Risk](../reference/security-and-risk.md).
{% endhint %}

## Wallet buttons

| Button | What it does |
| --- | --- |
| **REFRESH** | Reloads balances for your wallets. |
| **GENERATE WALLETS** | Creates new wallets. |
| **DOWNLOAD WALLETS** | Downloads your wallets as a backup file. |
| **SET SOL AMOUNT (BUY)** | Sets the SOL each selected wallet spends on a buy. |
| **SET TOKEN AMOUNT (SELL)** | Sets the percentage of tokens each selected wallet sells. |
| **SET DISPERSE SOL AMOUNT** | Sets how much SOL each selected wallet receives when you disperse. |
| **IMPORT WALLETS** | Adds wallets you already have. |

## Wallet table

| Column | Description |
| --- | --- |
| **#** | Row number. |
| **WALLET ADDRESS** | The wallet address. |
| **SOL BALANCE** | SOL in the wallet. |
| **TOKEN BALANCE** | Tokens in the wallet. |
| **SOL AMOUNT (BUY)** | SOL to spend when buying. |
| **TOKEN AMOUNT (SELL %)** | Percentage of tokens to sell. |
| **SOL AMOUNT (DISPERSE)** | SOL to send to the wallet when dispersing. |

Until you generate or import wallets, the table shows **NO WALLET**.

## Action buttons

<figure><img src="../.gitbook/assets/market-maker-actions.png" alt="Market Maker action buttons"><figcaption><p>Target wallet and the action buttons</p></figcaption></figure>

| Button | What it does |
| --- | --- |
| **COLLECT ALL SOL** | Moves SOL from your wallets to the **Target Wallet Address** entered at the bottom. |
| **DISPERSE SOL** | Sends SOL from the mother wallet to your selected wallets. |
| **BUY** | Buys the token from every selected wallet. |
| **SELL** | Sells the token from every selected wallet. |

## Run the Market Maker

1. Open **PumpFun → Market Maker**.
2. Paste the **TOKEN ADDRESS**.
3. Set **DELAY TIME (S)** and **SLIPPAGE (%)**.
4. Enter the **PRIVATE KEY OF MOTHER WALLET**.
5. Click **GENERATE WALLETS** or **IMPORT WALLETS**, then **DOWNLOAD WALLETS** to back them up.
6. Set the SOL and token amounts, then select your wallets.
7. Click **DISPERSE SOL** to fund them.
8. Click **BUY** or **SELL**.
9. When you are finished, enter a **Target Wallet Address** and click **COLLECT ALL SOL**.

## Tips

* Start with small amounts to see how the token behaves.
* A longer delay spreads your transactions out. A shorter delay executes them faster.
* Raise slippage only if trades keep failing, and remember that higher slippage means you accept a worse price.
* Click **REFRESH** after every action to see the latest balances.

## Related pages

* [Buy](buy.md)
* [Sell](sell.md)
* [Wallet Management](../guides/wallet-management.md)
