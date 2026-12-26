# Crop Ratio Changes

*To read more about the Crop Ratio in context, see* [*Optimizing Liquidity Distribution via the Seed Gauge System*](../pinto-mechanics/silo-the-perfect-complement-to-credit/optimizing-liquidity-distribution-via-the-seed-gauge-system.md)

The Crop Ratio is the ratio of the [Seeds](../resources/glossary.md#seeds) per [PDV](../resources/glossary.md#pinto-denominated-value-pdv) reward between Deposited Pinto and the Deposited LP token with the most Seeds (which is determined by the LP token with the highest Gauge Points per PDV).

In order to adjust the Crop Ratio, in practice the protocol adjusts a scalar (the Crop Scalar, $$L$$) between 0 and 1, where 0 results in the minimum Crop Ratio ($$Y$$) and 1 results in the maximum Crop Ratio ($$Z$$). Therefore, the target maintenance mechanism can adjust the Crop Ratio independently of the minimum and maximum values (which are currently set to 50% and 200%, respectively).

$$
CropRatio = Y + L(Z - Y)
$$

At the beginning of each [Season](../resources/glossary.md#season), the protocol changes the Crop Scalar depending on its position ([price](classifying-state.md#decentralized-price-oracle), [debt level](classifying-state.md#debt-level) and [liquidity level](classifying-state.md#liquidity-level)) with respect to its [ideal equilibrium](classifying-state.md#ideal-equilibrium).

Considering the current state and the liquidity level, the protocol adjusts the Crop Scalar to move toward the optimal state.

In any Season where it is [Raining](../resources/glossary.md#rain), the Crop Scalar becomes 0 and the Crop Ratio is set to 33.33%.&#x20;

No matter the liquidity level, when the price is excessively high, the protocol should maximally incentivize Converting to LP Deposits by aggressively decreasing the Crop Ratio.

### Excessively Low Liquidity Rate <a href="#excessively-low-l2sr" id="excessively-low-l2sr"></a>

<figure><img src="../.gitbook/assets/excessively-low-liquidity.png" alt=""><figcaption></figcaption></figure>

When the Liquidity Rate is excessively low and TWA∆P is positive, the protocol should be similarly aggressive in incentivizing Converts to LP Deposits by quickly reaching the minimum Crop Ratio. When the Liquidity Rate is excessively low and TWA∆P is zero or negative, the Crop Scalar increases by 0.01.

### Reasonably Low Liquidity Rate <a href="#reasonably-low-l2sr" id="reasonably-low-l2sr"></a>

<figure><img src="../.gitbook/assets/reasonably-low-liquidity.png" alt=""><figcaption></figcaption></figure>

When the Liquidity Rate is reasonably low, the Crop Scalar increases by 0.01 when TWA∆P is zero or negative. In the reasonably high price case, it decreases by 0.50 if the Pod Rate is below 15% and by 0.02 otherwise. In the excessively high price case, it decreases by 0.50 at every Pod Rate.

### Reasonably High Liquidity Rate <a href="#reasonably-high-l2sr" id="reasonably-high-l2sr"></a>

<figure><img src="../.gitbook/assets/crop-ratio-changes.png" alt=""><figcaption></figcaption></figure>

When the Liquidity Rate is reasonably high and P < 1, the protocol should similarly gradually increase the Crop Ratio to incentivize Converting from LP Deposits to Pinto Deposits, and vice versa when P > 1.

### Excessively High Liquidity Rate <a href="#excessively-high-l2sr" id="excessively-high-l2sr"></a>

<figure><img src="../.gitbook/assets/crop-ratio-changes-2.png" alt=""><figcaption></figcaption></figure>

When the Liquidity Rate is excessively high, the protocol should be more willing to accept a loss of liquidity rather than an increase in debt level at the margin. Therefore, it should adjust the Crop Scalar just as it does when L2SR is reasonably high, except it can be slightly more aggressive when P < 1 and the Pod Rate is high.
