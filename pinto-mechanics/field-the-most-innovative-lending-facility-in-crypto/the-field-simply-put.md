# The Field (Simply Put)

*This document provides a basic explanation of the Field and its key terms. For a deeper dive, read* [*The Field: The Most Innovative Lending Facility in Crypto*](README.md)*.*

### Field

The Pinto credit facility.

The Pinto target maintenance mechanism requires a way to decrease the supply of Pinto when the price is too low. The protocol uses credit to borrow Pinto and burn them, thereby removing them from the supply.

The Field is a permissionless market for lending Pinto to the protocol. Anytime there is Soil in the Field, anyone can lend Pinto to the protocol (*i.e.*, Sow) in exchange for Pods, the protocol-native debt asset.

The [Temperature](#temperature) at the time Pinto was Sown determines the base number of Pods received. Pods become Harvestable (redeemable) for 1 Pinto each on a FIFO basis.

The protocol conducts a Dutch auction for Pods during the first 10 minutes of each Season (*i.e.*, the Morning). The Soil and Temperature change throughout the Morning according to the [target maintenance mechanism](../mechanics-overview.md).

### **Soil**

Anytime the protocol is willing to issue debt, there is Soil available in the Field. Soil represents the number of Pinto that the protocol is currently willing to borrow.

When Pinto are Sown, the protocol burns them, permanently removing the Sown Pinto from the Pinto supply. For example, if there's 10 Soil available and 10 Pinto are Sown, the Soil supply becomes 0 and 10 Pinto are removed from the Pinto supply. If the market is in some sort of equilibrium, Pinto are bought to be Sown, which drives the Pinto price upward towards its value target.

When TWA∆P (the sum of the time weighted average shortages or excesses of Pinto across liquidity pools on the [Minting Whitelist](../../responding-to-state/minting.md#current-minting-whitelist)) ≥ 0, the Soil supply decreases logarithmically during the Morning and is a function of the [Maximum Temperature](../../responding-to-state/temperature-changes.md). When TWA∆P < 0, the Soil supply is set by the Cultivation System. For more information about the Cultivation System, see [The Cultivation System: Optimal Soil Issuance](the-cultivation-system-optimal-soil-issuance.md).

### **Pods**

Pinto are Sown (lent) in exchange for Pods, the protocol-native debt asset. Loans are issued with a fixed interest rate, known as Temperature, and an unknown maturity date.

The Temperature at the time of Sowing determines the base number of Pods per Pinto. A qualifying referral can award bonus Pods to the Farmer and the referrer. Newly issued Pods accumulate in the back of the Pod Line. The front of the Pod Line receives a portion of Pinto mints as outlined in [Shipping Routes](../../responding-to-state/minting.md#shipping-routes).

Pods become Harvestable Pods that can be Harvested (redeemed) for 1 Pinto each on a First In, First Out ([FIFO](../../resources/glossary.md#fifo)) basis. There is no penalty for waiting to Harvest Pods.

Pods are tradeable on the [Pod Market](../toolshed/pod-market.md). Pods can also be transferred to another address directly.

### **Temperature**

The Temperature is the interest rate for Sowing Pinto in the Field. At 500% Temperature, 1 Pinto can be Sown in exchange for 6 Pods. Once those Pods become Harvestable, they can be Harvested in exchange for 6 Pinto.

The protocol [changes the Maximum Temperature](../../responding-to-state/temperature-changes.md) it is willing to offer each Season at the beginning of each Season according to the target maintenance mechanism.

[During the Morning](../../resources/glossary.md#morning) of each Season, the Temperature is the result of a Dutch auction, where the Temperature increases logarithmically from 1% of the Maximum Temperature to the Maximum Temperature over the course of 10 minutes. During times of short-term excess demand for Soil, the Morning results in the protocol paying significantly less to attract creditors.
