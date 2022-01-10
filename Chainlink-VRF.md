


# Mumbai Testnet

### Mumbai network info   
 
RPC URL: **https://matic-mumbai.chainstacklabs.com**      
Chain ID: **80001**

### Chainlink info on Mumbai Testnet    ([chainlink official doc reference](https://docs.chain.link/docs/vrf-contracts/#polygon-matic-mumbai-testnet))

|Item   |  Value |
|---|---|
| LINK Token  | 0x326C977E6efc84E512bB9C30f76E30c160eD06FB  |
| VRF Coordinator  | 0x8C7382F9D8f56b33781fE506E897a4F1e2d17255  |
| Key Hash  | 0x8C7382F9D8f56b33781fE506E897a4F1e2d17255  |
| Fee  | 0.0001  (100000000000000) LINK |	

our VRF consumer contract address: **0x8A61dEff846240ce57a36b0D83391260cD794db1**


## Before call

make sure there is at least 0.0001 link in the contract, you can check it at here:
https://mumbai.polygonscan.com/address/0x8A61dEff846240ce57a36b0D83391260cD794db1

please send some link tokens into the contract if there is not enough token. 

## Call steps (use script)

* get main branch of https://github.com/filswan/multi-chain-payment

* run command
`cd on-chain &&   
 yarn 
`

* create .env file based on .env.example

* prepare a wallet with native token

* in .env file, put private key of the wallet after `ownerPK=`,  so the content of .env file should look like `ownerPK=a4c1b8xxxxxxxxxxxxxxxxxxx`

* run `npx hardhat run scripts/vrf-run.js --network matictest`

**console will display following info**   
> Executing contracts with the account: 0xE41c53Eb9fce0AC9D204d4F361e28a8f28559D54    
> random number requestId is: 0xeaef423050ce7615f433ba982cb8daca8f64c1982b3ae4d689470481cd02297e   
> Waiting for generating random number......    
> random number is:108142719667366025572199776046651676281527649624926894172151677590036345769257   


**1081427196673660255721997760466516`76281527649624926894172151677590036345769257** is the random number.

## Comments

Generating a random number is a two steps process, after call function `getRandomNumber`, normally you need to wait for at least 3 blocks (20-60 seconds depends on different chain) to get the result.