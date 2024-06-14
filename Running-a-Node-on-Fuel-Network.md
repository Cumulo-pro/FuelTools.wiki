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










