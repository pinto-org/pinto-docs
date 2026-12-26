# Flood

*This is a concise specification of the Flood. For a deep dive into the Flood's design and mechanics, see* [*The Flood: Biblical Returns to prevent Pump and Dumps.*](../pinto-mechanics/silo-the-perfect-complement-to-credit/the-flood-biblical-returns-to-prevent-pump-and-dumps.md)

The Pinto protocol sells newly minted Pinto on the open market during long run increases in demand for Pinto when [increasing the Pinto supply](minting.md), [lowering the Maximum Temperature](temperature-changes.md) and [lowering the Crop Ratio](crop-ratio-changes.md) have not crossed the Pinto price over its value target.

At the beginning of a [Season](../resources/glossary.md#season) where TWA∆P > 0 and [Pod Rate](classifying-state.md#debt-level) < 3% (Excessively Low) and the Liquidity Rate is at least 40%, it is Raining. At the beginning of a Season in which it Rains, the [Crop Ratio](crop-ratio-changes.md) is set to 33.33%. If it continues to [Rain](../resources/glossary.md#rain) at the next Sunrise, the protocol Floods. The amount sold into Wells depends on their current ∆P.

At the beginning of a Season during a Flood, the protocol calculates how much Pinto to sell in each [Flood Whitelist](#current-flood-whitelist) Well to return its price to $1 using current per-Well ∆P. Negative ∆P across those Wells reduces the amount sold into Wells with positive ∆P.

At the beginning of each Season in which it Floods, up to 0.1% of the Pinto supply worth of [Pods](../resources/glossary.md#pods) that grew from Pinto Sown before it began to Rain become [Harvestable](../resources/glossary.md#harvestable-pods).

In total, during a [gm](../resources/glossary.md#gm) call in which it Floods, the following Pinto are minted:

1. Cumulative ∆P at the end of the previous Season, which are minted and sold directly in pools on the Flood Whitelist;
2. Up to 0.1% of the Pinto supply worth of Pods;
3. TWA∆P per the [target maintenance mechanism](classifying-state.md) (as with non-Flood gm calls); and
4. The gm reward (as with non-Flood gm calls).

Proceeds from the sale are distributed to [Stalkholders](../resources/glossary.md#stalkholders) at the beginning of Season in proportion to their Stalk holdings when it began to Rain (i.e., [**Stalk**](../resources/glossary.md#stalk) **minted after it began to Rain does not contribute towards ownership of the Flood proceeds**).&#x20;

#### **Current Flood Whitelist**

<table><thead><tr><th width="269">Name</th><th>Base Address</th></tr></thead><tbody><tr><td><a href="https://pinto.exchange/#/wells/8453/0x3e111115a82df6190e36adf0d552880663a4dbf1">PINTO:cbETH Well</a></td><td><a href="https://basescan.org/address/0x3e111115A82dF6190e36ADf0d552880663A4dBF1">0x3e111115A82dF6190e36ADf0d552880663A4dBF1</a></td></tr><tr><td><a href="https://pinto.exchange/#/wells/8453/0x3e11226fe3d85142b734abce6e58918d5828d1b4">PINTO:cbBTC Well</a></td><td><a href="https://basescan.org/address/0x3e11226fe3d85142B734ABCe6e58918d5828d1b4">0x3e11226fe3d85142B734ABCe6e58918d5828d1b4</a></td></tr><tr><td><a href="https://pinto.exchange/#/wells/8453/0x3e1133ac082716ddc3114bbefeed8b1731ea9cb1">PINTO:USDC Well</a></td><td><a href="https://basescan.org/address/0x3e1133aC082716DDC3114bbEFEeD8B1731eA9cb1">0x3e1133aC082716DDC3114bbEFEeD8B1731eA9cb1</a></td></tr></tbody></table>
