# Data Proof on multi-chain
## Problem
As a user on other blockchain, we do have a native way to know if a storage deal is active on Filecoin network.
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
Crawl deal ids to oracle chainlink
Chainlink storage online proof post polygon network