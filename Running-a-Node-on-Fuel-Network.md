## Step-by-step guide to setting up and running a local node on the Fuel blockchain

![image](https://github.com/Cumulo-pro/FuelTools/assets/2853158/7346df13-488d-4ffe-8db6-3bcedb9bfbe2)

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








