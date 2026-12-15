# SAMX cross-chain token transfer in Remix

## What ran on testnet

The classroom project connected Ethereum Sepolia and Arbitrum Sepolia using Chainlink’s BurnMintERC20 and BurnMintTokenPool. The source side started with 10,000 SAMX and the destination with zero. In Remix we deployed the pools, granted mint and burn roles, registered each token’s pool, configured the remote chain and approved the source router to spend 500 SAMX. The earlier session recorded a successful source-side ccipSend. Destination delivery is unverified in this record.

[Source transaction on Ethereum Sepolia](https://sepolia.etherscan.io/tx/0xd4707e240bc81254dcf715907fd2d6834b4ce43e51db60ebdc56a50f72a322bb)
