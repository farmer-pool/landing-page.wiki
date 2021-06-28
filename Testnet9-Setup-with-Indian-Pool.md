## Setup Time
* Prep and install: 10-15 mins
* Sync: 2-3 hrs
* Pool setup: 5 mins
* Plotting: 1 (k25) plots will take approx. 1-2 mins (you may plot as many as you want, remember there is no reward for these plots)
## Preparation
These instructions work on Linux/Unix. We are sure that they could be adapted for Windows but we haven’t tested them
* Install git

* Clone chia-blockchain 
```
git clone https://github.com/Chia-Network/chia-blockchain.git
```
* Get ownership & navigate to the blockchain folder, switch to the pools branch:
```
sudo chown $USER -R chia-blockchain/
cd chia-blockchain
git checkout pools.testnet9
export CHIA_ROOT="~/.chia/testnet9"
```
* Install Chia 
```
sh install.sh
```
* Start chia virtual environment
```
. ./activate
```
* Initialize configs: 
```
chia init
```
* Configure Chia to use testnet9
```
chia configure --testnet t
```
* Testnet config has a bug where it doesn't point to testnet9 sometimes. Open `~/.chia/testnet9/config/config.yaml` and make sure every line that starts with `selected_network` correctly points at testnet9

* Install Chia GUI
```
sh install-gui.sh
```
* Run GUI
```
cd chia-blockchain-gui
npm run electron &
```
## Running Chia with Pool
* Create a new Chia Key
* Sync your wallet and get mojos:
>     In order to join a pool, you need at least 1 mojo (0.000000000001 XCH) 
>     Go to http://chia-faucet.co m/ and get 1 free TXCH (takes a few minutes to receive once fully synced)
>     Let us know on discord we will send you a few mojos

* Wait till you are fully synced
* Go to plots sections and create a new plot, In the pool section enter our pool URL
```
https://testnet9.indianpool.org
```
   
* Verify the info and proceed with the creation of plots

## Checking points
The “Pools” tab should now say “Pooling” and if you have plots, you should see the graph and Total Points updating



## Post Setup
### How will you know everything is working?
You should see Points updating in a few minutes/hours depending upon the number of plots that you have. 

Leave us feedback in discord.

