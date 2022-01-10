


# Mumbai Testnet

contract address: 0x8A61dEff846240ce57a36b0D83391260cD794db1
fee: 0.0001 link token per call


## Before call

make sure there is at least 0.0001 link in the contract, you can check it at here:
https://mumbai.polygonscan.com/address/0xea3e5c22bf9a177f1deda90c780fec64808e70cd

if there is no chainlink, please send some link token into the contract. 

## Call steps (use script)

* get main branch of https://github.com/filswan/multi-chain-payment

* run command
`cd on-chain &&   
 yarn 
`

* create .env file based on .env.example

* prepare a wallet with native token

* in .env file, put private key of the wallet after `ownerPK=`,  so the content of .env file should look like `ownerPK=a4c1b8xxxxxxxxxxxxxxxxxxx`

* then run `npx hardhat run scripts/vrf-run.js --network matictest`

**console will display following info**   
> Executing contracts with the account: 0xE41c53Eb9fce0AC9D204d4F361e28a8f28559D54    
> random number requestId is: 0xeaef423050ce7615f433ba982cb8daca8f64c1982b3ae4d689470481cd02297e   
> Waiting for generating random number......    
> random number is:108142719667366025572199776046651676281527649624926894172151677590036345769257   


**1081427196673660255721997760466516`76281527649624926894172151677590036345769257** is the random number.

## Comments

Generating a random number is a two steps process, after call function `getRandomNumber`, normally you need to wait for at least 3 blocks (20-60 seconds depends on different chain) to get the result.