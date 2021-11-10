Welcome to the payment-bridge wiki!

# About Payment Gateway
Filecoin as a storage solution leading in decentralized storage market is used by lots of famous blockchain
projects.e.g. Near,Polygon.it is also used by projects in NFT, deep learning. However, Filecoin blockchain
currently only support Fil as the payment token while lots of storage solutions like nft.storage, web3.storage
provide free storage base on verified deals, but there is no free meal in the long run. We need a decentralized
payment solutions for Filecoin projects.

Our solution is building on a Defi based multi-chain solutions to converting major cryptocurrencies to filecoin payment.
With the defi base pricing it can fast react to the price changes from dex and make the payment smoothly and
lowest Trading slippage.

## Value

With our defi payment solution, it can help the ecosystem projects easily integrated multi-coin payment to their system.
Projects can use metamask pay eth, USDC, matic or other token for their storage cost. If the project cannot implemented
properly, it will delay the process of lots of ecosystem projects integrated with other blockchain.

The risks of make executing on this project difficult are:

* Smart contracts. There are so many token in the world, we need to create lots of smart contracts, they all needed to
  be audited for preventing fatal bugs
* User adaption. After implementation there are huge effort needed for marketing and user training.

## Deliverables

A typical payment scenario is as following:

* User query the price of a file storage on Filecoin
* He sent his token to swan-payment gateway for the target file
* FIle is paid and backup to the storage network
* if backup failed the payment will be refund, he can also claim refund if the storage is not qualified.

The delivered product contains the following component:

* A GUI for user testing uploading file
* A smart contract for user query and make payment, first version is EVM contract
* DAO holders maintain the wrapped token hub and in charge of the claim issue

## Development Roadmap

### Milestone 1 Project setup with scope and architecture

* define the goals and scope of the project
* define the acceptance criteria
* define the user scenario
* define the components and specs
* document the design and workflow

### Milestone 2 Meta mask based token payment

* user pay to a smart contract for a file in metamask
* The price is defined in Defi Module

### Milestone 3 Payment frontend UI/Backend

* User can connect to his metamask wallet from UI
* He can choose a file to pay for backup to filecoin network
* His fund is locked until the storage is online, then it will be released to the client

### Milestone 4 SDKs for project integration

* Devs can use golang sdk for making payment
* JS will be in Phase 2, since we believe this will be a multi phases project

### Milestone 5 Payment DAO for the token fund maintenance

* Define root key holders
* Init members sign keys
* define the policy of adding and remove member from the board

### Milestone 6. Release document and marketing

* Testing in alpha group
* Document creation
* Workshop and marketing
