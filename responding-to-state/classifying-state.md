# Classifying State

Pinto faces the fundamental limitation that it cannot fix the Pinto price at its value target of $1, but instead must encourage widespread participation in target maintenance through protocol-native financial incentives. Low volatility is a function of how regularly the price of 1 Pinto oscillates across its target and the magnitude of price deviations from it.

The protocol has nine direct target maintenance tools available:

1. Increase the [Pinto supply](minting.md);
2. Change the [Soil supply](../pinto-mechanics/field-the-most-innovative-lending-facility-in-crypto/the-cultivation-system-optimal-soil-issuance.md);
3. Change the [Temperature](temperature-changes.md);
4. Change the [Crop Ratio](crop-ratio-changes.md);
5. Change the [Convert Down Penalty per PDV](../pinto-mechanics/silo-the-perfect-complement-to-credit/dynamic-convert-bonus-and-penalty-system-fine-tuned-convert-incentives.md#dynamic-convert-down-penalty);
6. Change the [Convert Up Bonus per PDV](../pinto-mechanics/silo-the-perfect-complement-to-credit/dynamic-convert-bonus-and-penalty-system-fine-tuned-convert-incentives.md#dynamic-convert-up-bonus)&#x20;
7. Change the [Convert Up Bonus Capacity](../pinto-mechanics/silo-the-perfect-complement-to-credit/dynamic-convert-bonus-and-penalty-system-fine-tuned-convert-incentives.md#dynamic-convert-up-bonus);
8. [Auto Convert](../pinto-mechanics/silo-the-perfect-complement-to-credit/auto-convert-forced-conversions-when-incentives-fail.md); and
9. Sell Pinto ([Flood](../pinto-mechanics/silo-the-perfect-complement-to-credit/the-flood-biblical-returns-to-prevent-pump-and-dumps.md)).

At the beginning of every [Season](../resources/glossary.md#season), Pinto evaluates its position (i.e., price, debt level and liquidity level) and current state (i.e., direction and acceleration) with respect to ideal equilibrium, and dynamically adjusts the Pinto supply, Soil supply, Temperature, Crop Ratio, Convert Down Penalty per [PDV](../resources/glossary.md#pinto-denominated-value-pdv), Convert Up Bonus per PDV, and Convert Up Capacity to move closer to ideal equilibrium.

### **Ideal Equilibrium** <a href="#ideal-equilibrium" id="ideal-equilibrium"></a>

The protocol is in ideal equilibrium when the Pinto price, debt level and liquidity level are all at their optimal levels. In practice, this requires that four conditions are met:

1. The price of Pinto is regularly oscillating around its value target;
2. The debt level is optimal;
3. The liquidity level is optimal; and
4. Demand for [Soil](../resources/glossary.md#soil) is steady.

In order to return to ideal equilibrium, the protocol affects the supply of and demand for Pinto in response to the Pinto price, the debt level, the liquidity level and changing demand for Soil. It does so by adjusting the Pinto supply, Soil supply, Temperature, Crop Ratio, Convert Down Penalty per PDV, Convert Up Bonus per PDV, and Convert Up Capacity.

Pinto supply increases primarily affect the Pinto price. Soil supply impacts the Pinto supply and the debt level. Temperature changes primarily affect demand for Soil. Crop Ratio changes primarily affect demand for Conversions between Pinto and LP token Deposits.

In order to make the proper adjustments, the protocol reassesses the states of the Pinto, Soil and Convert markets at the beginning of each Season.

In practice, maintaining ideal equilibrium is impossible. Deviations from ideal equilibrium are normal and expected. As the protocol grows, the durations and magnitudes of deviations are expected to decrease.

### **Price Level** <a href="#decentralized-price-oracle" id="decentralized-price-oracle"></a>

Pinto's core objective is to oscillate the price of Pinto above and below its $1 target. The protocol infers the liquidity and time weighted price of 1 Pinto by calculating TWA∆P.

The protocol can be in 3 different states with respect to its price (not including optimal):

* Reasonably low price: Price < $1
* Optimal price: Price = $1
* Reasonably high price: $1 < Price ≤ $1.025
* Excessively high price: Price > $1.025

The protocol also uses a Penalty Price, currently set to $1.005, to determine the appropriate Stalk penalty to apply to Convert Downs.

### **Debt Level** <a href="#debt-level" id="debt-level"></a>

The Pod Rate represents the protocol debt level relative to the Pinto supply. The Pod Rate is often used as a proxy for the protocol's health. If the Pinto supply is 1000 and there are 2000 [Pods](../resources/glossary.md#pods), the Pod Rate is 200%.

The protocol defines a handful of Pod Rate ranges that it uses as an input to determine how to change the Temperature:

* Excessively low debt: Pod Rate < 3%
* Reasonably low debt: 3% ≤ Pod Rate < 15%
* Optimal level of debt: Pod Rate = 15%
* Reasonably high debt: 15% ≤ Pod Rate < 25%
* Excessively high debt: Pod Rate ≥ 25%
* Extremely high debt: Pod Rate > 100%

### Liquidity Level <a href="#liquidity-level" id="liquidity-level"></a>

The Liquidity Rate represents the protocol liquidity level relative to the Pinto supply. The Liquidity Rate is a useful indicator of the protocol's health.

In the context of the Liquidity Rate, liquidity is the sum of the time and liquidity weighted average USD value of the non-Pinto assets in the Wells on the [Deposit Whitelist](../resources/contracts.md#current-deposit-whitelist). If there is $8M of non-Pinto liquidity in pools on the Deposit Whitelist and the Pinto supply is 16M, the Liquidity Rate is 50%.

The protocol can be in 4 different states in relation to its Liquidity Rate:

* Excessively low liquidity: Liquidity Rate < 5%;
* Reas[^1]onably low liquidity: 5% ≤ Liquidity Rate < 40%;
* Optimal level of liquidity: Liquidity Rate = 40%
* Reasonably high liquidity: 40% ≤ Liquidity Rate ≤ 80%; or
* Excessively high liquidity: Liquidity Rate > 80%.

### **Direction** <a href="#direction" id="direction"></a>

The current state of Pinto is in part determined by the direction of change with respect to ideal equilibrium.

The direction of change of the protocol with respect to ideal equilibrium is considered either toward or away from ideal equilibrium, based on the current debt level and price.

When P > 1 (more specifically, when TWA∆P > 0), debt is paid back. Therefore, if there is more debt than optimal, the protocol is moving toward the ideal equilibrium. If there is less debt than optimal, the protocol is moving away from the ideal equilibrium.

When P ≤ 1, debt can only increase or remain constant. Therefore, if there is more debt than optimal, the protocol is moving away from ideal equilibrium. If there is less debt than optimal, the protocol is moving toward ideal equilibrium.

<figure><img src="../.gitbook/assets/classifying-state.png" alt=""><figcaption></figcaption></figure>

### **Demand for Soil** <a href="#demand-for-soil" id="demand-for-soil"></a>

Demand for Soil is a factor in the acceleration of Pinto with respect to ideal equilibrium, which affects Maximum Temperature changes. Demand for Soil is considered decreasing, steady or increasing.

* The number of Sown Pinto each Season (​$$u\_t$$) indicated demand for Soil over the course of that Season.
* The rate of change in the number of Sown Pinto each Season (Delta Demand) is calculated as the number of Sown Pinto in the previous Season ($$u\_{t−1}$$​) divided by the number of Sown Pinto two Seasons ago ($$u\_{t-2}$$​).

Based on this ratio of the number of Sown Pinto over the prior two Seasons, or Delta Demand:

* If Delta Demand < 95%, demand for Soil is decreasing.
* If 95% ≤ Delta Demand < 105%, demand for Soil is steady.
* If 105% ≤ Delta Demand, demand for Soil is increasing.

Pinto considers all Soil Sown when the remaining Soil is at or below the lesser of 50 Soil and 10% of the initial Soil for that Season. In this case, Pinto uses the following conditions in place of the Delta Demand ratio to determine demand for Soil.

* After a Season in which not all Soil was Sown, if all Soil was Sown in the previous Season, demand for Soil is increasing.
* When all Soil is Sown in consecutive Seasons, the difference in time it takes for all Soil to be Sown over the previous two Seasons (where $$s\_{t-2}$$ and $$s\_{t-1}$$ are the times in which all but Soil was Sown in Seasons $$t-2$$ and $$t-1$$, respectively) can provide a more accurate measurement:
  * If all Soil was Sown in the first 20 minutes of the previous Season (*i.e.*, $$s\_{t-1} < 20$$ minutes), demand for Soil is increasing.
  * If all Soil was not Sown in the first 20 minutes of the previous Season, the protocol compares $$s\_{t-2}$$ and $$s\_{t-1}$$.
    * If it took more than 5 minutes longer for all Soil to be Sown in Season $$t-1$$ than Season $$t-2$$ (*i.e.*, $$s\_{t-1} - s\_{t-2} > 5$$ minutes), demand for Soil is decreasing.
    * If it took more than 5 minutes longer for all Soil to be Sown in Season $$t-2$$ than Season $$t-1$$ (*i.e.*, $$s\_{t-2} - s\_{t-1} > 5$$ minutes), demand for Soil is increasing.
    * Otherwise, demand for Soil is steady.

### **Acceleration** <a href="#acceleration" id="acceleration"></a>

The current state of the protocol with respect to ideal equilibrium is in part determined by the acceleration of change.

The acceleration of the protocol affects the magnitude of Maximum Temperature changes and is considered decelerating, steady or accelerating based on price and the demand for Soil.

<figure><img src="../.gitbook/assets/classifying-state-2.png" alt=""><figcaption></figcaption></figure>

### **Current State** <a href="#current-and-optimal-state" id="current-and-optimal-state"></a>

Based on a combination of the protocol's direction and acceleration, the protocol has six potential current states:

* Accelerating away from ideal equilibrium;
* Accelerating toward ideal equilibrium;
* Steady away from ideal equilibrium;
* Steady toward ideal equilibrium;
* Decelerating away from ideal equilibrium; and
* Decelerating toward ideal equilibrium.

<figure><img src="../.gitbook/assets/classifying-state-3.png" alt=""><figcaption></figcaption></figure>

### Optimal State

The protocol's optimal state is that which moves it toward ideal equilibrium in the healthiest fashion, given the current position.

When the debt level is excessively high or low, an optimal state is accelerating toward ideal equilibrium. When the debt level is reasonably high or low, an optimal state is either steady or decelerating toward ideal equilibrium.

<figure><img src="../.gitbook/assets/classifying-state-4.png" alt=""><figcaption></figcaption></figure>

[^1]:
