# Data Proof on multi-chain
## Problem
As a user on other blockchain, we do not have a native way to know if a storage deal is active on Filecoin network.
## Solutions 
Scan deal from the browser 
By proposal id

```
 curl -X POST  -H "Content-Type: application/json"  --data '{
       "jsonrpc":"2.0",
       "method":"Filecoin.ClientGetDealInfo",
       "params":[
          {
            "/": "bafyreifo2pp5d4se44xu32p5ikm3qjzmfv7ihbmdsilz7j5wii7h7ne3gm"
          }       
       ],
       "id":7878
     }'      http://127.0.0.1:1234/rpc/v0


```
by deal id:

```

https://filfox.info/api/v1/deal/2783529

https://calibration-api.filscout.com/api/v1/storagedeal/58160
```
Post Proof to Polygon network
* Crawl deal ids to oracle chainlink
* Chainlink storage online proof post polygon network.e.g

```json
{

    "DealId": 58160,
    "dealCid": "bafyreifo2pp5d4se44xu32p5ikm3qjzmfv7ihbmdsilz7j5wii7h7ne3gm",
    "messageCid": "bafy2bzacebyuyuxr23e2n3njhtltcuc7sc73cuumzd2fww4mt4ivtzg2zn6um",
    "height": 455035,
    "pieceCid": "baga6ea4seaql3pcfitmlane3nbrlcitb4ffzdkkswy4e2tn4tf67muicdcueiki",
    "verifiedDeal": false,
    "storagePricePerEpoch": "976562 AttoFIL",
    "signature": "rWJeBFkmGZTAnIitvM6NiRpn8vqwlRAjr4PpMHmfL6Kb86qeXU99DtHWmjW8WyARAFn3mTUtB4+rlibfEUFlts4cAESxfHPiuOciVj0r0d8Y3te0axEZETGsJeLQPPkY",
    "signatureType": "bls",
    "createdAt": "2021-11-24 07:57:30",
    "pieceSizeFormat": "2.00 MiB",
    "satrtHeight": 466508,
    "endHeight": 1980929,
    "client": "t3u7pumush376xbytsgs5wabkhtadjzfydxxda2vzyasg7cimkcphswrq66j4dubbhwpnojqd3jie6ermpwvvq",
    "clientCollateralFormat": "0 AttoFIL",
    "provider": "t024557",
    "providerTag": "",
    "providerIsVerified": 0,
    "providerCollateralFormat": "0 AttoFIL",
    "status": 0

}


```
## Data Flow

Data source -Filecoin -> data aggregator-Filswan -> data provider - Filswan -> Chainlink Adapter - DATA DAO -> MCP DAO unlock fund based on Chainlink Adapter
### post to chainlink contract
* Batch submit
* Avoid duplicate uploads
## Deal Matching
scheduler to update status to trigger DAO signature for unlock event
* get deal_id by proposal_cid
* get deal_id from Chainlink filecoin adapter
    * if matches trigger DAO signature
        * match client_address
        * match deal_cid (proposal_cid)
    * else waiting for next check cycle


