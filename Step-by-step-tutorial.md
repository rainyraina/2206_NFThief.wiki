## Prerequisites
### 1. Linux VM with nodeJS and npm
The commands below are tested for Ubuntu 20.04
1. Node version 16 or above
      | Task | Command |
      | ---- | ------- |
      | To check version of node | `node -v` |
      | To install node | `sudo apt install nodejs` |
      | To upgrade node to latest version| 1. Remove current version <br> `sudo rm -rf /usr/local/bin/npm /usr/local/share/man/man1/node* ~/.npm`<br>`sudo rm -rf /usr/local/lib/node*`<br>`sudo rm -rf /usr/local/bin/node*`<br>`sudo rm -rf /usr/local/include/node*`<br>`sudo apt-get purge nodejs npm`<br>`sudo apt autoremove` <br><br>2. Download NodeJS version 16 or above from https://nodejs.org/en/download/<br><br>3. Install it <br>Do note to change the command according to the nodeJS version you have downloaded <br>`tar -xf node-v16.14.2-linux-x64.tar.xz`<br>`sudo mv node-v16.14.2-linux-x64/bin/* /usr/local/bin/`<br>`sudo mv node-v16.14.2-linux-x64/lib/node_modules/ /usr/local/lib/`|

2. Npm version 8.5.2 or above
      | Task | Command |
      | ---- | ------- |
      | To check version of npm | `npm -v` |
      | To install npm | `sudo apt install npm` |
      | To upgrade npm to latest version| `sudo npm install npm -g` |

### 2. Metamask account 
1. Install Metamask for the browser (e.g. Firefox) from [Metamask installation link](https://metamask.io/download/)
2. Click on the MetaMask extension and follow  [Metamask account creation tutorial](https://myterablock.medium.com/how-to-create-or-import-a-metamask-wallet-a551fc2f5a6b) to setup Metamask account
3. After setting up Metamask, ensure that it is connected to Rinkeby network
   <br><img src="https://user-images.githubusercontent.com/61367983/161021191-affff3c0-c99d-4748-bd20-9e5901adebe5.png" width="25%" height="25%">

4. Now you can request free Ethereum for Rinkeby network from [Faucets](https://faucets.chain.link/rinkeby)
5. Note down the Metamask private key. You will need it when editing the .env file.
   1. Click "Account details"
      <br><img src="https://user-images.githubusercontent.com/61367983/161025389-54a4cc94-0a3f-4fd2-9597-36e680af57ea.png" width="30%" height="30%">
   2. Next, click "Export Private Key". You will be prompted to key in your Metamask password. After keying in the password, you will see the private key.

### 3. Alchemy account
1. Browse to [Alchemy](https://dashboard.alchemyapi.io/) and create an account for it.
2. After logging into Alchemy, you will see the "+CREATE APP" button on your right, click it.
   <br>Fill in the details as shown below.
   * Name: _any value_
   * Description: _any value_
   * Environment: Staging
   * Chain: Ethereum
   * Network: Rinkeby
   <br><img src="https://user-images.githubusercontent.com/61367983/161026594-4770ccc9-ddf4-494c-bd64-34af84afac17.png" width="65%" height="65%">

3. You will see the app is created successfully. In this example the app created is called "test1". Click the "VIEW DETAILS" button.
   <br><img src="https://user-images.githubusercontent.com/61367983/161027455-61f7165d-a6a8-4fc3-ab2d-0b12d593b942.png" width="65%" height="65%"> 

4. Click the "VIEW KEY" button and you will see the HTTP URL for your app. Note down the HTTP URL as you will need it when editing the .env file.
<br><img src="https://user-images.githubusercontent.com/61367983/161028524-34402932-dddd-458d-a33f-328d418a6370.png" width="65%" height="65%"> 

### 4. Etherscan account
1. Browse to [Etherscan](https://etherscan.io/) and create an account for it
https://etherscan.io/myapikey
2. After logging into Etherscan, browse to [API Key](https://etherscan.io/myapikey) and create your API key by clicking "+Add" for "My API keys". You can give any name to this key.
   <br><img src="https://user-images.githubusercontent.com/61367983/161029511-e0b9a533-93e3-43b8-b31c-fb6b3e4bb635.png" width="40%" height="40%"> 
3. You will see the key is created successfully. Note down the API key token as you will need it when editing the .env file.
<br><img src="https://user-images.githubusercontent.com/61367983/161030292-6a58ffe2-b687-47f9-9a7f-bf184e9401f2.png" width="65%" height="65%"> 

### 5. Create account for NFT marketplaces
Create account for [Rarible](https://rinkeby.rarible.com/), [NFTrade](https://testnets.nftrade.com/), [Opensea](https://testnets.opensea.io/), and [LooksRare](https://rinkeby.looksrare.org/) with your Metamask.

### 6. Pinata account
Browse to [Pinata](https://app.pinata.cloud/) and create an account for it.

<br>

## Before running the project
### 1. Clone the project into the Linux VM
### 2. Change the value in uploadNFT/.env file
    API_URL="your HTTP URL for Alchemy app"
    PRIVATE_KEY="your Metamask private key"
    ETHERSCAN_API_KEY="your Etherscan API key token"
Leave the IPFS and MINT_NUM blank.
### 3. Install dependencies required for deploying smart contract
1. cd into uploadNFT folder
2. Install dependencies
   <br>`sudo apt-get install python3-bs4`
   <br>`sudo apt-get install python3-colorama`
   <br>`npm install dotenv --save`
   <br>`npm install @openzeppelin/contracts`
   <br><br>`npm install --save-dev hardhat`
   > Important note: <br><br> **Before running** `npm install --save-dev hardhat`, please **rename** the `hardhat.config.js` file in the uploadNFT folder to `hardhat.config.js.bak`. It is because the npm will skip the installation if detected the preconfigured hardhat.config.js exists. <br><br>**After running** the command successfully, you will see a new `hardhat.config.js` created. **Delete** this **new** `hardhat.config.js` and **rename** the `hardhat.config.js.bak` **back** to `hardhat.config.js` before continuing with the the rest of the steps.

   <br>`npm install @nomiclabs/hardhat-etherscan`
   <br>`npm install @nomiclabs/hardhat-waffle`

<br>

## Run the program
`python3 main.py`

Examples of OpenSea mainnet NFT collection to test with:
* cyberbrokers
* lilpudgys
* friendsies
* wonderpals

Examples of OpenSea testnet NFT collection to test with:
* lateral
* littlepenguin
* webbyfriend
* mywonderpals

<br>After uploading NFT with smart contract and verify that smart contract is deployed successfully, you verify whether the NFT is auto-uploaded to
* [Opensea](https://testnets.opensea.io/)
* [Rarible](https://rinkeby.rarible.com/)
* [NFTrade](https://testnets.nftrade.com/) 
* [LooksRare](https://rinkeby.looksrare.org/)
<br>

Here's the [demo](https://www.youtube.com/watch?v=2GaBBdnadeU&t=238s) on how to run the program and verify the smart contract on the 4 marketplaces mentioned.
