# Dex-for-Zenchain-
Core Features
1. Swap / Trade – Users can exchange tokens instantly.
2. Liquidity Pools – Users can add liquidity to earn fees.
3. Multi-chain support – Compatible with Ethereum, BSC, Polygon, Solana, etc.
4. Wallet Connect – Support MetaMask, WalletConnect, Ledger.
5. Charts & Analytics – Real-time price charts.
6. Token Info & Approval – Show token price, market cap, and allow approval for trading.
7. Cool UI/UX – Dark theme, smooth animations, mobile responsive.
8. Security Features – Smart contract audited, anti-reentrancy, multi-sig admin.
9. Gas Optimization – For faster, cheaper transactions.
10. Cross-chain Swaps – Optional but next-level feature using bridges.
Tech Stack
Layer	Tech
Frontend	React.js + TailwindCSS + Web3.js / Ethers.js
Backend	Node.js / Express (optional, mainly for analytics, not trading)
Smart Contracts	Solidity (Ethereum, BSC)
Database	MongoDB (for user analytics, optional)
Deployment	Vercel / Netlify (frontend), Hardhat / Remix (contracts)
Smart Contract Architecture
Swap Contract (ERC20-based)
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

interface IERC20 {
    function totalSupply() external view returns (uint);
    function balanceOf(address account) external view returns (uint);
    function transfer(address recipient, uint amount) external returns (bool);
    function allowance(address owner, address spender) external view returns (uint);
    function approve(address spender, uint amount) external returns (bool);
    function transferFrom(address sender, address recipient, uint amount) external returns (bool);
}

contract SimpleDEX {
    IERC20 public token1;
    IERC20 public token2;
    uint public reserve1;
    uint public reserve2;

    constructor(address _token1, address _token2){
        token1 = IERC20(_token1);
        token2 = IERC20(_token2);
    }

    function addLiquidity(uint amount1, uint amount2) public {
        token1.transferFrom(msg.sender, address(this), amount1);
        token2.transferFrom(msg.sender, address(this), amount2);
        reserve1 += amount1;
        reserve2 += amount2;
    }

    function swapToken1ForToken2(uint amount1In) public returns(uint amount2Out){
        require(token1.transferFrom(msg.sender, address(this), amount1In), "Transfer failed");
        uint amount1WithFee = amount1In * 997 / 1000;
        amount2Out = (amount1WithFee * reserve2) / (reserve1 + amount1WithFee);
        require(token2.transfer(msg.sender, amount2Out), "Transfer failed");
        reserve1 += amount1In;
        reserve2 -= amount2Out;
    }
}
Frontend UI Skeleton (React + Tailwind)
import React, { useState } from "react";
import { ethers } from "ethers";
import SimpleDEXABI from "./SimpleDEX.json";

const DEX = () => {
  const [amount, setAmount] = useState("");
  const [provider, setProvider] = useState(null);
  const [signer, setSigner] = useState(null);
  const [contract, setContract] = useState(null);

  const connectWallet = async () => {
    if(window.ethereum){
      const provider = new ethers.BrowserProvider(window.ethereum);
      const signer = await provider.getSigner();
      const contract = new ethers.Contract(
        "DEX_CONTRACT_ADDRESS",
        SimpleDEXABI,
        signer
      );
      setProvider(provider);
      setSigner(signer);
      setContract(contract);
    } else {
      alert("Install MetaMask");
    }
  };

  const swapToken = async () => {
    const tx = await contract.swapToken1ForToken2(ethers.parseUnits(amount, 18));
    await tx.wait();
    alert("Swap Successful!");
  };

  return (
    <div className="bg-gray-900 text-white min-h-screen flex flex-col items-center justify-center">
      <h1 className="text-4xl font-bold mb-8">🔥 CoolDEX 🔥</h1>
      <button className="bg-blue-600 px-4 py-2 rounded mb-4" onClick={connectWallet}>Connect Wallet</button>
      <input
        type="text"
        placeholder="Amount"
        className="p-2 rounded mb-4 text-black"
        value={amount}
        onChange={(e) => setAmount(e.target.value)}
      />
      <button className="bg-green-600 px-4 py-2 rounded" onClick={swapToken}>Swap</button>
    </div>
  );
};

export default DEX;
Analytics & Charts
Use TradingView widget or Chart.js for price charts.
Fetch token prices via Coingecko API or on-chain oracle (Chainlink).
Deployment
Compile & deploy smart contract using Hardhat:
npx hardhat compile
npx hardhat run scripts/deploy.js --network mainnet
Deploy React frontend to Vercel:
npm run build
vercel --prod
Dex – Full Project Structure:
CoolDEX/
│
├── contracts/
│   └── SimpleDEX.sol
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── index.jsx
│   │   ├── SimpleDEX.json
│   │   └── styles.css
│   ├── package.json
│   └── tailwind.config.js
│
├── hardhat.config.js
└── package.json
Smart Contract – contracts/SimpleDEX.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

interface IERC20 {
    function totalSupply() external view returns (uint);
    function balanceOf(address account) external view returns (uint);
    function transfer(address recipient, uint amount) external returns (bool);
    function allowance(address owner, address spender) external view returns (uint);
    function approve(address spender, uint amount) external returns (bool);
    function transferFrom(address sender, address recipient, uint amount) external returns (bool);
}

contract SimpleDEX {
    IERC20 public token1;
    IERC20 public token2;
    uint public reserve1;
    uint public reserve2;

    constructor(address _token1, address _token2){
        token1 = IERC20(_token1);
        token2 = IERC20(_token2);
    }

    function addLiquidity(uint amount1, uint amount2) public {
        token1.transferFrom(msg.sender, address(this), amount1);
        token2.transferFrom(msg.sender, address(this), amount2);
        reserve1 += amount1;
        reserve2 += amount2;
    }

    function swapToken1ForToken2(uint amount1In) public returns(uint amount2Out){
        require(token1.transferFrom(msg.sender, address(this), amount1In), "Transfer failed");
        uint amount1WithFee = amount1In * 997 / 1000;
        amount2Out = (amount1WithFee * reserve2) / (reserve1 + amount1WithFee);
        require(token2.transfer(msg.sender, amount2Out), "Transfer failed");
        reserve1 += amount1In;
        reserve2 -= amount2Out;
    }

    function swapToken2ForToken1(uint amount2In) public returns(uint amount1Out){
        require(token2.transferFrom(msg.sender, address(this), amount2In), "Transfer failed");
        uint amount2WithFee = amount2In * 997 / 1000;
        amount1Out = (amount2WithFee * reserve1) / (reserve2 + amount2WithFee);
        require(token1.transfer(msg.sender, amount1Out), "Transfer failed");
        reserve2 += amount2In;
        reserve1 -= amount1Out;
    }
}
Frontend – React + Tailwind 
frontend/src/App.jsx
import React, { useState } from "react";
import { ethers } from "ethers";
import SimpleDEXABI from "./SimpleDEX.json";
import './styles.css';

const DEX_CONTRACT_ADDRESS = "YOUR_DEPLOYED_CONTRACT_ADDRESS";

export default function App() {
  const [amount, setAmount] = useState("");
  const [provider, setProvider] = useState(null);
  const [signer, setSigner] = useState(null);
  const [contract, setContract] = useState(null);

  const connectWallet = async () => {
    if(window.ethereum){
      const provider = new ethers.BrowserProvider(window.ethereum);
      const signer = await provider.getSigner();
      const contract = new ethers.Contract(
        DEX_CONTRACT_ADDRESS,
        SimpleDEXABI,
        signer
      );
      setProvider(provider);
      setSigner(signer);
      setContract(contract);
      alert("Wallet Connected!");
    } else {
      alert("Install MetaMask");
    }
  };

  const swapToken = async () => {
    if(!contract) return alert("Connect wallet first");
    const tx = await contract.swapToken1ForToken2(ethers.parseUnits(amount, 18));
    await tx.wait();
    alert("Swap Successful!");
  };

  return (
    <div className="app">
      <h1 className="title">🔥 CoolDEX 🔥</h1>
      <button className="button" onClick={connectWallet}>Connect Wallet</button>
      <input 
        className="input" 
        type="text" 
        placeholder="Amount"
        value={amount}
        onChange={e => setAmount(e.target.value)}
      />
      <button className="button" onClick={swapToken}>Swap Token1 → Token2</button>
    </div>
  );
}
frontend/src/styles.css
body {
  margin: 0;
  font-family: 'Inter', sans-serif;
  background: linear-gradient(135deg, #1f1f1f, #0f0f0f);
  color: white;
}

.app {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 100vh;
  gap: 1rem;
}

.title {
  font-size: 3rem;
  font-weight: bold;
  text-shadow: 0 0 10px #00ffea;
}

.input {
  padding: 0.7rem;
  border-radius: 8px;
  border: none;
  width: 200px;
  text-align: center;
}

.button {
  background: #00ffea;
  color: black;
  padding: 0.7rem 1.5rem;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  font-weight: bold;
  transition: 0.3s;
}

.button:hover {
  transform: scale(1.05);
  box-shadow: 0 0 15px #00ffea;
}
frontend/package.json
{
  "name": "frontend",
  "version": "1.0.0",
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "ethers": "^6.0.0"
  },
  "scripts": {
    "start": "vite",
    "build": "vite build"
  }
}
Hardhat Setup – hardhat.config.js
require("@nomiclabs/hardhat-waffle");

module.exports = {
  solidity: "0.8.20",
  networks: {
    hardhat: {},
    bscTestnet: {
      url: "https://data-seed-prebsc-1-s1.binance.org:8545/",
      accounts: ["YOUR_PRIVATE_KEY"]
    }
  }
};
Deployment Script – scripts/deploy.js
async function main() {
  const [deployer] = await ethers.getSigners();
  console.log("Deploying contracts with account:", deployer.address);

  const SimpleDEX = await ethers.getContractFactory("SimpleDEX");
  const dex = await SimpleDEX.deploy("TOKEN1_ADDRESS", "TOKEN2_ADDRESS");

  console.log("DEX Contract deployed to:", dex.address);
}

main()
  .then(() => process.exit(0))
  .catch(error => {
    console.error(error);
    process.exit(1);
  });
  Next Steps
Replace TOKEN1_ADDRESS, TOKEN2_ADDRESS, and your wallet private key in the deployment script.
Run Hardhat to deploy on testnet:
npx hardhat run scripts/deploy.js --network bscTestnet
Replace DEX_CONTRACT_ADDRESS in App.jsx.
Run frontend:
cd frontend
npm install
npm run dev
Access your DEX at localhost:5173 or deploy to Vercel for live.
