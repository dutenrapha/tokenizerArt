# TokenizeArt

## 1. Introduction

The **TokenizeArt Project** is a Web3-related exercise focused on building a non-fungible token (NFT). This project is a partnership between 42 and BNB Chain. It is designed to be an educational experience that challenges participants to become proficient in programming languages and familiar with public blockchain technology. The project demonstrates the creation and distribution of a unique digital asset.

---

## 2. System Components

### 2.1 The NFT (Non-Fungible Token)

* **Representation:** The visual representation of the NFT is freely chosen by the participant, but it must include the number **42**.
* **Metadata:** The NFT's metadata must include the artist's name (which must be your login) and a work name that also contains **42**.
* **Storage:** The image must be stored using a distributed registry technology like IPFS.
* **Verification:** The project requires the ability to show the NFT in a wallet or marketplace. The owner of the NFT must also be verifiable, for example, by using the `ownerOf` function in Solidity.

### 2.2 The Smart Contract

* **Contract:** The core of the NFT is the `MyNFT.sol` smart contract, which adheres to the BEP-721 standard for the BNB Chain. It uses OpenZeppelin libraries for a robust implementation.
* **Functionality:** The contract allows the minting of a new NFT via the `mintNFT` function. The code used to create the token must be submitted in a `code` folder. The code should also be commented and use readable variable and function names.

### 2.3 Documentation

* **Purpose:** The project requires a `documentation` folder at the root of the repository.
* **Content:** This documentation must explain how the project works and what is needed to use the NFT. It should be clear and explicit.
* **Optional:** A demonstration video is possible but not required, and a simple link will suffice.

---

## 3. Workflow

1.  **Image and Metadata Creation:** The first step is to create the NFT image with the number 42 and the corresponding metadata.
2.  **Code Development:** Write the smart contract in a language compatible with your chosen blockchain platform. The code must be placed in a `code` folder.
3.  **Deployment:** Deploy the smart contract to a test chain like the BSC Testnet. Files necessary for deployment must be in a dedicated folder.
4.  **Minting:** Mint the NFT using the appropriate tools. Files for minting must also be in their own folder.
5.  **Submission:** The project must be submitted in a Git repository. The public address of the minted NFT and the network used must be mentioned in the repository.

---

## 4. Security Notes

* **No Real Money:** This project is for educational purposes. You are never asked to use real money or your own coins.
* **Test Chain:** The use of a test chain, such as the BSC Testnet, is mandatory to avoid this problem.
* **API Keys/Passwords:** It is forbidden to store API keys or passwords in clear text within the files.

---

## 5. Conclusion

The **TokenizeArt Project** provides a comprehensive look into the process of creating a non-fungible token on the blockchain. It covers several key aspects of Web3 development, including smart contract creation, metadata handling, and decentralized storage. By completing this project, participants will develop valuable skills and knowledge in this innovative field.