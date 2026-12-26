# Optimizing Liquidity Distribution via the Seed Gauge System

Pinto uses the Seed Gauge to adjust the relative rewards for holding different assets in the Silo. Those rewards encourage Depositors to Convert in ways that help move the Pinto price toward $1 and bring the distribution of LP Deposits closer to the protocol’s [optimal distribution](../../resources/contracts.md#current-deposit-whitelist).

[Seeds](../../resources/glossary.md#seeds) yield more [Stalk](../../resources/glossary.md#stalk) every [Season](../../resources/glossary.md#season) (*i.e.*, each hour). Stalk entitles Depositors to a portion of future Pinto [mints](../../responding-to-state/minting.md) based on their pro rata ownership at the time of minting. By changing the distribution of Seeds among whitelisted assets in the Silo, Pinto incentivizes Depositors to change their exposure.

There are two dimensions over which the distribution of value within the Silo is evaluated: Pinto vs LP, and the distribution of LP tokens.

### **Pinto vs LP: The Crop Ratio**

The Crop Ratio is the ratio between the Seeds earned per Deposited Pinto and the Seeds earned per 1 Pinto Denominated Value (PDV) of the highest-rate whitelisted LP token. The Crop Ratio enables the protocol to adjust the distribution of Seeds between Pinto and LP tokens Deposited in the Silo.

A Crop Ratio of 50% means 1 Deposited Pinto earns half as many Seeds as 1 PDV of the highest-rate LP. At 100%, the two earn the same number. At 200%, Pinto earns twice as many.

By using the LP with the highest number of Seeds as a proxy for all LP tokens on the Deposit Whitelist, the protocol is able to directly control the attractiveness of holding Pinto vs any LP token. This enables the protocol to clearly incentivize Converts between Pinto and LP tokens.

When the protocol wants more [Converts](../../resources/glossary.md#convert-1) from Pinto to LP, it decreases the Crop Ratio. Conversely, when the protocol wants more Converts from LP to Pinto, it increases the Crop Ratio. At the beginning of each Season, the protocol changes the Crop Ratio based on its desire to change the distribution of Deposits between Pinto and LP.

The protocol has parameters for a Minimum and a Maximum Crop Ratio. The current Minimum Crop Ratio is set to 50%, and the current Maximum Crop Ratio is set to 200%. When it is Raining, the minimum is 33.33%.

<figure><img src="../../.gitbook/assets/optimizing-liquidity-distribution-via-the-seed-gauge-system.png" alt=""><figcaption></figcaption></figure>

Previously, the Maximum Crop Ratio was set to 100% so Deposited Pinto could earn at most as many Seeds per PDV as the highest-rate LP. However, due to the overwhelming preference demonstrated by Depositors to hold LP tokens over Pinto, the Maximum Crop Ratio was changed to 150% and then 200%. A future upgrade to the protocol may remove this Maximum Crop Ratio altogether.

For specific information on how the protocol changes the Crop Ratio at the beginning of each Season, see the [Crop Ratio Changes](../../responding-to-state/crop-ratio-changes.md).

### **LP Distribution: Seed Gauge Points**

An LP token qualifies if it accounts for at least 1% of the Silo’s total non-Germinating whitelisted LP PDV. Below 1%, it keeps its Gauge Points and earns the minimum Seed rate. This test uses the total for that LP token across all Farmers. [See PI-18](https://pinto.money/pi/18/).

Each Sunrise, Pinto normalizes both actual LP shares and configured target weights across eligible tokens. It adjusts Gauge Points according to how far each eligible token’s actual share is from its effective target. A missing required USD price, no Deposited LP PDV or no eligible target weight skips the allocation update.

The thresholds below are percentages of the distance from the optimal distribution to 100% for shares above target and to 0% for shares below target.

If an eligible LP token’s normalized share is within 10% of its optimal distribution, its Seed Gauge Points remain constant. If it is more than 10% but less than 33% above (below) its optimal distribution, its Seed Gauge Points decrease (increase) by 1 point. If it is more than 33% but less than 67% above (below) its optimal distribution, its Seed Gauge Points decrease (increase) by 3. If it is more than 67% above (below) its optimal distribution, its Seed Gauge Points decrease (increase) by 5.

<figure><img src="../../.gitbook/assets/optimizing-liquidity-distribution-via-the-seed-gauge-system-2.png" alt=""><figcaption></figcaption></figure>

By letting the number of Seed Gauge Points allocated to each LP token fluctuate freely, the protocol is able to respond flexibly to market conditions (*e.g.*, Depositors’ preferences with respect to LP token exposure, changes in the value of non-Pinto assets in the liquidity pools) to continuously incentivize the actual distribution of LP tokens in the Silo to approach the optimal distribution. The target is one-third of whitelisted Deposited LP PDV in each of Pinto/cbETH, Pinto/cbBTC, and Pinto/USDC.

<figure><img src="../../.gitbook/assets/optimizing-liquidity-distribution-via-the-seed-gauge-system-3.png" alt=""><figcaption></figcaption></figure>

### **The Seed Gauge, Step by Step**

At the beginning of each Season, the number of Seeds allocated to each asset on the Deposit Whitelist is recalculated. Pinto takes the following steps to calculate the appropriate number of Seeds for each asset.

First, the protocol sets the total number of Stalk for the Season. For more information on how the protocol calculates the total Seeds, see ["Time to Catch Up" in the Stalk System](the-stalk-system-defis-first-bank-run-minimization-mechanism.md#fair-to-new-participants) or the [Pinto whitepaper](https://pinto.money/pinto.pdf#page=11).

Next the protocol adjusts the Crop Ratio and Seed Gauge Points.

Finally the protocol calculates the Seeds for each asset in a given Season by solving a system of equations such that the Crop Ratio and Seed Gauge Points distribution, as well as the total number of Stalk are all honored.

Thus, the Seed Gauge dynamically adjusts the incentives to hold various Deposits in the Silo in response to the protocol's and participants' preferences.
