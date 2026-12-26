# Temperature Changes

The Temperature is the interest rate for Sowing Pinto.

At the beginning of each [Season](../resources/glossary.md#season), the protocol changes the Maximum [Temperature](../pinto-mechanics/field-the-most-innovative-lending-facility-in-crypto/the-field-simply-put.md#temperature) depending on its position ([price](classifying-state.md#decentralized-price-oracle) and [debt level](classifying-state.md#debt-level)) and current state ([direction](classifying-state.md#direction) and [acceleration](classifying-state.md#acceleration)) with respect to its [ideal equilibrium](classifying-state.md#ideal-equilibrium).

The Temperature increases logarithmically during the [Morning](../resources/glossary.md#morning) (first 10 minutes) of each Season according to a Dutch auction from 1% of the Maximum Temperature to the Maximum Temperature.

Considering the current state and the debt level, the protocol adjusts the Maximum Temperature to move toward the optimal state.

<figure><img src="../.gitbook/assets/temperature-changes.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/temperature-changes-2.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/temperature-changes-3.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/temperature-changes-4.png" alt=""><figcaption></figcaption></figure>
