## Step 1: Compile Contracts

```bash
# download contracts
git clone https://github.com/ChainSafe/chainbridge-solidity.git
cd chainbridge-solidity
# install node-modules
npm install @openzeppelin/contracts
# compile contracts
truffle compile
```

## Step 2: Deploy Contracts

```bash
# modify truffle-config.js
# add network alaya in networks
alaya: {
      host: "127.0.0.1",     // Localhost (default: none)
      port: 6789,            // Standard Alaya port (default: none)
      network_id: "*",       // Any network (default: none)
		  from: "",              // Deployer address
     },
```

```jsx
// new 2_chainbridge_migration.js in chainbridge-solidity/migrations/
// 2_chainbridge_migration.js
const Bridge = artifacts.require("Bridge");
const ERC20Handler = artifacts.require("ERC20Handler");
const ERC20 = artifacts.require("ERC20PresetMinterPauser");

module.exports = function(deployer) {
    deployer.deploy(Bridge, 222, [], 1, 0, 10)
    .then(() => Bridge.deployed())
    .then(() => deployer.deploy(ERC20Handler, Bridge.address, [], [], []));
    deployer.deploy(ERC20, "PDOT", "PDOT");
}
```

```bash
# migrate
alaya-truffle migrate --network alaya
```

# 