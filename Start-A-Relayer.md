## Step 1: Install Platdot Binary

Github Repository: https://github.com/RJman-self/Platdot

## Step 2: Set Config

```json
{
  "chains": [
    {
      "name": "alaya",
      "type": "ethereum",
      "id": "1",
      "endpoint": "http://localhost:6789",
      "from": "atp1hfhgzgluf9qneuguyw36jrnnsexn388d2lu6xr",
      "opts": {
        "bridge": "atp1ed4mz9wawr7dnnznjx4uuu4uwdquc0wwn9uu96",
        "erc20Handler": "atp13kpqglnd5xl699smjulk64v048ku7d50c8jt5p",
        "http": "true",
        "prefix": "atp",
        "networkId": "201030"
      }
    },
    {
      "name": "polkadot",
      "type": "substrate",
      "id": "2",
      "endpoint": "ws://127.0.0.1:9944",
      "from": "12pkkkKCovEzByPTjjK1qtKwPi1Pto1AX519UxTU4FJx6iGJ",
      "latestBlock": "true",
      "opts": {
        "MultiSignAddress": "0x83b0e4664507e7072dd2b30e9c5f68a708979e741a965048fb1ccbc61bd331f5",
        "TotalRelayer": "3",
        "CurrentRelayerNumber": "2",
        "MultiSignThreshold": "2",
        "OtherRelayer1": "0x0a19674301c56a1721feb98dbe93cfab911a8c1bed127f598ef93b374bcc6e71",
        "OtherRelayer2": "0x923eeef27b93315c97e63e0c1284b7433ffbc413a58da0626a63955a48586075",
        "ResourceId": "0x0000000000000000000000000000000000000000000000000000000000000000",
        "MaxWeight": "22698000000",
        "DestId": "1"
      }
    }
  ]
}
```

### 1. Set Chain

```json
"name": "Chain name",
"type": "Chain type(substrate/eth)",
"id": "Chain ID set by the contract",
"endpoint": "http/ws url",
// alaya
"networkId": "Alaya chain id",
// polka
"DestId": "Equivalent to the id of another chain",
```

### 2. Set alaya address

```json
"from": "sender",
"bridge": "Bridge contract address",
"erc20Handler": "Erc20Handler contract address",
"prefix": "chain address prefix",
```

### 3. Set polka address

![https://cdn.jsdelivr.net/gh/hacpy/PictureBed@master/Platdot/1616484525837-1616484525833.png](https://cdn.jsdelivr.net/gh/hacpy/PictureBed@master/Platdot/1616484525837-1616484525833.png)

```json
"from": "your polka address",
"MultiSignAddress": "Multisig address public key",
"MultiSignThreshold": "Only when reach the threshold, transactions can be executed",
"TotalRelayer": "Sign the address with the number of people, there is 3",
"CurrentRelayerNumber": "You sign in the order，your order is 2 in the image above",
"OtherRelayer1": "The public key of address `5FHneW...M694ty`",
"OtherRelayer2": "The public key of address `5Grwva...GKutQY`",
"ResourceId": "Resource Id set by the contract",
"MaxWeight": "Just remain the same",
```

- [Get Polka Public Key From Address](https://polkadot.subscan.io/tools/ss58_transform?)

## Step 3: Import Account From Private Key

```bash
# import eth account
platdot accounts import --privateKey "your-alaya-private-key" --secp256k1
# import substrate account 
platdot accounts import --privateKey "your-polka-private-key" --sr25519
```

## Step 4: Run Relayer

```bash
platdot --config config.json --latest
```