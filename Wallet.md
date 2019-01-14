#### Wallet

##### Generate 

``` SH
./walletd 
  --container-file=/home/wallets 
  --container-password=pass
  --generate-container
```

##### Start 

./walletd 
  --container-file=/home/wallets 
  --container-password=pass 
  --bind-address=0.0.0.0
  --bind-port=8070 
  --rpc-user=timmy 
  --rpc-password=gelkocum 
  --daemon-address=127.0.0.1 
  --daemon-port=1303