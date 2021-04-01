# Required Environment
- Go
- GCC
- Platdot
- A deployed smart [contract](https://github.com/RJman-self/Platdot-solidity) in EVM
# Prepare Environment
## Install Go:

1.Go download
```shell
wget https://golang.org/dl/go1.16.2.linux-amd64.tar.gz
```

2.Extract the archive you downloaded into /usr/local, creating a Go tree in /usr/local/go.
Important: This step will remove a previous installation at /usr/local/go, if any, prior to extracting. Please back up any data before proceeding.

For example, run the following as root or through sudo:
```shell
sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf go1.16.2.linux-amd64.tar.gz
```

3.Add /usr/local/go/bin to the PATH environment variable.
You can do this by adding the following line to your $HOME/.profile or /etc/profile or ```~/.bashrc``` (for a system-wide installation):
```shell
export PATH=$PATH:/usr/local/go/bin
```
**Note:** Changes made to a profile file may not apply until the next time you log into your computer. To apply the changes immediately, just run the shell commands directly or execute them from the profile using a command such as ```source ~/.bashrc```.

4.Verify that you've installed Go by opening a command prompt and typing the following command.
```shell
go version
```

5.Confirm that the command prints the installed version of Go.

## Install GCC

1.Start by updating the packages list:
```shell
sudo apt update
```

2.Install the build-essential package by typing:
```shell
sudo apt install build-essential
```
The command installs a bunch of new packages including gcc, g++ and make.

3.To validate that the GCC compiler is successfully installed, use the `gcc --version` command which prints the GCC version:
```shell
gcc --version
```

4.Confirm that the command prints the version of GCC.

That’s it. GCC and Make are now installed on your system, and you can start using it.
## Install Platdot From Source

1.Download platdot source code:

If you don't have a git command, you can install it by command `sudo apt install git`.

Then get source code by git:
```shell
git clone https://github.com/RJman-self/Platdot
```

2.Compile platdot

Execute the following command, you will enter platdot directory and compile platdot：
```shell
cd Platdot && make build
```
Then you can find the platdot executable file in this directory `./build/`.

3.To validate that the platdot is successfully built.
```shell
./build/platdot --version
```

4.Confirm that the command prints the version of platdot.

# Ready To Run A Relayer

**Note:** Before running the relayer, you need a multi-signature account, and you are one of the multi-signature accounts.
## Create Multi-signature Account
1.Add Multisig
![Add Multisig](https://cdn.jsdelivr.net/gh/hacpy/PictureBed@master/Platdot/1617253951015-1617253951012.png)

2.Add your account to multisig account

To create a multi-signature account, you need to select multiple signers and set a signature threshold. The transaction will only be executed when the number of signatures in a transaction reaches the threshold.

![Add your account to multisig account](https://cdn.jsdelivr.net/gh/hacpy/PictureBed@master/Platdot/1617254071745-1617254071742.png)

3.Create multisig account successful

If you successfully create a multi-signature account, you will see a situation similar to the picture below:
![Create multisig account successful](https://cdn.jsdelivr.net/gh/hacpy/PictureBed@master/Platdot/1617254470399-1617254470390.png)

## Setup Configuration File

A configuration file is needed to start the relayer, which contains information about your account and other relayers. 

Here is a template of the configuration file for reference: [config.json](https://github.com/RJman-self/Platdot/blob/master/config.json)

Later I will explain some of the parameters that need to be configured and teach you how to configure these parameters.

### Set your account

Enter your account address in the `from` field.

Enter your alaya account address:
```json
"name": "alaya",
...
"from": "your-alaya-account-address"
```

Enter your kusama account address:
```json
"name": "kuama",
...
"from": "your-kusama-account-address"
```

### Set relayers' information

**Note:** The addresses you want to set next are all public keys.

Here is a polka address conversion tool that can help you a lot: [Polka Address Conversion](https://polkadot.subscan.io/tools/ss58_transform)

Now we use the multi-signature address created above to illustrate the parameters we need to set, and assume that your account name is Bob.

Then first we open the multi-address details page：

Enter [polkadot app](https://polkadot.js.org/apps/#/accounts) and click the name of multisig account:

![Open multisig account detail](https://cdn.jsdelivr.net/gh/hacpy/PictureBed@master/Platdot/1617257673522-1617257673520.png)

You will see an interface similar to the figure below appear on the right side of the browser：

![Multisig account details](https://cdn.jsdelivr.net/gh/hacpy/PictureBed@master/Platdot/1617257781015-1617257781011.png)

Finally, we start to set up relayers information:

The multi-signature address is the address at the top of the picture above, and then you need to convert it into a public key and fill in the field `MultiSignAddress`：
```json
"name": "kusama",
...
"MultiSignAddress": "multisig-address-public-key",
```

`TotalRelayer` and `MultiSignThreshold` are in the threshold box of the above figure. For example, the above figure is 3/5, then TotalRelayer is 5 and MultiSignThreshold is 3.`CurrentRelayerNumber` is your order in the multi-signature account, as shown above, if you are Bob, then your `CurrentRelayerNumber` is 2.
```json
"name": "kusama",
...
"TotalRelayer": "5",
"CurrentRelayerNumber": "2",
"MultiSignThreshold": "3",
```

`OtherRelayer` is the address of several other people in the multi-signature account, and you also need to convert their addresses into public keys.

```json
"name": "kusama",
...
"OtherRelayer1": "DAVE-address-public-key",
"OtherRelayer2": "CHARLIE-address-public-key",
"OtherRelayer3": "ALICE-address-public-key",
"OtherRelayer4": "EVE-address-public-key",
```

**Note:** OtherRelayers need to be filled in the order of the above figure. For example, Otherrelayer1 is DAVE, and OtherRelayer2 is CHARLIE, OtherRelayer3 is ALICE, OtherRelayer4 is EVE.

At this point, your Relayer configuration file has been configured and can be used normally, then continue to the next step.

## Import your private key

1.Import your alaya private key

```shell
./build/platdot accounts import --privateKey "your-private-key" --secp256k1
```

2.Import your kusama private key 

```shell
./build/platdot accounts import --privateKey "your-private-key" --sr25519
```

# Run A Relyer
```shell
./build/platdot --config config.json --latest
```