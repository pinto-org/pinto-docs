# Minting

At the start of each [Season](../resources/glossary.md#season), Pinto deterministically mints new Pinto and distributes them to Farmers. Minting Pinto serves two purposes: incentivizing timekeeping and target maintenance.

Pinto are minted to incentivize timekeeping as a function of how long after the earliest time the [`gm`](../resources/glossary.md#gm) function could be called to begin the next Season. For more information on how many Pinto are minted to incentivize the `gm` function call, see the [Pinto whitepaper](https://pinto.money/pinto.pdf#page=7).

Pinto are minted to facilitate target maintenance as a function of the TWA∆P, the time weighted average shortage or excess of Pinto across all liquidity pools on the Minting Whitelist over the previous Season. The newly minted Pinto are distributed deterministically along various Shipping Routes.

### Current Minting Whitelist

<table><thead><tr><th width="236">Contract</th><th>Base Address</th></tr></thead><tbody><tr><td>PINTO:cbETH LP</td><td><a href="https://basescan.org/address/0x3e111115A82dF6190e36ADf0d552880663A4dBF1">0x3e111115A82dF6190e36ADf0d552880663A4dBF1</a></td></tr><tr><td>PINTO:cbBTC LP</td><td><a href="https://basescan.org/address/0x3e11226fe3d85142B734ABCe6e58918d5828d1b4">0x3e11226fe3d85142B734ABCe6e58918d5828d1b4</a></td></tr><tr><td>PINTO:USDC LP</td><td><a href="https://basescan.org/address/0x3e1133aC082716DDC3114bbEFEeD8B1731eA9cb1">0x3e1133aC082716DDC3114bbEFEeD8B1731eA9cb1</a></td></tr></tbody></table>

### **Shipping Routes**

Shipping Routes determine how Pinto mints based on TWA∆P are distributed to different components of the system. Mints for the gm reward and [Flood](flood.md) are distributed independent of Shipping Routes.

If Pinto allocated to a particular Shipping Route exceed the maximum Pinto that Shipping Route can handle (*i.e.*, there are no more [Unharvestable Pods](../resources/glossary.md#harvestable-pods) in the Field), the excess Pinto are distributed to the other Shipping Routes in proportion to their allocations. The Silo Shipping Route can handle an infinite number of Pinto mints per Season.

Pinto was deployed with an initial mint of 1000 Pinto. Thereafter, Pinto mints based on TWA∆P at the start of each Season are distributed as follows:

Between a supply of 1000 and 1 billion Pinto:

* 48.5% to [Pods](../resources/glossary.md#pods) at the front of the [Pod Line](../resources/glossary.md#pod-line);
* 48.5% to [Stalkholders](../resources/glossary.md#stalkholders) in the [Silo](../resources/glossary.md#silo); and
* 3% to the [Pinto development budget contract](../resources/contracts.md#misc).

In the Season that crosses one billion Pinto, repayment weights apply only to the portion of the standard mint above that threshold. If a repayment contract cannot accept its shipment, Pinto burns only that allocation. The debt remains outstanding and other recipients keep their allocations. The following weights apply above one billion Pinto until [Beanstalk obligations](../appendix/beanstalk-obligations/README.md) are repaid.

* 48.5% to Pods at the front of the Pod Line;
* 48.5% to Stalkholders in the Silo; and
* 3% to old [Beanstalk](https://bean.money) holders.

After old Beanstalk holders are recapitalized:

* 50% to Pods at the front of the Pod Line; and
* 50% to Stalkholders in the Silo.
