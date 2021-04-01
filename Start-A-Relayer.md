# Required Environment
- Ubuntu18.04
- Go 1.16.2
- GCC
- Platdot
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

# Run A Relayer 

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

A configuration file is needed to start the relayer, which contains information about the relayers. 

Here is a template of the configuration file for reference. 

Later I will explain some of the parameters that need to be configured and teach you how to configure these parameters.

1. 