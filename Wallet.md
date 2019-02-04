#### Wallet

##### Generate 

``` SH
./walletd 
  --container-file=test
  --container-password=test
  --generate-container
```

##### Start 

``` SH
./walletd 
  --container-file=test
  --container-password=test 
  --bind-address=0.0.0.0
  --bind-port=8070 
  --rpc-user=test
  --rpc-password=test 
  --daemon-address=127.0.0.1 
  --daemon-port=1303
```

#### Curl Request Example

```
curl -s -u test:test -X POST http://127.0.0.1:8070/json_rpc -H 'Content-Type: application/json-rpc' -d '{"jsonrpc": "2.0", "id": "test", "method": "getAddresses", "params": { }}'
```