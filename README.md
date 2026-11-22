# Blockchain Workshop: PayETH

PayETH is a small workshop project that shows how a crypto payment works, using the familiar idea of a UPI payment. A Solidity contract forwards test ETH from one wallet to another, and a single HTML page lets you enter the amount in rupees and pay with MetaMask on the Sepolia testnet.

## Features

- Connect MetaMask and switch to Sepolia automatically
- See your wallet balance as an approximate rupee value
- Enter an address and an INR amount, then send the matching amount of test ETH
- Open the finished transaction on Etherscan
- Receive tab with your address and a copy button

## How it works

1. The page converts rupees to ETH with a fixed teaching rate (1 ETH = ₹166,000).
2. It calls `pay(to)` on the `PayETH` contract and sends the ETH with it.
3. The contract forwards the full amount to the receiver, saves a record and emits a `Paid` event.

| Contract function | Purpose |
|---|---|
| `pay(address to)` | Forward ETH to the receiver and record the payment |
| `getBalance(address user)` | Read a wallet's ETH balance |
| `getPaymentIds(address user)` | List the payment records of a wallet |
| `getPayment(uint256 id)` | Read one payment: sender, receiver, amount and time |

## Tech stack

- Solidity `^0.8.19`
- HTML, CSS and vanilla JavaScript
- [ethers.js](https://docs.ethers.org/v6/) 6.7.1 from a CDN
- MetaMask and the Ethereum Sepolia testnet

## Getting started

You need a browser with [MetaMask](https://metamask.io) and some Sepolia test ETH from a faucet.

```bash
git clone https://github.com/coderhormaz/blockchain-workshop.git
cd blockchain-workshop
npx serve frontend
```

Open the address shown in the terminal and choose **Connect MetaMask**.

### Use your own contract

1. Open `contracts/PayETH.sol` in [Remix](https://remix.ethereum.org), compile it and deploy it to Sepolia. It has no constructor arguments.
2. Copy the new address into `CONTRACT_ADDR` in `frontend/index.html`.

## Project structure

```text
contracts/PayETH.sol    payment contract
frontend/index.html     the whole web page
```

## Limitations

- For teaching only. The contract has not been audited, so use test ETH.
- The exchange rate is fixed in the code and is not a market price.
- The page does not show payment history, although the contract stores it.

## Possible improvements

- Show past payments with `getPaymentIds` and `getPayment`
- Read the ETH price from an oracle or price API
- Show the receiver's address as a QR code, like a UPI app
- Add contract tests with Hardhat or Foundry

## Author

Built by [Hormaz Daruwala](https://hormazdaruwala.com) ([@coderhormaz](https://github.com/coderhormaz)).
