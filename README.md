#  greecEbay - Web3 Decentralized Auctions

> A robust, fully decentralized auction platform built on the Ethereum blockchain. 

**[Live DApp (GitHub Pages)](https://andreasf2.github.io/greecEbay/)**
---

## Overview
**greecEbay** is a Web3 application that allows users to create, manage, and participate in decentralized auctions. It ensures trustless transactions, automated refunds, and secure fee management through a custom-built Solidity Smart Contract. 

## Key Features
* **Dynamic Bidding & Auto-Offset:** Bidders can seamlessly increase their bids. The contract automatically calculates previous pending refunds and offsets the difference dynamically in a single transaction, saving users significant Gas fees.
* **Robust Security:** Implements the *Pull-over-Push* pattern for all withdrawals and refunds, fully protecting the platform against **Re-entrancy attacks**.
* **Zero-Dependency UI Features:** Features a fully hand-coded **Dark/Light Mode** and **Bilingual Support (EN/GR)**, built entirely from scratch without relying on external localization or theming libraries.
* **Real-time Synchronization:** Listens directly to Blockchain Events (`BidPlaced`, `AuctionCreated`, etc.) for real-time UI updates, eliminating the need for inefficient polling methods.
* **Role-Based Access Control:** Integrated Admin Control Panel exclusively unlocked for the Contract Owner, allowing for fee withdrawals, contract pausing, and seller banning.

## Tech Stack
* **Frontend:** React.js, Web3.js, Bootstrap
* **Smart Contract:** Solidity (^0.8.0)
* **Network:** Ethereum Sepolia Testnet
* **Deployment:** GitHub Pages (Frontend)

---

## Architecture & Academic Context
*This DApp was developed with strict architectural constraints to demonstrate a deep, foundational understanding of React and Blockchain mechanics:*
* **Pure Class Components:** Built strictly **without React Hooks** (`useState`, `useEffect`) or modern bundlers (like Vite). The application relies entirely on classic React Class Components, showcasing advanced `this.setState` management and deep knowledge of standard component lifecycles.
* **State Management:** Built without Context API. The entire DApp state is managed centrally, demonstrating how complex data flows from the Blockchain to the UI using pure JavaScript.
* **Gas Optimization:** Avoids on-chain array iterations for historical data. Auction histories are reconstructed dynamically on the frontend via Ethereum Events.
