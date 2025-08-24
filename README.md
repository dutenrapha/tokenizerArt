# TokenizeArt - My NFT Project

## 📌 Contracts Deployed

  * **NFT (MyNFT)**
      * Name: `NOMAD42 NFT`
      * Symbol: `N42`
      * Standard: BEP-721
      * **Public Address:** `0x6109D64e203201b59f4fD778bc760087E4D09450` 
      * Network: BNB Smart Chain Testnet 
      * [View on BscScan Testnet](https://testnet.bscscan.com/address/0x6109d64e203201b59f4fd778bc760087e4d09450#readContract)

-----

## 🌐 Project Details

  * **Blockchain:** BNB Smart Chain Testnet
  * **Token Standard:** BEP-721, which is the standard for non-fungible tokens on the BNB Chain[cite: 54].
  * **Artist Name:** `rdutenke` 
  * **NFT Name:** `NOMAD42 NFT`
  * **Image Location:** The image is stored using distributed registry technology, specifically IPFS. The image includes the number 42, as required. [IPFS image](https://gateway.pinata.cloud/ipfs/bafybeibjgmr54wrdex4qcklxs3d67svbhal6kyz6jri4opqykedwngiykm)
  * **Public Address and Network:** The public address of the deployed contract and the network used are mentioned in this repository.

-----

## 🛠 How to Use

The contract allows the owner to mint new NFTs. The `mintNFT` function is used to create an NFT with a specific token URI pointing to its metadata. You can confirm ownership of the NFT using the `ownerOf` function, a standard feature of ERC721 contracts.

-----


## ⚙️ Development & Deployment

  * **Language:** The smart contract is written in Solidity.
  * **Tooling:** Remix IDE was used for development and deployment.
  * **Libraries:** The project uses OpenZeppelin contracts for a secure and standard implementation.

Deployment details can be found in the `deployment` folder. The code used to create the NFT is located in the `code` folder.

-----


🚀 This project demonstrates the process of creating and deploying a non-fungible token on the blockchain, fulfilling the mandatory requirements of the TokenizeArt exercise of 42 cursus.