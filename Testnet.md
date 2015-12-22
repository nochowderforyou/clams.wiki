CLAM has its own testnet.

Run the client with the `-testnet` flag to connect to it.

### Connecting to Testnet

Make a folder 'testnet' inside the folder that holds your regular CLAM wallet.
Make a file in there called 'clam.conf', as follows:

```
testnet=1
rpcuser=clamrpc
rpcpassword=<your password here>
addnode=54.247.189.77
```

Then run `clam-qt -conf=testnet/clam.conf` to have it use that `clam.conf` file.

### Testnet in a Box

If you want to create your own testnet chain from scratch, you'll need to proof-of-work mine the first 300 blocks. Testnet PoW blocks are worth 5000 CLAMs each, and have a time-to-maturity of just 10 blocks, as opposed to 500 on mainnet.

https://github.com/pooler/cpuminer is capable of mining CLAM PoW blocks on your CPU:

Build the miner, and run it like this:

    ./minerd --no-gbt --url http://127.0.0.1:35715 --user <user> --pass <pass> -a scrypt -D

where <user> and <pass> are your username and password from your clam.conf file.