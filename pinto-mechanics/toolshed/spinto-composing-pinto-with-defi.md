# sPinto: Composing Pinto with DeFi

The [Pinto printer](../../why-pinto/pinto-prints-for-the-people.md) has the potential to be one of the most powerful forces in crypto. However, there is a major friction point to connect the printer with the rest of DeFi: [Silo Deposits](../../resources/glossary.md#deposit) are not fungible.

Due to the need for the protocol to minimize bank runs, the [Stalk System](../silo-the-perfect-complement-to-credit/the-stalk-system-defis-first-bank-run-minimization-mechanism.md) introduces the element of time to index Deposits, which necessitates its use of the ERC-1155 semi-fungible token standard. In other words, Deposits are treated differently based on the time since they were Deposited in the Silo.

However, DeFi protocols currently run almost exclusively on the ERC-20 fungible token standard and rarely support ERC-1155 tokens. Therefore, holders of Pinto were unable to earn prints while using Pinto in other DeFi protocols, limiting the utility of Pinto.

### **Enter sPINTO**

sPinto is a permissionless yield-bearing version of Pinto that wraps ERC-1155 Pinto Deposits in an ERC-20 fungible token, thereby enabling the composition of the Pinto printer with DeFi.

<figure><img src="../../.gitbook/assets/spinto-composing-pinto-with-defi.png" alt=""><figcaption></figcaption></figure>

You can Wrap Pinto or Pinto Deposits into sPinto. When sPinto shares are outstanding, the Wrap price includes unvested Pinto and the value of unsold Flood proceeds. The Wrap and Unwrap rates can differ. Check the Unwrap preview for the amount you can redeem. The vesting schedule and redemption calculation are unchanged. [See PI-18](https://pinto.money/pi/18/).

<figure><img src="../../.gitbook/assets/spinto-composing-pinto-with-defi-2.png" alt=""><figcaption></figcaption></figure>

Any holder of sPinto can Unwrap their sPinto into Pinto Deposits. Unwraps receive the Deposits with the lowest amount of Stalk held by the sPinto contract at the time of Unwrap.

<figure><img src="../../.gitbook/assets/spinto-composing-pinto-with-defi-3.png" alt=""><figcaption></figcaption></figure>

sPinto is non-rebasing, meaning that when Pinto prints, the number of sPinto holders own remains constant, but the number of Pinto the sPinto can be Unwrapped for increases.

<figure><img src="../../.gitbook/assets/spinto-composing-pinto-with-defi-4.png" alt=""><figcaption></figcaption></figure>

### **Lessoned Learned From Root**

Because Deposits have different numbers of [Stalk](../../resources/glossary.md#stalk) per Pinto Denominated Value (PDV), the system needs a method to create fungibility upon Wrapping, and determine how much Stalk per PDV to distribute upon Unwrapping. If a Depositor Wraps Deposits with less Stalk per PDV than the contract has on its Deposits, either the contract has to give them a fungible asset with less PDV or more Stalk per PDV than that of the Deposits they just added.

Upon Wrapping in Root, the ERC-20 Wrapper of Beans in the [Beanstalk](https://bean.money) ecosystem, if the ratio of Stalk per PDV (formerly BDV) on the [Deposits](../../resources/glossary.md#deposit) Wrapped is less than the ratio of Stalk per PDV of Deposits in the Root contract, Root haircuts the number of Root which Depositors receive.

<figure><img src="../../.gitbook/assets/spinto-composing-pinto-with-defi-5.png" alt=""><figcaption></figcaption></figure>

Upon Unwrapping, Root allows holders to receive Deposits with Stalk that have up to the average Stalk per PDV in the contract at the time of Unwrapping. In practice, this creates a tremendous disincentive for newly Deposited value to be Wrapped into Root because it effectively confiscates some portion of the value immediately upon Wrapping.

<figure><img src="../../.gitbook/assets/spinto-composing-pinto-with-defi-6.png" alt=""><figcaption></figcaption></figure>

To put all Wrapped Deposits into the same fungible token without a haircut of PDV on value Wrapped with less Stalk per PDV than the contract has, sPinto awards such assets with a Stalk bonus instead. To prevent Stalk theft, sPinto distributes the Deposits with the lowest Stalk per PDV at the time of Unwrapping. In the instance where someone is leaving the system entirely, they will not care about the lower amount of Stalk. The combination of a Stalk bonus to Wrap newer Deposits and a small friction to Unwrap makes sPinto attractive to use and sticky, marking a significant improvement over the Root model.

### **sPinto x Flood**

Flood proceeds belong to the vault collectively. sPinto can claim non-Pinto proceeds from current and former Wells and use them to buy Pinto. The vault evaluates each Well independently. It can sell a smaller amount or defer a sale until it has sufficient price history and can meet the minimum proceeds requirement. [See PI-18](https://pinto.money/pi/18/).

### **Downsides of sPinto**

sPinto holders make two primary sacrifices in exchange for fungibility. First, sPinto holders may not receive as much Stalk as if they were holding Deposited Pinto directly in the Silo because as new Pinto Deposits with less Stalk than the average Stalk per Pinto enter the sPinto contract, the number of Stalk per Pinto decreases for all sPinto holders. Second, sPinto holders are not able to [Convert](../../resources/glossary.md#convert-1), and thereby realize opportunity cost for holding sPinto in the form of the potential to increase their PDV and receive a [Stalk Bonus](../../resources/glossary.md#convert-down-bonus-stalk-bonus).

### Upgradability

sPinto is an upgradable contract, owned by the PCM.

### Security

For the current scope, rewards and vulnerability reporting instructions, see [Pinto on Sherlock](https://app.sherlock.xyz/bug-bounties/d4266938-3218-4e50-bde6-767df7681510). Cantina and EgisSec audited sPinto. Their reports are linked below.

* <https://github.com/Egis-Security/audits/blob/main/reports/SiloedPinto.pdf>
* <https://cantina.xyz/portfolio/c7410678-05f5-4dc3-bdbd-976d11738bcd>

### **In Summary**

sPinto is designed to let people combine the most lucrative feature of algorithmic fiat money – prints paid directly to those who Deposit in the system – with simultaneous use of their Pinto in other DeFi protocols. sPinto solves the problems of Root, and will likely play an essential role in the widespread adoption of Pinto throughout crypto so it can save Ethereum from its overwhelming dependence on centralized stablecoins.

Users can wrap Pinto or Pinto Deposits into sPinto [here](https://pinto.money/wrap).
