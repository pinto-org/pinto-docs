# Depot

Complex interactions with Base-native protocols can be tedious, cumbersome and expensive. The Depot facilitates complex, gas-efficient interactions with other Base-native protocols in a single transaction. The Depot contains [Pipeline](https://evmpipeline.org).

Pipeline allows anyone to perform an arbitrary series of actions in the EVM in a single transaction by using [0xb1bE0001f5a373b69b1E132b420e6D9687155e80](https://basescan.org/address/0xb1bE0001f5a373b69b1E132b420e6D9687155e80) as a sandbox for execution.

The Depot functions below call Pipeline. Pinto rejects Depot calls during a protected operation. Nested Farm calls can use only the Ether available to them. Unspent Ether and Ether returned through Pipeline remain available to settle the originating call. Clipboard data cannot change the selector of a later call. [See PI-18](https://pinto.money/pi/18/).

* `pipe(...)`
* `multiPipe(...)`
* `advancedPipe(...)`
