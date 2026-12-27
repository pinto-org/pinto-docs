# Contracts

### Pinto <a href="#pinto" id="pinto"></a>

<table><thead><tr><th width="282">Contract</th><th>Base Address</th></tr></thead><tbody><tr><td>Pinto Protocol</td><td><a href="https://basescan.org/address/0xD1A0D188E861ed9d15773a2F3574a2e94134bA8f">0xD1A0D188E861ed9d15773a2F3574a2e94134bA8f</a></td></tr><tr><td>Pinto ERC-20 Token</td><td><a href="https://basescan.org/address/0xb170000aeeFa790fa61D6e837d1035906839a3c8">0xb170000aeeFa790fa61D6e837d1035906839a3c8</a></td></tr></tbody></table>

### Current Deposit Whitelist

The table shows the configured targets for LP Deposits. At each Sunrise, the Seed Gauge compares each eligible LP token’s actual and target shares of Pinto Denominated Value (PDV), normalized across eligible LP tokens. To qualify, an LP token must account for at least 1% of total non-Germinating whitelisted LP PDV in the Silo.

<table><thead><tr><th width="236">Contract</th><th>Base Address</th><th>Optimal Distribution</th></tr></thead><tbody><tr><td>PINTO</td><td><a href="https://basescan.org/address/0xb170000aeeFa790fa61D6e837d1035906839a3c8">0xb170000aeeFa790fa61D6e837d1035906839a3c8</a></td><td>N/A</td></tr><tr><td>PINTO:cbETH LP</td><td><a href="https://basescan.org/address/0x3e111115A82dF6190e36ADf0d552880663A4dBF1">0x3e111115A82dF6190e36ADf0d552880663A4dBF1</a></td><td>⅓ of LP</td></tr><tr><td>PINTO:cbBTC LP</td><td><a href="https://basescan.org/address/0x3e11226fe3d85142B734ABCe6e58918d5828d1b4">0x3e11226fe3d85142B734ABCe6e58918d5828d1b4</a></td><td>⅓ of LP</td></tr><tr><td>PINTO:USDC LP</td><td><a href="https://basescan.org/address/0x3e1133aC082716DDC3114bbEFEeD8B1731eA9cb1">0x3e1133aC082716DDC3114bbEFEeD8B1731eA9cb1</a></td><td>⅓ of LP</td></tr></tbody></table>

### **DeWhitelisted Pools**

<table><thead><tr><th width="236">Contract</th><th>Base Address</th></tr></thead><tbody><tr><td>PINTOWETH LP</td><td><a href="https://basescan.org/address/0x3e11001CfbB6dE5737327c59E10afAB47B82B5d3">0x3e11001CfbB6dE5737327c59E10afAB47B82B5d3</a></td></tr><tr><td>PINTOWSOL LP</td><td><a href="https://basescan.org/address/0x3e11444c7650234c748D743D8d374fcE2eE5E6C9">0x3e11444c7650234c748D743D8d374fcE2eE5E6C9</a></td></tr><tr><td>PINTOWSTETH LP</td><td><a href="https://basescan.org/address/0x3e1155245ff9a6a019bc35827e801c6ed2ce91b9">0x3e1155245ff9a6a019bc35827e801c6ed2ce91b9</a></td></tr></tbody></table>

### Facets <a href="#facets" id="facets"></a>

Pinto is a [ERC-2535 Diamond](https://eips.ethereum.org/EIPS/eip-2535). You can explore the current list of Pinto facets on Louper, an interface for inspecting Diamonds.

{% embed url="https://louper.dev/diamond/0xD1A0D188E861ed9d15773a2F3574a2e94134bA8f?network=base" %}

### Non-Pinto Assets <a href="#non-bean-assets" id="non-bean-assets"></a>

<table><thead><tr><th width="219">Contract</th><th>Base Address</th></tr></thead><tbody><tr><td>WETH</td><td><a href="https://basescan.org/address/0x4200000000000000000000000000000000000006">0x4200000000000000000000000000000000000006</a></td></tr><tr><td>cbETH</td><td><a href="https://basescan.org/address/0x2Ae3F1Ec7F1F5012CFEab0185bfc7aa3cf0DEc22">0x2Ae3F1Ec7F1F5012CFEab0185bfc7aa3cf0DEc22</a></td></tr><tr><td>cbBTC</td><td><a href="https://basescan.org/address/0xcbB7C0000aB88B473b1f5aFd9ef808440eed33Bf">0xcbB7C0000aB88B473b1f5aFd9ef808440eed33Bf</a></td></tr><tr><td>USDC</td><td><a href="https://basescan.org/address/0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913">0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913</a></td></tr><tr><td>WSOL</td><td><a href="https://basescan.org/address/0x1C61629598e4a901136a81BC138E5828dc150d67">0x1C61629598e4a901136a81BC138E5828dc150d67</a></td></tr></tbody></table>

### sPinto

| Contract Name         | Address                                                                                                               |
| --------------------- | --------------------------------------------------------------------------------------------------------------------- |
| sPinto Token          | [0x00b174d66adA7d63789087F50A9b9e0e48446dc1](https://basescan.org/address/0x00b174d66adA7d63789087F50A9b9e0e48446dc1) |
| sPinto Admin          | [0x71C596E55CaE926cAaF8aa6b96Bec724923FC60D](https://basescan.org/address/0x71C596E55CaE926cAaF8aa6b96Bec724923FC60D) |
| sPinto Implementation | [0x6D3a84cF33aEAd0E3719cB3B628493d97a6E3b92](https://basescan.org/address/0x6D3a84cF33aEAd0E3719cB3B628493d97a6E3b92) |

### Oracles

<table><thead><tr><th width="293">Contract</th><th>Base Address</th></tr></thead><tbody><tr><td>LSD Chainlink Oracle</td><td><a href="https://basescan.org/address/0x1CD1CDDc6383dfD53Acd7A22456A82256730b8Ef">0x1CD1CDDc6383dfD53Acd7A22456A82256730b8Ef</a></td></tr><tr><td><a href="https://data.chain.link/feeds/base/base/eth-usd">ETH/USD Chainlink Data Feed</a></td><td><a href="https://basescan.org/address/0x71041dddad3595F9CEd3DcCFBe3D1F4b0a16Bb70">0x71041dddad3595F9CEd3DcCFBe3D1F4b0a16Bb70</a></td></tr><tr><td><a href="https://data.chain.link/feeds/base/base/cbeth-usd">cbETH/USD Chainlink Data Feed</a></td><td><a href="https://basescan.org/address/0xd7818272B9e248357d13057AAb0B417aF31E817d">0xd7818272B9e248357d13057AAb0B417aF31E817d</a></td></tr><tr><td><a href="https://data.chain.link/feeds/base/base/cbbtc-usd">cbBTC/USD Chainlink Data Feed</a></td><td><a href="https://basescan.org/address/0x07DA0E54543a844a80ABE69c8A12F22B3aA59f9D">0x07DA0E54543a844a80ABE69c8A12F22B3aA59f9D</a></td></tr><tr><td><a href="https://data.chain.link/feeds/base/base/usdc-usd">USDC/USD Chainlink Data Feed</a></td><td><a href="https://basescan.org/address/0x7e860098F58bBFC8648a4311b374B1D669a2bc6B">0x7e860098F58bBFC8648a4311b374B1D669a2bc6B</a></td></tr><tr><td><a href="https://data.chain.link/feeds/base/base/sol-usd">SOL/USD Chainlink Data Feed</a></td><td><a href="https://basescan.org/address/0x975043adBb80fc32276CbF9Bbcfd4A601a12462D">0x975043adBb80fc32276CbF9Bbcfd4A601a12462D</a></td></tr></tbody></table>

### Misc. <a href="#misc" id="misc"></a>

<table><thead><tr><th width="270">Contract</th><th>Base Address</th></tr></thead><tbody><tr><td><a href="https://app.safe.global/transactions/queue?safe=base:0x2cf82605402912C6a79078a9BBfcCf061CbfD507">Pinto Contract Multisig (PCM)</a></td><td><a href="https://basescan.org/address/0x2cf82605402912C6a79078a9BBfcCf061CbfD507">0x2cf82605402912C6a79078a9BBfcCf061CbfD507</a></td></tr><tr><td><a href="https://app.safe.global/transactions/queue?safe=base:0xA8d8BD1745bA40D8B673f690c26BeB9440372b8f">Pinto Immunefi Committee Multisig (PICM, historical)</a></td><td><a href="https://basescan.org/address/0xA8d8BD1745bA40D8B673f690c26BeB9440372b8f">0xA8d8BD1745bA40D8B673f690c26BeB9440372b8f</a></td></tr><tr><td>Pinto Development Budget Contract</td><td><a href="https://basescan.org/address/0xb0cdb715D8122bd976a30996866Ebe5e51bb18b0">0xb0cdb715D8122bd976a30996866Ebe5e51bb18b0</a></td></tr><tr><td><a href="https://pinto.exchange">Pinto Exchange</a></td><td>See <a href="https://pinto-exchange.gitbook.io/exchange/resources/contracts">Pinto Exchange Docs</a></td></tr><tr><td>Pipeline</td><td><a href="https://basescan.org/address/0xb1bE0001f5a373b69b1E132b420e6D9687155e80">0xb1bE0001f5a373b69b1E132b420e6D9687155e80</a></td></tr><tr><td>Pinto Price Contract</td><td><a href="https://basescan.org/address/0x27C6af4B2BA7b306514716a211b30de6dAB293A0">0x27C6af4B2BA7b306514716a211b30de6dAB293A0</a></td></tr><tr><td>Shipment Planner</td><td><a href="https://basescan.org/address/0x73924B07D9E087b5Cb331c305A65882101bC2fa2">0x73924B07D9E087b5Cb331c305A65882101bC2fa2</a></td></tr><tr><td>Junction (math and logic functions)</td><td><a href="https://basescan.org/address/0x5A5A5A799569A567FC5Bd5850aB46CA24762Cb89">0x5A5A5A799569A567FC5Bd5850aB46CA24762Cb89</a></td></tr><tr><td>Junction (balance checks for routed redemptions in the Pinto app)</td><td><a href="https://basescan.org/address/0x5A5A5AF07D8a389472AdC1E60aA71BAC89Fcff8b">0x5A5A5AF07D8a389472AdC1E60aA71BAC89Fcff8b</a></td></tr><tr><td>Unwrap and Send ETH Helper</td><td><a href="https://basescan.org/address/0xEEE0001Ba9488B70cf72E8FdFf43AEda68a4203d">0xEEE0001Ba9488B70cf72E8FdFf43AEda68a4203d</a></td></tr></tbody></table>
