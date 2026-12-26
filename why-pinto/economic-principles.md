# Economic Principles

Pinto is designed from economic first principles to create a useful trustless fiat currency. Over time, trustlessness, stability and liquidity increase, while carrying costs decrease but remain competitive. The following principles inspire Pinto:

* [Low ownership concentration;](#ownership-concentration)
* [Strong credit](#strong-credit);
* [The marginal rate of substitution](#marginal-rate-of-substitution);
* [Low friction](#low-friction);
* [Equilibrium](#equilibrium); and
* [Incentive structures determine behaviors of financially motivated actors](#incentives).

### Low Ownership Concentration <a href="#ownership-concentration" id="ownership-concentration"></a>

A design that lowers the [Gini coefficient](https://en.wikipedia.org/wiki/Gini_coefficient) of Pinto and Stalk over time is essential to censorship resistance.

Older [Deposits](../resources/glossary.md#deposit) have their [Stalk](../resources/glossary.md#stalk) accumulated from [Seeds](../resources/glossary.md#seeds) diluted relative to newer Deposits every [Season](../resources/glossary.md#season). Therefore, newly minted Pinto are more widely distributed over time.

Pinto does not require a pre-mine. The first 1000 Pinto are created when the `init` function is called to deploy the protocol.

### Strong Credit <a href="#strong-credit" id="strong-credit"></a>

Pinto is credit based and only fails if it can no longer attract creditors. A reasonable level of debt, strong credit history and competitive interest rate attract creditors.

The protocol changes the [Temperature](../responding-to-state/temperature-changes.md) to return the [Pod Rate](../resources/glossary.md#pod-rate) to the [optimal Pod Rate](../responding-to-state/classifying-state.md#debt-level) while regularly crossing the Pinto price over its value target. The protocol acts more aggressively when the Pod Rate is excessively high or low.

The protocol never defaults on debt (although in the event of the protocol no longer attracting creditors, the loan maturity date would become infinitely far in the future—see [Disclosures](../appendix/disclosures.md)). The protocol is willing to issue [Pods](../resources/glossary.md#pods) every Season.

### Marginal Rate of Substitution <a href="#marginal-rate-of-substitution" id="marginal-rate-of-substitution"></a>

There are a wide variety of opportunities Pinto has to compete with for creditors. Therefore, the protocol does not define an optimal Temperature, but instead [adjusts it to move closer to ideal equilibrium](../responding-to-state/classifying-state.md#ideal-equilibrium).

### Low Friction <a href="#low-friction" id="low-friction"></a>

Minimizing the cost of using Pinto and barriers to the [Farm](../pinto-mechanics/mechanics-overview.md) maximizes utility for users and appeal to creditors. The [Toolshed](../pinto-mechanics/toolshed/README.md) empowers farmers to use Pinto efficiently.

### Equilibrium <a href="#equilibrium" id="equilibrium"></a>

Equilibrium is a state of equivalent marginal quantity supplied and demanded. The protocol affects the supply of and demand for Pinto to regularly cross the equilibrium price of 1 Pinto over its value peg.

While the protocol can [arbitrarily increase the Pinto supply](../responding-to-state/classifying-state.md) when the price is above its value peg, the protocol cannot arbitrarily decrease the Pinto supply when the price is below it. The protocol relies on the codependence between the equilibria of Pinto and [Soil](../resources/glossary.md#soil), as well as [Converts](../resources/glossary.md#convert-1), to work around this limitation.

In order to [Sow](../resources/glossary.md#sow) Pinto, they must be acquired (*i.e.*, marginal demand for Soil affects marginal demand for Pinto). The marginal demand for Soil and Pinto are functions of the Temperature and the Pinto price. By [changing the Temperature](../responding-to-state/temperature-changes.md), the protocol affects decreases in the Pinto supply and changes in demand for Pinto.

### Incentives <a href="#incentives" id="incentives"></a>

Pinto-native financial incentives consistently increase trustlessness, stability and liquidity over time by coordinating independently financially motivated actors (*i.e.*, Stalkholders and Sowers).

[The Stalk System](../pinto-mechanics/silo-the-perfect-complement-to-credit/the-stalk-system-defis-first-bank-run-minimization-mechanism.md) incentivizes (1) leaving assets Deposited in the [Silo](../resources/glossary.md#silo) continuously by creating opportunity cost to Withdraw assets from the Silo, (2) adding value to liquidity pools with Pinto by [rewarding more Seeds to at least 1 Deposited LP token](../responding-to-state/crop-ratio-changes.md) than Deposited Pinto, and (3) returning the Pinto price to its value peg by allowing [Converts](../resources/glossary.md#convert-1) within the Silo without forfeiting [Stalk](../resources/glossary.md#stalk).

Anyone with Stalk stands to profit from future growth of the Pinto supply, but are not owed anything by the protocol.

When the Pinto price is below $1, there is an incentive to [Withdraw](../resources/glossary.md#withdraw) assets from the Silo. The Stalk System reduces this incentive significantly.

When the Pinto price is above $1, there is an incentive to buy Pinto to earn a portion of the upcoming seigniorage. This is exacerbated when the [Pod Rate](../resources/glossary.md#pod-rate) is lower. The commitment to automatically return the Pinto price to its value target and distribute proceeds from the sale to current Stalkholders based on Stalk ownership when it began [Raining](../resources/glossary.md#rain) (known as the [Flood](../responding-to-state/flood.md)) removes this incentive entirely during Seasons where the previous Season's Pod Rate was excessively low, and reduces it significantly otherwise.

Thus, Pinto consistently increases trustlessness, stability and liquidity over time.
