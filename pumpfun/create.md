---
description: Define your token, prepare your wallets and launch on Pump.fun.
icon: rocket
---

# Create

The **Create** page is where a project becomes a live token. On the left you describe the token. On the right you prepare the wallets that fund and buy it at launch.

<figure><img src="../.gitbook/assets/create.png" alt="Create page"><figcaption><p>PumpFun → Create</p></figcaption></figure>

{% hint style="info" %}
Open it from **PumpFun → Create** in the sidebar, or click **GO TO** on a project in the [Dashboard](../dashboard/dashboard.md).
{% endhint %}

## Create Meme Token (left panel)

Fields marked with * are required.

<figure><img src="../.gitbook/assets/create-token-form.png" alt="Create Meme Token form" width="480"><figcaption><p>The Create Meme Token form</p></figcaption></figure>

| Field | Required | Description |
| --- | --- | --- |
| **NAME** | Yes | The full name of your token as it appears on Pump.fun. |
| **SYMBOL** | Yes | The short ticker, for example `AAA`. |
| **LOGO** | No | Click the upload button and choose an image file. Square images work best. |
| **TELEGRAM URL** | No | Link to your community chat. |
| **WEBSITE URL** | No | Link to your project website. |
| **TWITTER URL** | No | Link to your X (Twitter) profile. |
| **DESCRIPTION** | No | A short pitch that tells people what your token is about. |

Click **CREATE METADATA** when you are happy with the details. This prepares your token's name, symbol, image, description and links so that it can be launched.

{% hint style="warning" %}
Check spelling, symbol and logo carefully before you launch. Token details are set when the token is created.
{% endhint %}

## Launch setup (right panel)

<figure><img src="../.gitbook/assets/create-launch-setup.png" alt="Launch setup panel"><figcaption><p>Project name, Max Amount, token address, Zombie Wallet and Sniper Wallet Count</p></figcaption></figure>

| Item | Description |
| --- | --- |
| **Project name** | The project you are working in, for example `A-1`. |
| **Max Amount** | The most tokens that can be bought from the Pump.fun bonding curve (`793,100,000`). Keep the total of **Tokens to Buy** below this number. |
| **TOKEN ADDRESS** | The address of your token. Click the copy icon to copy it. |
| **ZOMBIE WALLET** | The project's main wallet. It deploys the token and is the wallet you fund with SOL. Its address is shown with a copy icon. |
| **SNIPER WALLET COUNT** | How many wallets should buy your token at launch. Enter a number, then click **GENERATE WALLETS**. |
| **Selected / Token balance** | How many wallets you have ticked, and the token balance of your project wallets. |

### Wallet table

<figure><img src="../.gitbook/assets/create-wallet-table.png" alt="Wallet buttons and wallet table"><figcaption><p>Wallet buttons and the wallet table</p></figcaption></figure>

| Column | Description |
| --- | --- |
| **#** | Row number. |
| **ADDRESS** | The wallet address. Click the copy icon to copy it. |
| **SOL BALANCE** | SOL currently in the wallet. |
| **TOKEN BALANCE** | Tokens currently in the wallet. |
| **TOKENS TO BUY** | How many tokens this wallet buys at launch. |
| **ADDITIONAL SOL** | Extra SOL to send to this wallet on top of the buy cost, to cover fees and later trades. |

Use the checkbox at the top of the table to select all wallets, or tick wallets one by one.

### Wallet buttons

| Button | What it does |
| --- | --- |
| **GENERATE WALLETS** | Creates the number of wallets you entered in **Sniper Wallet Count**. |
| **DOWNLOAD WALLETS** | Downloads your project wallets as a file for backup. |
| **SET SOL AMOUNT** | Sets the **Additional SOL** value for the selected wallets. |
| **SET TOKEN AMOUNT** | Sets the **Tokens to Buy** value for the selected wallets. |

{% hint style="info" %}
Some buttons stay greyed out until their requirements are met, for example until wallets exist or are selected.
{% endhint %}

### Action buttons

<figure><img src="../.gitbook/assets/create-actions.png" alt="Action buttons"><figcaption><p>Target wallet and the action buttons</p></figcaption></figure>

| Button | What it does |
| --- | --- |
| **COLLECT ALL SOL** | Moves SOL from your project wallets to the **Target Wallet Address**. |
| **SIMULATE** | Tests the launch without spending SOL, so you can catch problems first. |
| **DISPERSE SOL** | Sends SOL from the Zombie Wallet to your selected wallets. |
| **CREATE & BUY** | Creates your token on Pump.fun and runs the buys from your selected wallets. |
| **DISPERSE TOKENS** | Distributes tokens across your project wallets. |

**TARGET WALLET ADDRESS** is the address that receives funds when you collect. Always double-check it before you click **COLLECT ALL SOL**.

## Recommended order

1. Enter your token details and click **CREATE METADATA**.
2. Enter **Sniper Wallet Count** and click **GENERATE WALLETS**.
3. Set **Tokens to Buy** and **Additional SOL** with **SET TOKEN AMOUNT** and **SET SOL AMOUNT**.
4. Click **DOWNLOAD WALLETS** and back up the file.
5. Fund the Zombie Wallet, then click **DISPERSE SOL**.
6. Click **SIMULATE** and fix anything that fails.
7. Click **CREATE & BUY**.

For a complete walkthrough with a checklist, see [Launch Your First Token](../guides/launch-your-first-token.md).

{% hint style="danger" %}
Never share your downloaded wallet file. See [Security &#x26; Risk](../reference/security-and-risk.md).
{% endhint %}

## Related pages

* [Buy](buy.md)
* [Sell](sell.md)
* [Transfer](transfer.md)
* [Wallet Management](../guides/wallet-management.md)
