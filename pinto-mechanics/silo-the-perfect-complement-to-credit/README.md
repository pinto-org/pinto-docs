---
description: The Pinto Deposit facility
---

# Silo: The Perfect Complement to Credit

Pinto fundamentally derives its value and scalability from its [creditworthiness](../../why-pinto/credit-vs-collateral.md). However, creating stability in perpetuity is a significantly more complex problem than simply issuing debt in a sustainable fashion. The Silo, Pinto’s Deposit facility, handles everything from bank run minimization to yield distribution, volatility dampening and liquidity management.

The Silo consists of multiple interconnected mechanisms that each play a part in protocol maintenance. This short document provides a high level overview of each component of the Silo and how it contributes. Subsequent documents go into detail to explain why each component is designed the way it is.

## **The Silo: Pinto’s Liquid Deposit Facility**

Anyone can [Deposit](../../resources/glossary.md#deposit) and [Withdraw](../../resources/glossary.md#withdraw) value from the Silo at any time. There are two types of tokens that can be Deposited in the Silo, Pinto and Liquidity Pool (LP) tokens on the [Deposit Whitelist](../../resources/glossary.md#deposit-whitelist). Deposits earn a share of all ordinary supply mints allocated to the Silo.

The Silo uses the following mechanisms to complement the Field to create low volatility money with competitive carrying costs:

* [The Stalk System](#the-stalk-system) for bank run minimization and yield distribution;
* [Converts](#converts) for the efficient use of existing liquidity for target maintenance;
* [The Seed Gauge](#the-seed-gauge) for the management of the distribution of liquidity; and
* [The Convert Bonus and Penalty System](#the-dynamic-convert-bonus-and-penalty-system) to complement the Seed Gauge and Converts for fine tuned target maintenance.
* [Auto Convert](auto-convert-forced-conversions-when-incentives-fail.md) to allow the protocol to respond in instances where the incentives to Convert Up are insufficient.
* [The Flood](#the-flood) to minimize growth when the protocol is of growing too quickly due to inorganic demand.

### [**The Stalk System**](the-stalk-system-defis-first-bank-run-minimization-mechanism.md)

The Stalk System has two primary roles: minimizing bank runs and distributing yield.

Any time someone Deposits value into the Silo, their Deposits receive [Stalk](../../resources/glossary.md#stalk) and [Seeds](../../resources/glossary.md#seeds) corresponding to the Pinto Denominated Value (PDV) and asset Deposited. Stalk entitles Depositors to a pro rata share of the ordinary supply mints allocated to the Silo, and Seeds yield more Stalk every Season (\~1 hour).

New Deposits are subject to a Germination Period upon their creation, currently set to 1 full Season, during which they are not entitled to earn a portion of Pinto mints. The Germination Period is designed to eliminate the potential to earn Pinto mints without holding exposure to the system by Depositing, calling the [`gm`](../../resources/glossary.md#gm) function to trigger the start of the next Season and the distribution of Pinto mints, and then Withdrawing the Deposited value and the yield earned in a single transaction, thereby earning yield without risk. Planted Earned Pinto and eligible outputs from mature Pinto ↔ LP Converts do not Germinate.

Upon Withdrawal from the Silo, all Stalk, Seeds and Stalk accumulated from Seeds of the Withdrawn value are forfeited, thereby creating opportunity cost for leaving during a bank run and coming back later.

<figure><img src="../../.gitbook/assets/silo-the-perfect-complement-to-credit.png" alt=""><figcaption></figcaption></figure>

*For a deeper dive into the Stalk System, read more* [*here*](the-stalk-system-defis-first-bank-run-minimization-mechanism.md)*.*

### [**Converts**](converts-changing-price-from-within.md)

Converts let Depositors change their exposure within the Silo. The route, current prices and remaining capacity determine how much PDV and Grown Stalk carry over. Additional value can enter a separate Germinating Deposit.

When Deposited Pinto is Converted into Deposited LP tokens, the ratio of Pinto to non-Pinto in the liquidity pool the Pinto was Converted into increases, thereby decreasing the price of Pinto. Conversely, when Deposited LP tokens are Converted into Deposited Pinto, the ratio of Pinto to non-Pinto in the liquidity pool the Pinto was Converted from decreases, thereby increasing the price of Pinto. Converts between Pinto and LP tokens enable Depositors to actively contribute to target maintenance by buying Pinto when the price is below its value target and selling Pinto when the price is above, using value already in the Silo.

<figure><img src="../../.gitbook/assets/silo-the-perfect-complement-to-credit-2.png" alt=""><figcaption></figcaption></figure>

Deposited LP tokens can also be Converted to other Deposited LP tokens in a similar fashion. LP → LP Converts do not necessarily affect the price of Pinto, but do affect the distribution of liquidity.

<figure><img src="../../.gitbook/assets/silo-the-perfect-complement-to-credit-3.png" alt=""><figcaption></figcaption></figure>

The Silo incentivizes (disincentivizes) Converts by adjusting the Seeds rewarded to a given Deposit type and awarding (applying) a Stalk Bonus (Penalty).

*For a deeper dive into Converts, read more* [*here*](converts-changing-price-from-within.md)*.*

### [**The Seed Gauge**](optimizing-liquidity-distribution-via-the-seed-gauge-system.md)

The Seed Gauge has two dimensions: the ratio of Seeds between Deposited Pinto and Deposited LP tokens, and the distribution of Seeds among Deposited LP tokens.

Pinto autonomously adjusts the relative Seed allocation between Deposited Pinto and Deposited LP tokens to incentivize changes in their proportion within the Silo, thereby increasing or decreasing the price of Pinto without altering the overall liquidity in the protocol. In particular, Pinto uses the [Crop Ratio](../../resources/glossary.md#crop-ratio) to set the ratio between the number of Seeds for 1 Deposited Pinto compared with 1 Deposited PDV of the LP token with the most Seeds.

<figure><img src="../../.gitbook/assets/silo-the-perfect-complement-to-credit-4.png" alt=""><figcaption></figcaption></figure>

An LP token qualifies if it accounts for at least 1% of the Silo’s total non-Germinating whitelisted LP PDV. Below 1%, it keeps its Gauge Points and earns the minimum Seed rate. The Seed Gauge compares actual and target shares across qualifying LP tokens to direct liquidity toward underweight Wells. [See PI-18](https://pinto.money/pi/18/).

<figure><img src="../../.gitbook/assets/silo-the-perfect-complement-to-credit-5.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/silo-the-perfect-complement-to-credit-6.png" alt=""><figcaption></figcaption></figure>

*For a deeper dive into The Seed Gauge, read more* [*here*](optimizing-liquidity-distribution-via-the-seed-gauge-system.md)*.*

### [**The Dynamic Convert Bonus and Penalty System**](dynamic-convert-bonus-and-penalty-system-fine-tuned-convert-incentives.md)

The Dynamic Convert Bonus and Penalty System allows the Silo to fine-tune the incentives to perform a given Convert within the Silo by awarding (or applying) a Stalk Bonus (Penalty), enabling more granular target maintenance than is possible merely with the Seed Gauge.

Two dynamic incentives are active. Which one applies depends on the direction of the Convert and the state of the protocol.

The Dynamic Convert Up Bonus can award additional Stalk for LP → Pinto Converts. The Dynamic Convert Down Penalty can reduce Grown Stalk for Pinto → LP Converts.

Separately, moving the price away from peg, exceeding available capacity or Converting after an adverse price move can reduce what carries over. There is no Convert Down Bonus.

*For a deeper dive into the Dynamic Convert Bonus and Penalty System, read more* [*here*](dynamic-convert-bonus-and-penalty-system-fine-tuned-convert-incentives.md)*.*

### [Auto Convert](auto-convert-forced-conversions-when-incentives-fail.md)

In both Pinto and Beanstalk’s history, there have been periods of time where the protocols were unable to incentivize sufficient Converts Up in order to return the price to its value target. Auto Convert allows the protocol to Convert Up on behalf of Depositors in such instances.

*For a deeper dive into Auto Convert, read more* [*here*](auto-convert-forced-conversions-when-incentives-fail.md)*.*

### [**The Flood**](the-flood-biblical-returns-to-prevent-pump-and-dumps.md)

The Flood is the Silo's way to cool the protocol down when it is at risk of overheating. Algorithmic stablecoins are highly reflexive: when the protocol is growing, the returns generated for participating in the protocol attract more demand, which leads to more growth, etc. Often, a major growth cycle is followed by high levels of outflows from the protocol, leading to significant downside volatility.

The Flood is designed to minimize inorganic demand when the protocol is growing excessively by minting additional Pinto and selling the extra Pinto directly on the market. The proceeds of the Flood are distributed to Deposits in the Silo before it started to Rain – the protocol indicator that the protocol may Flood soon.

The Flood has demonstrated efficacy at minimizing excessive growth in both [Beanstalk](https://bean.money) and Pinto's early days.

*For a deeper dive into the Flood, read more* [*here*](the-flood-biblical-returns-to-prevent-pump-and-dumps.md)*.*

### **In Summary**

The Silo has multiple layers of incentives, each with a meaningful role to play in target maintenance. The Stalk System creates the foundation, minimizing the duration and magnitude of bank runs by creating an opportunity cost for leaving and coming back, and rewarding Depositors with Pinto mints according to the amount, type and duration of their Deposit.

Converts allow Depositors to seamlessly respond to price action and the Seed Gauge using value already Deposited in the Silo. The Seed Gauge allows the protocol to autonomously incentivize Converts towards the value target and ideal liquidity distribution by adjusting the relative incentives to hold any particular assets in the Silo.

The Convert Bonus and Penalty System allow the protocol to fine-tune the incentives – or disincentives – to Convert, given the state of the protocol, to complement the Seed Gauge and maximize the efficacy of the target maintenance mechanism.

Auto Convert supports target maintenance by Converting eligible LP Deposits into Deposited Pinto at Sunrise when other incentives to Convert Up are insufficient.

Lastly, the Flood dampens excessive growth when the protocol is at risk of overheating due to its highly reflexive nature.

Together, these mechanisms foster target maintenance and liquidity management by aligning Depositor incentives with the well-being of the protocol.

*Go on to the next documents to learn more about the components of the Silo, or* [*jump ahead to read about the Field.*](../field-the-most-innovative-lending-facility-in-crypto/README.md)
