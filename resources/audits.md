# Audits

<figure><img src="../.gitbook/assets/group-2.png" alt=""><figcaption></figcaption></figure>

Pinto and its predecessor, Beanstalk, have undergone protocol and feature audits. Each report covers the code and dates specified by its authors. See the reports below and check Sherlock for current bounty scope, rewards and submission instructions.

[Pinto bug bounty on Sherlock](https://app.sherlock.xyz/bug-bounties/d4266938-3218-4e50-bde6-767df7681510)

## Inherited Security

Pinto was forked from Beanstalk after BIP-50 was deployed. From this, Pinto inherits the audits and security efforts of Beanstalk on the vast majority of the protocol code. Detailed information about the audit history of Beanstalk can be found at the link below.

{% embed url="https://docs.bean.money/almanac/protocol/audits" %}

## Improvements Beyond Beanstalk

The list below covers PI-0 through PI-9. See [Pinto Improvements](https://pinto.money/pi/) for all releases, including PI-17 and PI-18. The scope of each audit is listed under [Audit Coverage](#audit-coverage).

* [PI-0: Update Pump Parameters](https://github.com/pinto-org/protocol/pull/1) (November 19, 2024)
* [PI-1: Convert Newly Earned Pinto and Misc. Bug Fixes](https://github.com/pinto-org/protocol/pull/2) (November 26, 2024)
* [PI-2: Remove Anti Lambda to Lambda Convert](https://github.com/pinto-org/protocol/pull/3) (November 27, 2024)
* [PI-3: Bug Fixes and Parameter Changes](https://github.com/pinto-org/protocol/pull/4) (December 4, 2024)
* [PI-4: Demand for Soil Adjustments](https://github.com/pinto-org/protocol/pull/5) (December 8, 2024)
* [PI-5: Soil Issuance and Parameter Changes](https://github.com/pinto-org/protocol/pull/7) (January 2, 2025)
* [PI-6: Soil Issuance Below Value Target and Crop Ratio Changes](https://github.com/pinto-org/protocol/pull/8) (March 12, 2025)
* [PI-7: Convert Down Penalty](https://github.com/pinto-org/protocol/pull/33) (March 25, 2025)
* [PI-8: Misc. Efficiency Improvements](https://github.com/pinto-org/protocol/pull/54) (April 17, 2025)
* [PI-9: Helper Function Bug Fix](https://github.com/pinto-org/protocol/pull/77) (April 18, 2025)

## Audit Coverage

An audit covers only the code, commit and dates in its report. These are the public audit reports for code written for Pinto. [PR #72](https://github.com/pinto-org/protocol/pull/72) lists the files and proposals in the protocol review, which started before PI-9 was final.

| Code reviewed | Auditor | Review | Report |
| --- | --- | --- | --- |
| Pinto protocol at commit [`7d3e705`](https://github.com/pinto-org/protocol/commit/7d3e705587657578ec7d845854cfaa17deb37191) | [Cantina](https://cantina.xyz/welcome) | April 16 to May 1, 2025 | [Report](https://cantina.xyz/portfolio/f4a10034-7f7b-4c50-b33d-a7ac75b7eaef) |
| Tractor Sow Blueprint and its helper contracts, at commit [`c9eb6ff`](https://github.com/pinto-org/protocol/commit/c9eb6ff25dd0ae87d454ab4e5b719af3ca402f72): `SowBlueprintv0`, `SiloHelpers`, `PriceManipulation`, `PerFunctionPausable` and `OperatorWhitelist` | [Egis](https://github.com/Egis-Security/audits) | Report dated April 5, 2025 | [Report](https://arweave.net/W7cfGzLVsTAEb65AR4wYfFLOl5Nm3EMy0Sg3Dk7C7e0) |
| [sPinto](how-to-guides/spinto/README.md) before launch, at commit `2fa16cd` | Cantina | February 6 to 14, 2025 | [Report](https://cantina.xyz/portfolio/c7410678-05f5-4dc3-bdbd-976d11738bcd) |
| sPinto before launch, at commit `2fa16cd`: `AbstractSiloedPinto`, `SiloedPinto` and `LibPrice` | Egis | February 2025 (the report prints the year as 2024) | [Report](https://github.com/Egis-Security/audits/blob/main/reports/SiloedPinto.pdf) |

[Pinto Exchange](https://pinto-exchange.gitbook.io/exchange/resources/audits) is a fork of Basin. Its audits page lists the Basin reports and the parts they do not cover.

### Releases Without a Public Audit Report

As of December 26, 2026, there is no public audit report to list here for:

* The releases from PI-9 through PI-18 as deployed, including the default Well fee, Auto Convert and Qualified Redemption.
* sPinto 1.1.0, which replaced the earlier sPinto implementation in [PI-18](../pinto-improvements/pi-18.md).

[PI-16](../pinto-improvements/pi-16.md) funded an audit of Auto Convert. This page will link to its report when one is public.

sPinto is an extension of Pinto built entirely external to the protocol contracts.
