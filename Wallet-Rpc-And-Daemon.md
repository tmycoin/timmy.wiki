### Wallet

For the use of a wallet api, the daemons must first work.

## Nodes

There are two nodes currently. They can be used.

    timmy-1.timmycoin.net
    timmy-2.timmycoin.net

### Creating new premise wallet 

The first wallet stores all the wallets. And it opens on api.

``` SH
./walletd --container-file=test --container-password=test --generate-container
```

##### Start Rpc Api

Opens rpc api for wallet creation, transfer, and other operations.

**NOT: If it works as follows, everyone can use it.**

``` SH
./walletd --container-file=test --container-password=test --daemon-address=timmy-1.timmycoin.net --daemon-port=1303
```

If you only want to use the app then you will need to add the user: password.

    --rpc-user=test 
    --rpc-password=test


If you want to open the api out, then you need to add bind-ip.

    --bind-address=0.0.0.0
    --bind-port=8070 


#### Curl Request Example

```
curl -s -u test:test -X POST http://127.0.0.1:8070/json_rpc -H 'Content-Type: application/json-rpc' -d '{"jsonrpc": "2.0", "id": "test", "method": "getAddresses", "params": { }}'
```