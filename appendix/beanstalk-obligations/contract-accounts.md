# Contract Accounts

{% hint style="warning" %}
**Please wait before trying to claim.** Do not send a receiver designation through the Ethereum messenger listed below. Its Base destination differs from the Contract Payback Distributor, as documented in [PI-15](../../pinto-improvements/pi-15.md). Direct claims on Base have also not been verified. Do not redeploy a Safe or enable account delegation to try to claim.
{% endhint %}

Some Beanstalk holders used contract accounts, such as multisig wallets. A contract may have different addresses on Ethereum and Base. The Contract Payback Distributor on Base is designed to hold Beanstalk Silo Tokens, Beanstalk Fertilizer and Beanstalk Pods for eligible contract accounts.

### Claim Status

A direct claim requires a claim record for the account in the Base distributor. Having a contract at the same address on Base does not establish eligibility. A cross-chain claim requires the distributor to receive and record a receiver designation. The Ethereum messenger listed here cannot register that designation with the listed distributor.

Wait for verified claim instructions on this page. This notice applies only to contract-account claims through the distributor.

### Assets Covered

The distributor is designed to transfer the following assets once per eligible account.

* **Beanstalk Silo Tokens** (ERC-20) to the receiver's wallet or [Farm Balance](../../resources/glossary.md#farm-assets)
* **Beanstalk Fertilizer** (ERC-1155) to the receiver's wallet
* **Beanstalk Pods** in the repayment Field to the receiver's account

### Contracts

For reference only. Do not send transactions to these addresses to claim.

| Contract                            | Type           | Address                                                                                                               |
| ----------------------------------- | -------------- | --------------------------------------------------------------------------------------------------------------------- |
| Contract Payback Distributor (Base) | Proxy          | [0xbA941Af3292c49b585f4EC5C8164c1dfc893EEdC](https://basescan.org/address/0xbA941Af3292c49b585f4EC5C8164c1dfc893EEdC) |
| Contract Payback Distributor (Base) | Implementation | [0xED3Ead9D8b6E57f666E60ccf833f3ed1Be2Dd4c0](https://basescan.org/address/0xED3Ead9D8b6E57f666E60ccf833f3ed1Be2Dd4c0) |
| L1 Contract Messenger (unavailable)    | —              | [0xD2abd9a7E7F10e3bF4376fb03A07fca729A55b6f](https://etherscan.io/address/0xD2abd9a7E7F10e3bF4376fb03A07fca729A55b6f) |
