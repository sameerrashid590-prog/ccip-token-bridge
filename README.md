# SAMX cross-chain token transfer in Remix

## What ran on testnet

The classroom project connected Ethereum Sepolia and Arbitrum Sepolia using Chainlink’s BurnMintERC20 and BurnMintTokenPool. The source side started with 10,000 SAMX and the destination with zero. In Remix we deployed the pools, granted mint and burn roles, registered each token’s pool, configured the remote chain and approved the source router to spend 500 SAMX. The forward transfer sent 500 SAMX from Ethereum Sepolia to Arbitrum Sepolia. The return transfer sent 100 SAMX from Arbitrum Sepolia to Ethereum Sepolia. Muhammad Sameer confirmed that he verified the transfers on testnet.

[Return transaction on Arbitrum Sepolia](https://sepolia.arbiscan.io/tx/0x1756607d6109dac9afb1e55bd2f01792ca19151fdbc85af86d12e904f27f96ab)

[Source transaction on Ethereum Sepolia](https://sepolia.etherscan.io/tx/0xd4707e240bc81254dcf715907fd2d6834b4ce43e51db60ebdc56a50f72a322bb)
