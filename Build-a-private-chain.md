## Compile
In the default consensus code, the consensus size (maxValidatorSize) is set to 21, which may not be convenient when validating locally. It is recommended to verify the size of the consensus and verify it (usually 5, the consensus size of 3 will result in 3*2/3+1=3).

The code directory is /consensus/dpos/dpos.go#L36
>`maxValidatorSize = 21 => 5`

Compile after the modification is complete
>`> make geth`

copy the geth file from build/bin to /usr/bin/ to run geth globally

>`sudo cp /var/www/html/go-ethereum-master/build/bin/geth /usr/bin/`
## Account preparation

When starting the chain, you need to pre-define the address of the creation consensus node in the creation of the world. These addresses must be real. Otherwise, you will not be able to block and cannot be elected. Therefore, some accounts need to be generated in advance. It can be generated according to the normal mode of Ethereum. Delete the geoth directory in datadir after the build is complete, and keep the keystore for dpos.

Suppose that this plan starts a chain of 5 nodes on one machine, and the planned node directory is data1-data5.

>`> geth --datadir ./data1 console
 personal.newAccount('vishnu')
"0xe1ecd0e48c0262ae407a8873a86d0899c9a2b9d8"
`

An account is required on each creation node. Delete the created Genesis block information after 5 accounts are executed.

>`> rm -rf ./data*/geth`

## Genesis block file preparation

Modify the validators in the configuration file dpos_test_genesis.json to your creation node address. 
E.g:


>`{
    "config": {
        "chainId": 9999,
        "eip155Block": 0,
        "eip158Block": 0,
        "byzantiumBlock":0,
        "dpos":{
            "validators":[
                "0xcb19c0d1387c1c19d9e6cfe2eca26754c4c146b0",
                "0xed3aa27da70ae06ef1374daa7576b14aa50de276",
                "0x83842619766ee0252a24123c3be30fd73be89c4c",
                "0x08fd22df0c03df11d79254409f36bc91405fc96a",
                "0xe1ecd0e48c0262ae407a8873a86d0899c9a2b9d8"
            ]
        }
    },
    "nonce": "0x0000000000000042",
    "difficulty": "0x020000",
    "mixHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "coinbase": "0x0000000000000000000000000000000000000000",
    "timestamp": "0x00",
    "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "extraData": "0x11bbe8db4e347b4e8c937c1c8370e4b5ed33adb3db69cbdb7a38e1e50b1b82fa",
    "gasLimit": "0x500000",
    "alloc": {}
}`

## Initialize the creation block
All creation nodes need to be executed, all nodes of the json of the Genesis block are consistent

>`> geth --datadir ./data1 init ./dpos_test_genesis.json`

## Start chain

 First node
>`> geth  --datadir ./data1  --ipcdisable --port 61910 --rpcport 8200  console`

for accessing remotely

>`>geth --datadir ./data1 --rpc --rpcaddr localhost --rpcport 8545 --rpcapi "web3,eth" --rpccorsdomain "https://localhost:8000"`

Other nodes, please change the port and storage directory on the same machine.
>`geth  --datadir ./data2  --ipcdisable --port 61911 --rpcport 8201 --bootnodes "enode://a54c54766ec1c36630f9fd43131e99ef6d46bbfe285c2d7e8fa0bea23852feb13b856bbaf404d16415aea1a12e6a1ecab8f45ce3a7cafa182f9cbc61469be03d@127.0.0.1:61910"   console`

Here to increase node discovery, add bootnode (modified to the address of your first boot node)

After all nodes are started, confirm that all nodes have a validator
>`> eth.validator`

Each node has nodes that can communicate

>`> admin.peers`

## **Mining**
The default miner address of the Ethereum dpos is also the 0th of the account. But the difference with Ethereum is that Ethereum uses coinbase as the miner's address, we use the validator as the miner's address, and the coinbase retains it as a reward only address. Need to modify please call
>`> miner.setValidator(eth.accounts[0])`

# Start mining

>`> personal.unlockAccount(eth.validator,'vishnu',0)
> miner.start(1)

INFO [06-27|16:47:35] Transaction pool price threshold updated price=18000000000
INFO [06-27|16:47:35] Starting mining operation 
null
> INFO [06-27|16:47:40] Come to new epoch                        prevEpoch=17708 nextEpoch=17709
INFO [06-27|16:47:40] Imported new chain segment               blocks=1 txs=0 mgas=0.000 elapsed=3.292ms mgasps=0.000 number=1 hash=1254ee…e19699
INFO [06-27|16:47:50] Imported new chain segment               blocks=1 txs=0 mgas=0.000 elapsed=1.737ms mgasps=0.000 number=2 hash=6be0bd…e82c4f
INFO [06-27|16:48:00] Imported new chain segment               blocks=1 txs=0 mgas=0.000 elapsed=1.336ms mgasps=0.000 number=3 hash=752902…89bfe6
INFO [06-27|16:48:10] Commit new mining work                   number=4 txs=0 uncles=0 elapsed=427.824µs
INFO [06-27|16:48:10]  mined potential block                  number=4 hash=6fd96a…423516
INFO [06-27|16:48:10] Successfully sealed new block            number=4 hash=6fd96a…423516
INFO [06-27|16:48:20] Imported new chain segment               blocks=1 txs=0 mgas=0.000 elapsed=1.319ms   mgasps=0.000 number=5 hash=9e57c6…3c7bca`