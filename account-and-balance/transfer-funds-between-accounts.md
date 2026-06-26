---
description: >-
  How to move funds between Account Balance, Trading Account, and Perpetual
  Account, and which transfers apply to your account type.
icon: money-bill-transfer
---

# How to Transfer Funds Between Accounts

Yellow.pro lets you transfer funds between different account balances depending on your account type. This guide explains how to access transfers and which transfers apply to your account.

## Before You Start

* Google Sign-in users can transfer between Account Balance (`Yellow Wallet`), Trading Account (`Spot Account`), and Perpetual Account.
* External wallet users only transfer between Trading Account (`Spot Account`) and Perpetual Account.
* Funds locked in open orders or active positions may not be available — see [Why Funds May Not Be Transferable](why-funds-not-transferable.md).

For how long each transfer takes and how to track it, see [Understanding Transfers on Yellow.pro](understanding-transfers.md).

{% tabs %}
{% tab title="Google Sign-in" %}
### Account Balance → Trading Account (`Spot Account`)

**When to use:** moving deposited funds from Account Balance into the Trading Account so you can trade on Spot markets.

1. Open the Assets page: `yellow.pro/assets`
2. Click **Transfer**.
3. Select the asset and amount.
4. Confirm the transfer.

<figure><img src="../.gitbook/assets/Transfer-acc-balance-To-Trading-account.gif" alt=""><figcaption><p>Account Balance To Trading Account Transfer</p></figcaption></figure>

The window shows **From:** Account Balance (`Yellow Wallet`) → **To:** Trading Account (`Spot Account`). This is a blockchain-based transfer and may take time depending on network conditions.

### Trading Account → Account Balance (`Yellow Wallet`)

**When to use:** moving funds back to Account Balance before withdrawing to your external wallet.

1. Open the Assets page: `yellow.pro/assets`
2. Click **Transfer**.
3. Select Account Balance as the destination.
4. Select the asset and amount.
5. Confirm the transfer.

<figure><img src="../.gitbook/assets/transfer-perp-to-spot.gif" alt=""><figcaption><p>Perpetual Account -> Spot Account -> Account Balance Transfer</p></figcaption></figure>

This is also a blockchain-based transfer and may take time.

### Trading Account (`Spot Account`) ↔ Perpetual Account

**When to use:** moving funds between Spot trading and perpetual trading.

1. Open the Perpetuals page: `yellow.pro/assets/perps`
2. Click **Transfer**.
3. Select the asset and amount.
4. Confirm the transfer.

<figure><img src="../.gitbook/assets/spot-to-perp-transfer.gif" alt=""><figcaption><p>Transfer Between Trading (Spot) and Perpetual Account</p></figcaption></figure>

This is an internal platform transfer and normally reflects instantly.
{% endtab %}

{% tab title="External Wallet" %}
External wallet users do not use Account Balance (`Yellow Wallet`). The only available transfer is between Trading Account (`Spot Account`) and Perpetual Account.

1. Open the Perpetuals page: `yellow.pro/assets/perps`
2. Click **Transfer**.
3. Select the asset and amount.
4. Confirm the transfer.

<figure><img src="../.gitbook/assets/spot-to-perp-transfer.gif" alt=""><figcaption><p>Trading (Spot Account) To Perpetual Account Transfer</p></figcaption></figure>

This transfer is internal and normally completes instantly.
{% endtab %}
{% endtabs %}

## If a Transfer Doesn't Complete

Internal Trading Account ↔ Perpetual Account transfers should be instant; blockchain-based Account Balance ↔ Trading Account transfers can stay pending during network congestion. For processing times, statuses, and step-by-step troubleshooting, see [Understanding Transfers on Yellow.pro](understanding-transfers.md).

## Related Articles

* [Understanding Your Balances](understanding-your-balances.md)
* [Understanding Transfers on Yellow.pro](understanding-transfers.md)
* [Why Funds May Not Be Transferable](why-funds-not-transferable.md)
