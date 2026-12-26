# PI-7: Dynamic Convert Down Penalty

Executed on March 25, 2025 at 20:44 UTC.

## Summary <a href="#id-9e3e4019-aad5-83de-a8c9-01d7f6f65a63" id="id-9e3e4019-aad5-83de-a8c9-01d7f6f65a63"></a>

Introduce a Dynamic [Stalk](../resources/glossary.md#stalk) Penalty to [Pinto](../resources/glossary.md#pinto) -> LP [Converts](../resources/glossary.md#convert) as a function of the [L2SR](../resources/glossary.md#liquidity-to-supply-ratio-l2sr) and a bounded counter determined by whether previous [Seasons](../resources/glossary.md#season) were spent above or below the value target.

Decrease the Excessively High Price threshold (Pupper) to account for the higher volatility above the value target that this Dynamic Stalk Penalty potentially creates.

## Links <a href="#id-826e4019-aad5-8390-b5e5-0101a8144b10" id="id-826e4019-aad5-8390-b5e5-0101a8144b10"></a>

* [Implementation PR](https://github.com/pinto-org/protocol/pull/33)
* Implementation Commit: [`4c3d94586f988dd944d6444fe492fff155962201`](https://github.com/pinto-org/protocol/commit/4c3d94586f988dd944d6444fe492fff155962201)
* [Safe Transaction](https://app.safe.global/transactions/tx?safe=base:0x2cf82605402912C6a79078a9BBfcCf061CbfD507\&id=multisig_0x2cf82605402912C6a79078a9BBfcCf061CbfD507_0x144471837b224e09b6d809ed87bdaacd9d9ce313752c17015118552b5e5785d2)
* [Diamond Cut Transaction](https://basescan.org/tx/0x7b860fc2cb8e2ecfec5cad58e3e8a120d99023de7ef5a05f077700ff7200e5cc)

## Problem <a href="#id-02be4019-aad5-8214-b5a3-816e7b596e5f" id="id-02be4019-aad5-8214-b5a3-816e7b596e5f"></a>

Previously, when the price of Pinto crossed above its value target, the Convert Down Penalty went from 100% (*i.e.*, loss of [Grown Stalk](../resources/glossary.md#grown-stalk) above the [non-Germinating](../resources/glossary.md#germination) minimum) to 0% (*i.e.*, no Penalty). Given the overwhelming preference demonstrated by Depositors to hold LP over Pinto in the [Silo](../resources/glossary.md#silo), as soon as the Convert Penalty went to 0, there were Pinto -> LP Converts that returned the price to its value target. This had the effect of keeping the time the price spent above its value target to an absolute minimum.

While this minimized the amount of minting, which can minimize downside volatility, it also compromised the protocol’s ability to oscillate across the value target, and to spend comparable amounts of time above and below the value target, which decreases utility and therefore long-term demand.

The binary between a 100% penalty and no penalty to Convert Down also favored users with automated execution, concentrating the distribution of LP [Deposits](../resources/glossary.md#deposit) and therefore control of the ability to Convert Up when the price is below its value target. A widespread distribution of LP and Pinto ownership is healthier for the protocol than a concentrated one.

## Solution <a href="#id-870e4019-aad5-83ac-a536-011b239a20d9" id="id-870e4019-aad5-83ac-a536-011b239a20d9"></a>

Introduce a Dynamic Stalk Penalty for Pinto -> LP Converts as a function of the L2SR and a counter from 0 to 12 that increases by 1 when a Season has TWAΔP>0 and decreases by 1 otherwise. The penalty ratio ranges from 0% to 100% of the Stalk accumulated from [Seeds](../resources/glossary.md#seeds) of the Converted Deposit. The penalty preserves the minimum Grown Stalk required for the output Deposit to remain non-Germinating.

The Stalk Penalty Factor updates according to the counter rule below.

To implement this system, introduce a `CONVERT_DOWN_PENALTY` gauge system that updates the Dynamic Stalk Penalty incurred by Pinto -> LP Converts.

We define the Stalk Penalty Factor in Season t (Gt​) for a given Season of PI-7 deployment (t0​), maximum Stalk Penalty Factor (Gmax, where Gmax=12), and time-weighted average Pinto supply delta over the previous Season (TWAΔPt−1​) as:

Gt​=⎩⎨⎧​0min(12,Gt−1​+1)max(0,Gt−1​−1)​at initializationif TWAΔPt−1​>0if TWAΔPt−1​≤0​

We define the Dynamic Stalk Penalty for Pinto -> LP Converts (g∗) for a given instantaneous [Pump](https://docs.basin.exchange/components/pump)-reserve price of the output [Well](https://docs.basin.exchange/components/well) (P), Pupper, Gt​, L2SR at the end of the previous Season (RW), optimal L2SR (RW∗), and Gmax as:

qt​g∗​={qt−1​min(1,RW∗RW​(1−log2​(13)log2​(Gt​+1)​))​if RW=0otherwise​={0qt​​if P>Pupperotherwise​​

![](https://hackmd.io/_uploads/rJAabSj2ke.png)

The stored penalty ratio qt​ is initialized to 0. These normalized equations omit fixed-point rounding. The applied loss is rounded upward and capped to preserve the non-Germinating minimum. If supplied Grown Stalk is already below that minimum, this helper leaves it unchanged and applies no additional loss. The chart shows the decaying Dynamic Stalk Penalty as Seasons are spent above the value target:

* The blue line shows the penalty when RW is equal to 40%.
* The purple line shows the penalty when RW is equal to 20%.
* The green line shows the penalty when RW is equal to 10%.

Decrease Pupper (`excessivePriceThreshold`) from $1.05 to $1.025.

## Rationale <a href="#id-43be4019-aad5-8213-a778-81fac191b374" id="id-43be4019-aad5-8213-a778-81fac191b374"></a>

With the introduction of a Dynamic Stalk Penalty for Pinto -> LP Converts that uses a gauge that increases by 1 each Season the protocol logs a TWAΔP>0 and decreases by 1 each Season the protocol logs a TWAΔP≤0, from 0-12, the protocol can discover the Stalk Penalty at which Converts are disincentivized sufficiently to enable the protocol to keep the price above the value target and then oscillate the penalty above and below this penalty % to incentivize the protocol to alternate each Season above and below the value target. This should lead to more oscillations across the value target, and therefore utility for Pinto.

The logarithmic factor falls most sharply when the counter first increases from zero, then falls more slowly with each additional increase. This favors reaching a Season with a TWAΔP>0 after an extended period where TWAΔP<0 for multiple Seasons. The aim is to let the price move above its target after a prolonged period below it, while making smaller adjustments when the price is already alternating around the target.

The L2SR is factored into the Penalty because at higher liquidity levels the protocol is more comfortable spending more time above the value target and printing more Pinto, so it should further disincentivize Converts in those instances than when it has lower liquidity.

The Excessively High Price threshold (Pupper) is lowered from $1.05 to $1.025 so Pinto-to-LP Converts can bypass the Dynamic Stalk Penalty once the output Well’s price exceeds $1.025. Allowing them to bypass the penalty at a lower price helps limit how far and how long the price stays above the target, reducing the risk of excessive minting.

## Contract Changes <a href="#id-417e4019-aad5-82ee-a253-81306795c70d" id="id-417e4019-aad5-82ee-a253-81306795c70d"></a>

### Initialization <a href="#d29e4019-aad5-83e9-838d-81d37ca9ee58" id="d29e4019-aad5-83e9-838d-81d37ca9ee58"></a>

`InitPI7.init()` at [`0xd44375790b7ef3d2b0d9b0b96cac0476fcdee568`](https://basescan.org/address/0xd44375790b7ef3d2b0d9b0b96cac0476fcdee568#code) lowered `excessivePriceThreshold` from `1.05e6` ($1.05) to `1.025e6` ($1.025). It added the `CONVERT_DOWN_PENALTY` gauge with penalty ratio 0, counter 0, a counter step of 1 per Season, and a counter cap of 12.

### Facet Changes <a href="#id-505e4019-aad5-83ae-bd74-817e90b3967c" id="id-505e4019-aad5-83ae-bd74-817e90b3967c"></a>

| Facet                  | Action        | Previous Implementation                                                                                                      | New Implementation                                                                                                           |
| ---------------------- | ------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `ConvertFacet`         | Replace       | [`0x7Bab1D09727BE8F0427c6DD1d503b3D4BA697D93`](https://basescan.org/address/0x7Bab1D09727BE8F0427c6DD1d503b3D4BA697D93#code) | [`0x1F421eC312C60f9f6E9f6F79e0E56f496aE27e4e`](https://basescan.org/address/0x1F421eC312C60f9f6E9f6F79e0E56f496aE27e4e#code) |
| `ConvertGettersFacet`  | Add / Replace | [`0x115E83Bcb217A06D13210009e7CD8b44cE1af509`](https://basescan.org/address/0x115E83Bcb217A06D13210009e7CD8b44cE1af509#code) | [`0xfBaD01D4C722B0850444DD63dc273aD2c1C0d321`](https://basescan.org/address/0xfBaD01D4C722B0850444DD63dc273aD2c1C0d321#code) |
| `PipelineConvertFacet` | Replace       | [`0x1C3ecf2ae6bD491d112F5A2CEa5927A231437437`](https://basescan.org/address/0x1C3ecf2ae6bD491d112F5A2CEa5927A231437437#code) | [`0x7a28DFd0e5BBf281e0a853BFEb4609FF093D0BD1`](https://basescan.org/address/0x7a28DFd0e5BBf281e0a853BFEb4609FF093D0BD1#code) |
| `GaugeFacet`           | Add / Replace | [`0x25cE5E07e26b4140086F28834DEA1c092Fc10f90`](https://basescan.org/address/0x25cE5E07e26b4140086F28834DEA1c092Fc10f90#code) | [`0x55C0e1643e70f9Fb7eEb8c640A303ad9DE263302`](https://basescan.org/address/0x55C0e1643e70f9Fb7eEb8c640A303ad9DE263302#code) |
| `SeasonFacet`          | Replace       | [`0xa932CaB249fc9ddd073cdB5d40Bf304a50025CD6`](https://basescan.org/address/0xa932CaB249fc9ddd073cdB5d40Bf304a50025CD6#code) | [`0x5D1f0c38835A0fb55B5Df11341ae217F1f8a01DA`](https://basescan.org/address/0x5D1f0c38835A0fb55B5Df11341ae217F1f8a01DA#code) |
| `ApprovalFacet`        | Replace       | [`0xA7DF4372b0404Cd468703451950e2af8615996b2`](https://basescan.org/address/0xA7DF4372b0404Cd468703451950e2af8615996b2#code) | [`0x65d67f299A4Ad1CfF49a6C77A2Fb463A86643Ab4`](https://basescan.org/address/0x65d67f299A4Ad1CfF49a6C77A2Fb463A86643Ab4#code) |
| `SeasonGettersFacet`   | Replace       | [`0xF3D017981D0818274210661BA3cc85D143aFA78E`](https://basescan.org/address/0xF3D017981D0818274210661BA3cc85D143aFA78E#code) | [`0xab2a1bC987e64C4bE13fFB090b01A5888a345C9e`](https://basescan.org/address/0xab2a1bC987e64C4bE13fFB090b01A5888a345C9e#code) |
| `ClaimFacet`           | Replace       | [`0xcbb67C0dADf1c2774215d8AFd4fEF34C7741474B`](https://basescan.org/address/0xcbb67C0dADf1c2774215d8AFd4fEF34C7741474B#code) | [`0x8738F66d4a0431B084b7fF8f59097312A5B5531F`](https://basescan.org/address/0x8738F66d4a0431B084b7fF8f59097312A5B5531F#code) |
| `SiloGettersFacet`     | Replace       | [`0x48F040332c3CcCcF620E3Ed6bBab3d117c9238Ca`](https://basescan.org/address/0x48F040332c3CcCcF620E3Ed6bBab3d117c9238Ca#code) | [`0xa66113Be17098B2594aBA1614055fCc31B3abd67`](https://basescan.org/address/0xa66113Be17098B2594aBA1614055fCc31B3abd67#code) |
| `GaugeGettersFacet`    | Replace       | [`0xB1Cb5aA3c2e91268aAe9C97d59AD90D8DF979DA3`](https://basescan.org/address/0xB1Cb5aA3c2e91268aAe9C97d59AD90D8DF979DA3#code) | [`0x07d6EDB2E4afad408beadAAf30bC21b8F804d1F7`](https://basescan.org/address/0x07d6EDB2E4afad408beadAAf30bC21b8F804d1F7#code) |
| `OracleFacet`          | Replace       | [`0x72827F9a9C3F4A0e36C7DE20BB7B830ABF385D2E`](https://basescan.org/address/0x72827F9a9C3F4A0e36C7DE20BB7B830ABF385D2E#code) | [`0x7256FAd9Eb704173aFE2185D1A44EDF826FF6C86`](https://basescan.org/address/0x7256FAd9Eb704173aFE2185D1A44EDF826FF6C86#code) |

### Other Contract / Parameter Changes <a href="#de7e4019-aad5-83d6-bff4-017beff15d82" id="de7e4019-aad5-83d6-bff4-017beff15d82"></a>

`ApprovalFacet`, `SeasonGettersFacet`, `ClaimFacet`, `SiloGettersFacet`, `GaugeGettersFacet`, and `OracleFacet` retained their own source files and interfaces. `SeasonFacet` changed only a comment in its own source. Shared dependencies can still change. The externally linked libraries below were redeployed. A changed deployment address does not imply every library function changed. `ConvertGettersFacet`, `GaugeFacet`, `ApprovalFacet`, `SiloGettersFacet`, `GaugeGettersFacet`, and `OracleFacet` have no externally linked libraries in their new deployed metadata.

| Library              | Previous Implementation                                                                                                                                                                                                                                                                                          | New Implementation                                                                                                           | Used By                                          |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| `LibEvaluate`        | [`0xfad4e8659830d22ce9e4d87eaef52674bf805fdb`](https://basescan.org/address/0xfad4e8659830d22ce9e4d87eaef52674bf805fdb#code)                                                                                                                                                                                     | [`0x9a2848cbde1d2fcaeebb712fd8f1eb65a4bda874`](https://basescan.org/address/0x9a2848cbde1d2fcaeebb712fd8f1eb65a4bda874#code) | `SeasonFacet`                                    |
| `LibGauge`           | [`0x573c652702091e7265688902ef63c82e21917b4f`](https://basescan.org/address/0x573c652702091e7265688902ef63c82e21917b4f#code)                                                                                                                                                                                     | [`0xd749370071c7fe42bbe7b81dfa85ba8ec24864b0`](https://basescan.org/address/0xd749370071c7fe42bbe7b81dfa85ba8ec24864b0#code) | `SeasonFacet`                                    |
| `LibIncentive`       | [`0x6fac8752c40475c83720acbad2f0c32476243350`](https://basescan.org/address/0x6fac8752c40475c83720acbad2f0c32476243350#code)                                                                                                                                                                                     | [`0x5630463e432cbd8ddb870d646213011da9166889`](https://basescan.org/address/0x5630463e432cbd8ddb870d646213011da9166889#code) | `SeasonFacet`                                    |
| `LibShipping`        | [`0xab1d90c08dfa6d4c520dad967e97c5eee1d61af2`](https://basescan.org/address/0xab1d90c08dfa6d4c520dad967e97c5eee1d61af2#code)                                                                                                                                                                                     | [`0xd8a274fcabe2a5cfc1c18b1f844f7fb2941d38f5`](https://basescan.org/address/0xd8a274fcabe2a5cfc1c18b1f844f7fb2941d38f5#code) | `SeasonFacet`                                    |
| `LibWellMinting`     | [`0xa31576ac3be233a845e665b98bc384b51e1f4b78`](https://basescan.org/address/0xa31576ac3be233a845e665b98bc384b51e1f4b78#code)                                                                                                                                                                                     | [`0x9500f6e8742ecb924af9c97922851d648b613d07`](https://basescan.org/address/0x9500f6e8742ecb924af9c97922851d648b613d07#code) | `SeasonFacet, SeasonGettersFacet`                |
| `LibFlood`           | [`0x8595c632071edec9ab2cd84350d8eef46f181577`](https://basescan.org/address/0x8595c632071edec9ab2cd84350d8eef46f181577#code)                                                                                                                                                                                     | [`0xc4667d3a3c7c0c42a5bf351f98861963b2597f51`](https://basescan.org/address/0xc4667d3a3c7c0c42a5bf351f98861963b2597f51#code) | `SeasonFacet`                                    |
| `LibGerminate`       | [`0x30f89cd09b92938864b819a552471f2c8771c83d`](https://basescan.org/address/0x30f89cd09b92938864b819a552471f2c8771c83d#code)                                                                                                                                                                                     | [`0xc6f5423a60acd02f0c8d8d6d5281caa00899b0f9`](https://basescan.org/address/0xc6f5423a60acd02f0c8d8d6d5281caa00899b0f9#code) | `SeasonFacet`                                    |
| `LibConvert`         | [`0xcce6631b13ee44ad9d8146241b20f10c1a803aa2`](https://basescan.org/address/0xcce6631b13ee44ad9d8146241b20f10c1a803aa2#code)                                                                                                                                                                                     | [`0x812d9a79aea7db58bc3b0a149ba2694ef37fd1dd`](https://basescan.org/address/0x812d9a79aea7db58bc3b0a149ba2694ef37fd1dd#code) | `ConvertFacet`                                   |
| `LibPipelineConvert` | [`0xb387ad744cc1a80ab629eea5ca15459076719a7a`](https://basescan.org/address/0xb387ad744cc1a80ab629eea5ca15459076719a7a#code) `(ConvertFacet);` [`0xc7ed19335fcfc73552394dd911cdd56db1ac5e56`](https://basescan.org/address/0xc7ed19335fcfc73552394dd911cdd56db1ac5e56#code) `(PipelineConvertFacet)`             | [`0xad2f28b08ff993ee8faaeb20235234ade0773022`](https://basescan.org/address/0xad2f28b08ff993ee8faaeb20235234ade0773022#code) | `ConvertFacet, PipelineConvertFacet`             |
| `LibSilo`            | [`0x5a686e6024d1d40994ae99979ceb63bf67724b04`](https://basescan.org/address/0x5a686e6024d1d40994ae99979ceb63bf67724b04#code) `(ConvertFacet);` [`0x85e7554e3af2cfb5ec7a90b53b15b6730055905c`](https://basescan.org/address/0x85e7554e3af2cfb5ec7a90b53b15b6730055905c#code) `(PipelineConvertFacet, ClaimFacet)` | [`0xf5daf4e2ca77cf48f4ec17d10f0b48a8c2ca9e5c`](https://basescan.org/address/0xf5daf4e2ca77cf48f4ec17d10f0b48a8c2ca9e5c#code) | `ClaimFacet, ConvertFacet, PipelineConvertFacet` |
| `LibTokenSilo`       | [`0x0da233676f46427c31928f5f85678d6737f4ec7e`](https://basescan.org/address/0x0da233676f46427c31928f5f85678d6737f4ec7e#code) `(ConvertFacet);` [`0x31b1b337778948f2d5a1f70722cef7cca1b72e06`](https://basescan.org/address/0x31b1b337778948f2d5a1f70722cef7cca1b72e06#code) `(PipelineConvertFacet, ClaimFacet)` | [`0xecc6509f71b74c9b14f035d35fb9113519f88bb5`](https://basescan.org/address/0xecc6509f71b74c9b14f035d35fb9113519f88bb5#code) | `ClaimFacet, ConvertFacet, PipelineConvertFacet` |

### Function Changes <a href="#d6de4019-aad5-8319-9317-81976c2018df" id="d6de4019-aad5-8319-9317-81976c2018df"></a>

* Updated `convert()` and `pipelineConvert()` to apply the Dynamic Stalk Penalty to Pinto-to-LP Converts before redepositing. The shared internal `LibConvert.downPenalizedGrownStalk()` rounds the calculated loss upward and preserves the minimum Grown Stalk required for a non-Germinating output Deposit. If the supplied Grown Stalk is below that minimum, it returns the input unchanged and zero loss. This additional penalty is applied after the existing conversion calculations and does not replace their penalties.
* Added `ConvertGettersFacet.downPenalizedGrownStalk()`, which returns the remaining and lost Grown Stalk for the supplied Well, [PDV](../resources/glossary.md#pinto-denominated-value-pdv), and Grown Stalk. This preview excludes other changes made during a Convert.
* Added `convertDownPenaltyGauge(bytes,bytes,bytes)`, which returns an encoded penalty ratio and updated counter, followed by unchanged gauge data. The counter increases by 1 when the time-weighted Pinto supply delta is positive and decreases by 1 otherwise, bounded between 0 and 12. A zero computed L2SR retains the previous ratio while updating the counter. The existing gauge engagement path stores the returned values.
* Added `getGaugeData(GaugeId)`, which returns the gauge’s encoded configuration data.
* Added an instantaneous output-Well price check in `LibConvert`. A price strictly above $1.025 bypasses the penalty. The check uses instantaneous Pump reserves and requires a successful USD oracle lookup. Added `LibDeltaB.instantReserves()`, which returns an empty array if the Pump read reverts. An empty instantaneous reserve result causes the penalty price-check path to revert. The shared capped-reserve path interprets an empty result from the separate capped-reserve helper as zero delta rather than falling back to old reserves.

### Event Changes <a href="#id-5a0e4019-aad5-83db-b070-816dfdc7df50" id="id-5a0e4019-aad5-83db-b070-816dfdc7df50"></a>

* Added `ConvertDownPenalty(uint256 stalkLost)`, emitted by both Pinto-to-LP conversion routes with the Grown Stalk lost to this penalty, including when the loss is zero.
* Initialization emitted the existing `AddedGauge` event for the new `CONVERT_DOWN_PENALTY` gauge. The existing `Engaged(GaugeId,bytes)` event reports this gauge’s encoded stored ratio and counter when the gauge is engaged.
