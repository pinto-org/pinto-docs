# Convert in the Silo

Farmers can participate in target maintenance by Converting certain Deposited assets to others within the Silo. You can find more information about [Converts](../../../pinto-mechanics/silo-the-perfect-complement-to-credit/converts-changing-price-from-within.md) here.

Qualified Silo redemption is a separate fee-free exit for mature Deposits with sufficient Grown Stalk per PDV. See [Qualified Redemption](../../../pinto-improvements/pi-17.md).

1. Make sure you are on <https://pinto.money/> and [connect your wallet](../getting-started/connect-to-pinto.md).
2. Navigate to the 'Silo' page. At the bottom of the page, there is a table showing the various assets on the [Deposit Whitelist](../../contracts.md#current-deposit-whitelist).
3. Choose an asset you have Deposited. Availability depends on the route, capacity, prices and oracle data. If the cbBTC/USD feed is more than one hour old, Converts requiring aggregate ΔP can be unavailable across all Wells. Swaps, Deposits, transfers and Withdrawals remain available. See [Converts](../../../pinto-mechanics/silo-the-perfect-complement-to-credit/converts-changing-price-from-within.md).
4. Select 'Convert' and enter the amount of the Deposited asset you would like to Convert.
5. If you are Converting from Pinto to an LP token, select the asset to Convert to.
6. Review the output and changes to PDV, Grown Stalk and Seeds. Pinto tracks capacity in each direction per Well and across Wells. Capacity recovers gradually across blocks. The portion that moves the price away from peg or exceeds capacity can lose Grown Stalk. Direct Converts default to no net Grown Stalk loss. The legacy Pipeline route allows up to 100% loss unless a stricter limit applies. [See PI-18](https://pinto.money/pi/18/).
7. Review output slippage in the gear menu separately from any Grown Stalk loss limit. For direct Pinto ↔ LP Converts, Pinto compares the pre-trade marginal price with the price implied by the Pump’s capped reserves. An adverse shortfall over 1% reduces the PDV, Grown Stalk and Rain Roots carried forward by the full shortfall before the maturity floor applies. This test excludes the Convert’s own price impact.
8. Select 'Convert'.
9. Confirm the transaction in your wallet and your hardware wallet, if applicable. You should verify that the transaction is interacting with the [correct contract](../../contracts.md) before signing it.
10. After confirmation, open My Deposits for the output asset. You may see a second, Germinating Deposit. A direct Convert can carry a gain of up to 0.5% above the greater of the retained input’s recorded and current PDV. If the gain exceeds that tolerance, all value above that input basis starts a separate Germinating Deposit. A Pipeline Convert can carry over only the recorded input PDV.
