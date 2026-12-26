# Values and Properties

Pinto combines the values of Ethereum with the properties of USD. Below are definitions of each, and how Pinto implements them.

[The Values of Ethereum](values-and-properties.md#the-values-of-ethereum)

* [Censorship Resistance](values-and-properties.md#censorship-resistance-pinto-is-designed-to-be-maximally-resistant-to-censorship)
* [Trustlessness](values-and-properties.md#trustlessness-pinto-is-building-fiat-currency-free-from-the-risk-of-arbitrary-money-printing-and-int)
* [Permissionlessness](values-and-properties.md#permissionlessness-anyone-with-an-internet-connection-and-funds-on-the-ethereum-network-can-particip)
* [Fairness](values-and-properties.md#fairness-the-pinto-printer-is-designed-to-be-free-from-capture)

[The Properties of USD](values-and-properties.md#the-properties-of-usd)

* [Scalable](values-and-properties.md#scalable-pinto-can-grow-infinitely-to-meet-market-demand-for-trustless-low-volatility-currency)
* [Low Volality](values-and-properties.md#low-volatility-pinto-seeks-to-minimize-the-volatility-of-its-value-through-thoughtful-incentives-ins)
* [Medium of Exchange](values-and-properties.md#medium-of-exchange-prioritizing-low-volatility-and-yield-over-upward-price-movement-makes-pinto-the)
* [Unit of Account](values-and-properties.md#unit-of-account-low-volatility-and-algorithmic-distribution-of-new-mints-make-pinto-the-optimal-cryp)

## The Values of Ethereum

### Censorship Resistance — ***Pinto is designed to be maximally resistant to censorship*****.**

**Censorship Resistant:** resilient to the prevention of valid actions from being executed reliably.

Censorship can take the form of:

1. **Communication failures**

   **Communication:** information sharing
2. **Availability failures**

   **Availability:** accessibility and operational readiness
3. **Liveness failures**

   **Liveness:** eventual progress and completion of all valid operations
4. **Integrity failures**

   **Integrity:** correct completion of operations

While Pinto trades against a variety of value which is subject to censorship, the currency itself is designed to be free from censorship. Due to the lack of censorship resistant value on chain (besides ETH), Pinto must manage the risk of censorship by minimizing the concentration of risk of censorship by any one party. Instances where some of the value Pinto trades against is censored, Pinto's price and liquidity would fall, but the integrity of the protocol as a whole would be maintained.

The current distribution of underlying liquidity is split amongst:

* ETH, which is censorship resistant.
* cbETH, cbBTC and USDC, all of which are censorable by Circle/Coinbase.
* WSOL, which is censorable by Wormhole.

Future upgrades to the [Deposit whitelist](../resources/contracts.md#current-deposit-whitelist) will incentivize [Converting](../pinto-mechanics/silo-the-perfect-complement-to-credit/converts-changing-price-from-within.md) assets censorable by Circle/Coinbase into assets censorable by other entities, further decentralizing the risk of censorship within the protocol.

A future blacklist mitigation mechanism will extend the censorship resistance of the protocol by pushing the risk of holding censorable value within the protocol onto the holders of that value, instead of the protocol as a whole, by automatically freezing the Pinto in the censored pool. In this case, even if one of the non-Pinto assets in a Pinto liquidity pool is censored, while total liquidity would decrease, the value in all the other pools and pure Pinto would be protected. This design will safeguard the health of the protocol and encourage participants to favor Depositing value that increases overall censorship resistance.

### Trustlessness — Pinto is building fiat currency free from the risk of arbitrary money printing and interest rate manipulation.

**Trustlessness:** reliability is assured through autonomy, incorruptibility, and verifiability rather than trust.

* **Reliability:** consistent and correct performance.
  * Reliable systems function as expected over time under both normal and adverse conditions.
* **Autonomy:** rule compliance guaranteed by internal mechanisms.
  * A system is autonomous if its rules are upheld by protocol design and crypto-economics without arbitrary or subjective judgement.
* **Incorruptibility:** resistance to unauthorized change.
  * Incorruptible systems prevent rules from being manipulated and tampered with. Change occurs only through explicitly defined mechanisms and authorized processes, ensuring the system's integrity cannot be compromised.
* **Verifiability:** the ability to independently validate correctness.
  * A system is verifiable to a participant if they can confirm correctness without trusting any party. Verification is typically enabled by transparency, reproducibility, or cryptographic proofs.

Pinto functions autonomously according to verifiable rules and parameters, which the Pinto Community Multisig (PCM) [upgrades transparently](../appendix/upgradability.md) to improve the protocol. Two weeks after the protocol reaches 500M supply, the PCM will forfeit governance of Pinto, with the exception of fixing security vulnerabilities and bugs. In its place, a permissionless fork system will enable continued improvements while protecting participants from having the code underlying their currency ever changed without their consent.

### Permissionlessness — Anyone with an internet connection and funds on the Ethereum network can participate in Pinto.

**Permissionlessness:** the absence of approval requirements for participation.

**Permissioned:** the quality of requiring approval for participation.

Note: Barriers of strict technical capacity do not constitute permissions (*e.g.,* internet connection, gas payment).

Pinto is open for anyone to participate.

### Fairness — The Pinto printer is designed to be free from capture.

**Fair:** treating all parties impartially according to agreed upon rules and standards.

In a fair market, informed participants act freely and compete on a playing field with the following properties:

* existing competitive advantages are difficult to entrench. 'Capture' is difficult, restricted to product or strategy alpha rather than privileged access or anti-competitive techniques.
* while participants can spend to achieve certain advantages over others, each additional marginal increase in advantage over other participants has increasing marginal costs.
* latency and information asymmetry are minimal.

Pinto functions according to explicitly defined rules. While Pinto rewards older and larger [Deposits](../resources/glossary.md#deposit) with more mints, the competitive advantage of older Deposits decreases over time and larger Deposits cost more for each marginal unit of value Deposited. [Tractor](../pinto-mechanics/toolshed/tractor-automating-the-farm.md) makes autonomous execution available to every participant, independent of technical savvy, and minimizes information asymmetry within the constraints of the EVM.

### Open-Source — From code to plain language write-ups, Pinto is accessible to everyone.

**Open Source:** software that is freely available for anyone to:

1. run;
2. study and modify;
3. redistribute in original and modified form.

The protocol is [completely open-source](https://github.com/pinto-org), and tremendous effort has gone into defining it and putting it into context, from rigorous technical documentation (*i.e.*, [the whitepaper](https://pinto.money/pinto.pdf)) to plain language [explainers](../README.md).

## The Properties of USD

### Scalable — Pinto can grow infinitely to meet market demand for trustless low-volatility currency.

**Scalable:** competitive volatility and carrying costs can be sustained at arbitrary supply.

Collateralized stablecoins are limited by the amount of available collateral. Due to the lack of crypto-native collateral, collateralized stablecoins have been forced to sacrifice Ethereum's values and use centralized collateral in order to scale to meet demand. Instead of collateral, Pinto uses credit, which is infinitely scalable and network-native, enabling Pinto to grow to meet arbitrary demand without compromising on Ethereum's values.

### Low Volatility — Pinto seeks to minimize the volatility of its value through thoughtful incentives instead of trying to maintain a perfect peg.

**Low Volatility:** purchasing power varies minimally over time.

The stablecoin trilemma states that a stablecoin cannot be stable, scalable and decentralized. Pinto strikes the optimal balance within this trilemma by sacrificing perfect stability in favor of low volatility, thereby enabling it to scale to meet arbitrary demand without sacrificing the benefits of decentralization – which is not an end in and of itself – namely trustlessness, permissionlessness, censorship resistance and fairness.

### Medium of Exchange — Prioritizing low volatility and yield over upward price movement makes Pinto the optimal crypto-native Medium of Exchange.

**Medium of Exchange:** an asset widely accepted as payment, enabling trade without direct barter.

Pinto has the unique combination of being low in volatility and generating native yield, which makes an optimal medium of exchange between various types of value. [sPinto](../pinto-mechanics/toolshed/spinto-composing-pinto-with-defi.md), the fungible yield-bearing ERC-20 wrapper of Pinto Deposits, offers the ability to integrate Pinto into existing DeFi primitives and distribute yield to liquidity providers with minimal friction.

### Unit of Account — Low volatility and algorithmic distribution of new mints make Pinto the optimal crypto-native Unit of Account for loans.

**Unit of Account:** a monetary standard used to price and compare value.

Unlike centralized fiat currencies, in which new currency is printed and distributed arbitrarily, often devaluing the wealth of the respective system's participants and the purchasing power of each unit of the currency, Pinto autonomously distributes newly minted currency directly to its holders. Combined with its native volatility-minimization mechanisms, the protocol creates a currency designed to serve as a unit of account for value and loans of value.
