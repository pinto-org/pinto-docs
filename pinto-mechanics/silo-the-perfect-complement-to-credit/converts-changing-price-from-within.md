# Converts: Changing Price from Within

At a high level, there are three primary incentive structures in place within the protocol.

1. The [Stalk System](the-stalk-system-defis-first-bank-run-minimization-mechanism.md) creates an incentive to Deposit value into the Silo and leave that value Deposited.
2. The [Field](../../resources/glossary.md#field) creates an incentive to lend to the protocol to reduce supply.
3. The Convert System encourages Depositors to help maintain the target price with assets already in the Silo. Auto Convert also lets Pinto Convert eligible LP Deposits at Sunrise. [See PI-17](../../pinto-improvements/pi-17.md).

### What is a Convert?

Simply put, [Converts](../../resources/glossary.md#convert-1) take one form of value Deposited in the [Silo](../../resources/glossary.md#silo) and *Convert* it into another form of value Deposited in the Silo.

A Convert can change Pinto’s price or redistribute liquidity. For split Converts, legacy return values describe the Deposit at the returned Stem. Integrators can use pipelineConvertWithSettlement to get both portions. Account for multiple AddDeposit events. [See PI-18](https://pinto.money/pi/18/).

There are four types of Converts within the Silo.

1. [LP → Pinto Convert](#lp-pinto-convert-i.e.-convert-up)
2. [Pinto → LP Convert](#pinto-lp-convert-i.e.-convert-down)
3. [LP → LP Convert](#lp-lp-convert)
4. [Lambda → Lambda Convert](#lambda-lambda-convert)

### **Primer on AMMs**

If you already understand [automated market makers](https://blog.uniswap.org/what-is-an-automated-market-maker) (AMMs), feel free to skip ahead to [LP → Pinto Convert (](#lp-pinto-convert-i.e.-convert-up)[*i.e.*](#lp-pinto-convert-i.e.-convert-up)[, Convert Up)](#lp-pinto-convert-i.e.-convert-up).

The price of Pinto is derived from the value that it trades against in various 2-sided AMM liquidity pools (LPs). The most basic way to understand pricing in 2-sided LPs is that at all times, half of the value in the pool is Pinto, and half of the value in the pool is the non-Pinto asset that Pinto trades against. Note, while this is not explicitly true in all Wells (*i.e.*, Stableswap Wells), it is true in all constant product wells and helpful for the purpose of understanding the nature of AMMs.

Therefore, in order to derive the USD price of Pinto from a constant product liquidity pool, the number of the non-Pinto asset multiplied by its USD price is divided by the number of Pinto.

<figure><img src="../../.gitbook/assets/converts-changing-price-from-within.png" alt=""><figcaption></figcaption></figure>

Anyone can buy Pinto from and sell Pinto to Pinto LPs at any time. When someone buys Pinto, they add non-Pinto assets to the pool and receive Pinto in return, resulting in the price going up. Conversely, when someone sells Pinto, they add Pinto to the pool and receive non-Pinto assets in return, resulting in the price going down.

Anyone can provide liquidity to Pinto LPs. When one adds liquidity to an LP, one receives an LP token that represents pro-rata ownership of all the liquidity in the LP. At any time, one can redeem one's LP for the underlying liquidity in the pool. Liquidity can be added or removed in (1) equal proportions to the value already in the pool (*i.e.*, a 2-sided deposit or withdrawal), (2) just one of the assets in the pool (*i.e.*, a 1-sided deposit or withdrawal) or (3) any proportion in between.

In practice, a 1-sided deposit into the pool has an identical outcome to trading the single asset into the proportion of assets in the pool, and then adding 2-sided liquidity. Similarly, a 1-sided withdrawal has an identical outcome to withdrawing 2-sided liquidity and then trading one of the assets into the other.

<figure><img src="../../.gitbook/assets/converts-changing-price-from-within-2.png" alt=""><figcaption></figcaption></figure>

For more information about Pinto's AMM's refer to the [Pinto Whitepaper](https://pinto.money/pinto.pdf#page=60).

### **LP → Pinto Convert (*****i.e.*****, Convert Up)**

During an LP to Pinto Convert, a one-sided withdrawal of Pinto is made from the liquidity pool, and the Pinto that are received are left [Deposited](../../resources/glossary.md#deposit) in the Silo as pure Pinto (*i.e.*, not in any pool).

The Depositor moves from exposure to both Well assets to holding only Deposited Pinto.

Removing Pinto from the Well increases its price in that Well.

<figure><img src="../../.gitbook/assets/converts-changing-price-from-within-3.png" alt=""><figcaption></figcaption></figure>

A Convert that moves the price toward $1 can still cost the Depositor money. Check the change in PDV and Grown Stalk, Well fees and other transaction costs before confirming.

<figure><img src="../../.gitbook/assets/converts-changing-price-from-within-4.png" alt=""><figcaption></figcaption></figure>

After Germination, Pinto can automatically Convert some or all of an eligible LP Deposit into Deposited Pinto at Sunrise. This changes your exposure without a separate approval. You keep the historical Grown Stalk on the portion Converted. [See PI-17](../../pinto-improvements/pi-17.md).

### **Pinto → LP Convert (*****i.e.*****, Convert Down)**

Pinto → LP Converts are the mirror of LP → Pinto Converts.

During a Pinto → LP Convert, a one-sided Deposit is made with Pinto that was already in the Silo into the liquidity pool selected by the Convertor.

The Depositor moves from holding only Deposited Pinto to exposure to both Well assets.

Opposite from LP → Pinto Converts, the price of Pinto in the liquidity pool decreases as a result of the Pinto → LP Convert because of the addition of Pinto into the pool.

<figure><img src="../../.gitbook/assets/converts-changing-price-from-within-5.png" alt=""><figcaption></figcaption></figure>

### **LP → LP Convert**

During an LP → LP Convert, a two-sided withdrawal is made from the source liquidity pool, the non-Pinto portion is sold into another non-Pinto asset, and a two-sided deposit is made into the destination liquidity pool. All three parts of the LP → LP Converts occur atomically.

For the individual Depositor that Converted, the exposure of their Converted assets changed from having the non-Pinto element of the source liquidity pool to the non-Pinto element of the destination liquidity pool. The same has occurred for the protocol.

LP → LP Converts redistribute liquidity between Wells. Swaps, price impact, applicable Well fees and slippage can change the value received.

<figure><img src="../../.gitbook/assets/converts-changing-price-from-within-6.png" alt=""><figcaption></figcaption></figure>

### **Lambda → Lambda Convert**

Due to volatility in the price of Pinto and non-Pinto assets in liquidity pools, the Pinto Denominated Value (PDV) of a Deposit can change over time. Lambda → Lambda Converts reevaluate the PDV of a Deposit to update its Stalk and Seeds.

There are technically two types of these Converts: Lambda → Lambda Converts and Anti Lambda → Lambda Converts. For simplicity, neither are explicitly available on the [pinto.money](https://pinto.money) UI.

Lambda → Lambda Converts allow a Depositor to update the PDV of her Deposit and combine multiple Deposits of the same asset into a single Deposit. Lambda → Lambda Converts never decrease the PDV of a Deposit, and they happen automatically when farmers claim Stalk.

<figure><img src="../../.gitbook/assets/converts-changing-price-from-within-7.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/converts-changing-price-from-within-8.png" alt=""><figcaption></figcaption></figure>

Anti Lambda → Lambda Converts ensure maximum efficiency of the protocol by enabling anyone to eliminate a Deposit’s excess PDV. Anti Lambda → Lambda Converts remove the negative incentive that would otherwise prevent Depositors from Converting if it caused the PDV of their Deposit to be reevaluated lower. These Converts do not happen automatically. Instead, they exist as public functions at the protocol level that can be called permissionlessly by anyone on-chain at any time, instead of imposing excess computation on the protocol to regularly check and update the PDV of every Deposit.

<figure><img src="../../.gitbook/assets/converts-changing-price-from-within-9.png" alt=""><figcaption></figcaption></figure>

### Why Might Someone Convert

There are a variety of incentives to Convert at any given time. Some of the incentives are created by the protocol while some naturally occur due to the nature of the system.

#### **Seeds**

Seeds yield more Stalk over time. The protocol changes the numbers of Seeds allocated to different Deposited assets each Season based on the current distribution of value Deposited in the Silo compared with the optimal distribution of liquidity.

Farmers are incentivized to Convert from one Deposited asset to another due to the difference in Seeds between the assets. By Converting, farmers can increase their Seeds to earn more Stalk over time, thereby increasing the portion of mints they receive when the protocol grows.

#### **Change Asset Exposure**

In addition to optimizing the number of Seeds, Converting allows a Depositor to change their exposure to various assets within the Silo.

Depositors holding LP tokens have Pinto exposure and exposure to a non-Pinto asset. Converting from LP to Pinto enables them to increase their Pinto exposure and decrease their exposure to the non-Pinto asset.

Conversely, Converting from Pinto to LP enables the Depositor to decrease their Pinto exposure.

Converting from LP to LP enables the Depositor to change their non-Pinto asset exposure depending on market conditions.

#### **Price (*****i.e.*****, Buy Low and Sell High)**

An individual Depositor Converting from LP to Pinto is effectively buying Pinto. Because LP → Pinto Converts are only allowed when the price of Pinto is below its value target, LP → Pinto Convertors are effectively buying Pinto when the price is low.

Similarly, an individual Depositor Converting from Pinto to LP, is effectively selling Pinto. Because Pinto → LP Converts are only allowed when the price of Pinto is above its value target, Pinto → LP Convertors are effectively selling Pinto when the price is high.

In short, Converts to and from Pinto allow Depositors to buy low and sell high, respectively, actively making money as they participate in protocol maintenance.

#### **Stalk Bonus**

With the introduction of the Dynamic Convert Up Bonus, Pinto offers a Stalk Bonus for performing Converts that improve the health of the protocol.

An efficient Stalk maximization strategy has to factor in the potential to earn a Stalk Bonus for Converting in addition to optimizing for the maximum number of Seeds.

### Why Might Someone Not Convert

#### **Waiting For Better Prices**

Given the ability to buy low and sell high, if a Depositor believes that the Pinto price is going to move further away from the value target, it may be in their interest to wait for a better price before they Convert.

#### **PDV Reevaluation**

For direct Pinto ↔ LP Converts, Pinto compares the pre-trade marginal price with the price implied by the Pump’s capped reserves. An adverse shortfall over 1% reduces the PDV, Grown Stalk and Rain Roots carried forward by the full shortfall before the maturity floor applies. This test excludes the Convert’s own price impact.

A direct Convert can carry a gain of up to 0.5% above the greater of the retained input’s recorded and current PDV. If the gain exceeds that tolerance, all value above that input basis starts a separate Germinating Deposit. A Pipeline Convert can carry over only the recorded input PDV. [See PI-18](https://pinto.money/pi/18/).

#### **Waiting For a Bigger Stalk Bonus**

Similarly to how a Depositor might wait for better prices to Convert – or in the instance of the Field, wait for higher [Temperatures](../../resources/glossary.md#temperature) to [Sow](../../resources/glossary.md#sow) – Depositors may wait for a bigger Stalk Bonus to Convert.

#### **Stalk Penalty**

Pinto tracks capacity in each direction per Well and across Wells. Capacity recovers gradually across blocks. The portion that moves the price away from peg or exceeds capacity can lose Grown Stalk.

Direct Converts preserve minimum maturity and default to no net loss of Grown Stalk. Farmers can allow a larger loss. The legacy Pipeline route permits up to 100% loss unless the caller uses a stricter limit. These protections are separate from output slippage and the dynamic incentive schedule. [See PI-18](https://pinto.money/pi/18/).

### **In Summary**

Converts allow Depositors to change assets within the Silo. Review the output, fees, PDV, Grown Stalk and any Germinating portion before confirming.
