## Step-by-step guide to setting up and running a local node on the Fuel blockchain

![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/7346df13-488d-4ffe-8db6-3bcedb9bfbe2)

## Table of Contents

1. [Hardware Requirements](#hardware-requirements)
2. [Node Installation](#node-installation)
   - [Prepare the Environment](#prepare-the-environment)
   - [Install Fuel Toolchain](#install-fuel-toolchain)
3. [Obtaining a Sepolia API Key (Ethereum Testnet)](#obtaining-a-sepolia-api-key-ethereum-testnet)
4. [Generate a New P2P Key](#generate-a-new-p2p-key)
5. [Chain Configuration](#chain-configuration)
6. [Start the Node](#start-the-node)
7. [Creating a Service with SystemD](#creating-a-service-with-systemd)

________________________________________________________________________________

Hardware requirements  
![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/9ef8be29-1606-4c8a-b264-e83c25dbee23)

## Node installation
### Prepare the environment

- Upgrade packages
```bash
sudo apt-get update && sudo apt-get upgrade –y
```
- Install wget and curl
```bash
sudo apt install wget curl
```
- Install rustup
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs/ | sh
```
![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/5209e6a3-c5f1-48ca-9273-4cac76b3d05b)

- Configure your current shell. You need to create the corresponding env file in HOME/.cargo
```bash
. "$HOME/.cargo/env"
```
- Check the version of rustup
```bash
rustup --version
```
![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/d9fb0d00-03b8-4745-a58b-3d66e2981ba6)

### Install Fuel toolchain
You can use the fuelup-init script provided by the team. This will install forc, forc-client, forc-fmt, forc-lsp, forc-wallet as well as fuel-core in the ~/.fuelup/bin folder.  

```bash
curl https://install.fuel.network | sh
```
![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/eb1b5078-4e1b-40f5-8697-883c32259912)

- To use fuelup use
```bash
source /home/(user)/.bashrc
```

![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/5bdb51e9-91af-4444-a72e-38abf1260643)

- Check the version of Fuel installed
```bash
fuelup --version
```

![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/8ef1b272-c16c-4160-a246-01e94daeb795)

The beta-5 network is the latest Fuel testnet. It includes public infrastructures such as [beta-5 ](https://faucet-beta-5.fuel.network/)[faucet Icon Link](https://faucet-beta-5.fuel.network/) and[beta-5 ](https://beta-5.fuel.network/playground/)[graphQL playgroundIcon](https://beta-5.fuel.network/playground/).  
To interact correctly with the beta-5 network it is necessary to use the latest toolchain which is installed by default.  
- Run the following command to verify the installation of the latest toolchain
```bash
fuelup show
```
![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/4a11be9c-b03b-4d90-9617-0f46537c72ca)

### Obtaining a Sepolia API key (Ethereum Testnet)
The next step is to obtain an API key from any RPC provider that supports the Sepolia network. Relayers will help to listen for events on the Ethereum network. Some examples of where to get this API key are [Infura](https://www.infura.io/) or [Alchemy](https://www.alchemy.com/).  
- Register on Alchemy to get your personalised Sepolia ETH RPC API keys: https://www.alchemy.com/  
![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/1fb5955d-3fc4-45aa-badf-ae88f6e4e769)

- Select the Free plan  
![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/131c9958-fee7-4ce9-b640-13e682cc107f)

- Click on the button “Create new app”  
![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/cd41c911-b17b-4c27-8f31-80a920d390ce)

![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/91c07df0-d4a6-4ccf-9ae4-a4ec7daf4624)

- Test the API by sending the first request    
![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/ca25b788-3ee4-4449-b44a-5d3a988b5407)

- Copy the CLI command and use it on your server  
```bash
curl https://eth-mainnet.g.alchemy.com/v2/AvlIDj-8eJlcz2NfOK1iMbR5iK1MnAtO -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"alchemy_getAssetTransfers","params":[{"fromBlock": "0x0","category": ["external","erc20","erc721"],"fromAddress": "0x994b342dd87fc825f66e51ffa3ef71ad818b6893"}],"id":0}'
```
![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/d695d357-4e92-4628-9497-348f40e1c69b)

Once the process is filanised you will have access to your dapp in the dashboar and to the generated API  
![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/a871be2f-44bd-4b7f-8b38-524acb3f9bc3)

ETH RPC API: The endpoints must look like this:
```bash
https://eth-sepolia.g.alchemy.com/v2/AvlIDj-8eJlcz2NfOK1iMbR5iK1MnAtO
{"message":"Method Not Allowed","logref":null,"path":null,"_embedded":{"errors":[{"message":"Method [GET] not allowed for URI [/v2/AvlIDj-8eJlcz2NfOK1iMbR5iK1MnAtO]. Allowed methods: [POST]","logref":null,"path":null,"_embedded":{},"_links":{}}]},"_links":{"self":{"href":"/v2/AvlIDj-8eJlcz2NfOK1iMbR5iK1MnAtO","templated":false,"profile":null,"deprecation":null,"title":null,"hreflang":null,"type":null,"name":null}}}
```

### Generate a new P2P key
- Run  
```bash
fuel-core-keygen new --key-type peering
```
![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/4a9c515c-1bb7-49a0-ae5e-f241dfceb343)

### Chain configuration
To run a local node with persistence, you must have a folder with the following chain configuration files  
- Create the folder and download the repository  

```bash
git clone https://github.com/FuelLabs/fuel-core chain-configuration
mkdir .fuel-sepolia-testnet 
cp -r chain-configuration/ignition/* ~/.fuel-sepolia-testnet/
```

### Start the node
```bash
fuel-core run \
--service-name=<TU NODO>-sepolia-testnet-node \
--keypair <P2P key> \
--relayer ETH RPC API \
--ip=0.0.0.0 --port=4000 --peering-port=30333 \
--db-path ~/.fuel-sepolia-testnet \
--snapshot ~/.fuel-sepolia-testnet \
--utxo-validation --poa-instant false --enable-p2p \
--reserved-nodes /dns4/p2p-testnet.fuel.network/tcp/30333/p2p/16Uiu2HAmDxoChB7AheKNvCVpD4PHJwuDGn8rifMBEHmEynGHvHrf \
--sync-header-batch-size 100 \
--enable-relayer \
--relayer-v2-listening-contracts=0x01855B78C1f8868DE70e84507ec735983bf262dA \
--relayer-da-deploy-height=5827607 \
--relayer-log-page-size=500 \
--sync-block-stream-buffer-size 30
```
![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/2274ade2-ffd8-49e9-a632-fe999135a359)

Congratulations, your Fuel node is up and running!  

### Creating a service with SystenD
SystemD facilitates automatic and reliable management of the Fuel node, improving operational stability and efficiency.

- Automation: SystemD allows you to automatically start the Fuel node at system start-up, ensuring that it is always up and running.
- Supervision: Monitors the status of the node and restarts the service if it fails, guaranteeing continuous and reliable operation.

- Create the service
```bash
sudo tee /etc/systemd/system/fueld.service > /dev/null << EOF
[Unit]
Description=Fuel Node Beta-5
After=network.target

[Service]
User=$USER
Type=simple
ExecStart=$(which fuel-core run) \
--service-name cumulofuel-sepolia-testnet \
--keypair <P2P key> \
--relayer https://eth-sepolia.g.alchemy.com/v2/<ETH RPC API> \
--ip=0.0.0.0 --port=5000 --peering-port=40444 \
--db-path $HOME/.fuel-sepolia-testnet \
--snapshot $HOME/.fuel-sepolia-testnet \
--utxo-validation --poa-instant false --enable-p2p \
--reserved-nodes /dns4/p2p-testnet.fuel.network/tcp/30333/p2p/16Uiu2HAmDxoChB7AheKNvCVpD4PHJwuDGn8rifMBEHmEynGHvHrf \
--sync-header-batch-size 100 \
--enable-relayer \
--relayer-v2-listening-contracts=0x01855B78C1f8868DE70e84507ec735983bf262dA \
--relayer-da-deploy-height=5827607 \
--relayer-log-page-size=500 \
--sync-block-stream-buffer-size 30

Restart=on-failure
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target 
EOF
```
Reloads the SystemD configuration, enables the Fuel node for automatic start, starts the service and displays its current status  
```bash
sudo systemctl daemon-reload
sudo systemctl enable fueld
sudo systemctl start fueld
sudo systemctl status fueld.service
```
![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/7cb19847-de29-4cf5-b5f6-62c83c5b6f38)

- To view the logs run  
```bash
sudo journalctl -u fueld -f -o cat
```

![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/76345472-cc95-4d2c-a00b-eca8084202eb)

