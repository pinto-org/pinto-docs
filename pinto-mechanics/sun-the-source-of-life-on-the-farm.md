---
description: The Pinto timekeeping mechanism.
---

# Sun: The Source of Life on the Farm

The Sun is the native timekeeping mechanism fueling Pinto’s autonomous adjustments, giving order and life to the protocol. The protocol requires a way to automatically trigger and pay for protocol adjustments. The Sun handles both of these requirements.

### **Timekeeping**

Time in the Pinto protocol is measured in Seasons. Every Season lasts \~1 hour. Once the Base block timestamp reaches the top of the next hour, anyone can call the `gm()` function to trigger the Sunrise that begins the next Season.

The first Season began when Pinto was deployed on November 19, 2024 at 17:00 UTC.

### **Incentivizing The Sunrise**

In order to incentivize the `gm()` function call while minimizing the cost to the protocol for each Sunrise, the protocol offers a reward in the form of newly minted Pinto for successfully triggering the Sunrise. The award starts at 1 Pinto and increases by 1.0201% in two-second steps after the scheduled Sunrise time, with the reward capped after five minutes.

### **Changes to the Protocol**

Upon each Sunrise, the protocol:

1. Increments the Season counter;
2. Calculates TWA∆P, the sum of the time weighted average shortages or excesses of Pinto across liquidity pools on the [Minting Whitelist](../responding-to-state/minting.md#current-minting-whitelist);
3. Updates the [Maximum Temperature](field-the-most-innovative-lending-facility-in-crypto/README.md#fine-tuning-the-field-efficient-borrowing-in-practice);
4. Updates the [Crop Ratio](../responding-to-state/crop-ratio-changes.md);
5. Updates the [Gauge Points](silo-the-perfect-complement-to-credit/optimizing-liquidity-distribution-via-the-seed-gauge-system.md#lp-distribution-seed-gauge-points);
6. Updates the [Silo](silo-the-perfect-complement-to-credit/README.md) to issue Stalk that grows from Seeds;
7. Performs an [Auto Convert](silo-the-perfect-complement-to-credit/auto-convert-forced-conversions-when-incentives-fail.md), if applicable;
8. Starts or stops the [Rain](../resources/glossary.md#rain), if applicable;
9. Starts or stops the [Flood](../responding-to-state/flood.md), if applicable;
10. Sets the supply of [available Soil](field-the-most-innovative-lending-facility-in-crypto/the-field-simply-put.md#soil);
11. Mints Pinto based on TWA∆P to the appropriate [Shipping Routes](../responding-to-state/minting.md#shipping-routes); and
12. Awards Pinto to the Sunrise caller or the recipient specified in the `gm()` function call.

The Sun powers the constant dynamism of Pinto, enabling the protocol to autonomously respond to market conditions quickly and cheaply.
