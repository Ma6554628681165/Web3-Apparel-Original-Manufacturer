FashionChain: Web3 Cross-Border Apparel Platform 
FashionChain：Web3跨境服装电商平台
 
FashionChain Interface Demo
Leveraging Web3, we deliver cost-effective apparel sourced directly from Chinese manufacturers to households worldwide
依托Web3技术，我们将中国制造商直供的高性价比服装送达全球家庭 
 
Project Overview
 
项目简介
 
FashionChain is a cross-border apparel e-commerce platform built on Web3 technology. It aims to solve three core pain points in traditional cross-border apparel transactions—trust barriers, payment delays, and lack of traceability—through blockchain. The platform connects directly with high-quality Chinese apparel manufacturers, eliminates intermediate links, and provides cost-effective apparel to global users. Meanwhile, it realizes "transparent transactions, verifiable traceability, and efficient payments" via smart contracts, IPFS, and logistics API on-chain integration.
 
FashionChain 是基于Web3技术构建的跨境服装电商平台，旨在通过区块链解决传统跨境服装交易中的信任壁垒、支付延迟、溯源缺失三大痛点。平台直接对接中国优质服装制造商，去除中间环节，为全球用户提供高性价比服装，同时通过智能合约、IPFS、物流API上链，实现“交易透明化、溯源可查化、支付高效化”。
 
Core Advantages
 
核心优势
 
Advantage Category Technical Implementation User Value 
低成本跨境交易 Supports stablecoin payments (e.g., USDT) and automatic settlement via smart contracts Avoids exchange rate fluctuations; shortens payment settlement time from 3-7 days to minutes 
全链路溯源 Garment material origin, production factory, and quality inspection reports are on-chain via IPFS Users can scan to view the full lifecycle of products and eliminate counterfeits 
透明化协作 Order status (Created/Paid/Shipped/Completed) is stored on-chain Merchants and users sync order progress in real time, reducing communication costs 
低门槛参与 Simplified Web3 operation process; compatible with mainstream wallets like MetaMask Users without blockchain experience can complete purchases easily 
 
Tech Stack
 
技术栈
 
1. Blockchain Layer
 
1. 区块链层
 
- Public Chain: Ethereum (Sepolia Testnet) / Polygon (Mainnet, low-cost deployment)
公链：以太坊（测试网Sepolia）/ Polygon（主网，低成本部署）
- Smart Contract: Solidity 0.8.20, OpenZeppelin Security Library
智能合约：Solidity 0.8.20，OpenZeppelin安全库
- Wallet Integration: MetaMask (user identity authentication, transaction signing)
钱包集成：MetaMask（用户身份认证、交易签名）
- Development Tool: Hardhat (contract compilation, deployment, testing)
开发工具：Hardhat（合约编译、部署、测试）
 
2. Storage Layer
 
2. 存储层
 
- IPFS: Pinata (stores garment quality reports, high-resolution product images)
IPFS服务：Pinata（存储服装质检报告、商品高清图）
- Off-Chain Data: Node.js Backend (temporary logistics API data storage, user order caching)
链下数据：Node.js后端（物流API数据暂存、用户订单缓存）
 
3. Application Layer
 
3. 应用层
 
- Frontend: Vue3 + Ethers.js (UI interaction, blockchain data query)
前端：Vue3 + Ethers.js（页面交互、区块链数据查询）
- Logistics Integration: 17Track API (global logistics status query and on-chain sync)
物流对接：17Track API（全球物流状态查询与上链同步）
- Payment Support: USDT (ERC20) Stablecoin (no exchange rate risk for cross-border payments)
支付支持：USDT（ERC20）稳定币（跨境支付无汇率风险）
 
Core Feature Demo
 
核心功能演示
 
1. Merchant Operation Flow
 
1. 商家操作流程
 
1. Product On-Chain: Upload garment quality reports via IPFS, call the smart contract function  addFashionItem  to put material origin and production factory info on-chain, and generate a unique product ID.
商品上链：通过IPFS上传服装质检报告，调用智能合约 addFashionItem 函数，将面料产地、生产工厂等信息上链，生成唯一商品ID。
2. Order Management: View orders created by users; after binding a logistics tracking number, the system automatically queries logistics status and syncs it to the blockchain (calls  markOrderShipped  function).
订单管理：查看用户创建的订单，绑定物流单号后，系统自动查询物流状态并同步至区块链（调用 markOrderShipped 函数）。
3. Revenue Settlement: After user payment, the smart contract automatically deducts a 2% platform fee, and the remaining amount is transferred to the merchant’s wallet in real time (no manual reconciliation required).
收益结算：用户支付后，智能合约自动扣除2%平台手续费，剩余金额实时转入商家钱包（无需人工对账）。
 
2. User Operation Flow
 
2. 用户操作流程
 
1. Product Traceability: Enter the product ID to view on-chain material origin and production factory info; click the IPFS link to check the quality inspection report.
商品溯源：输入商品ID，查看上链的面料产地、生产工厂信息，点击IPFS链接查看质检报告。
2. Order & Payment: Select a product to create an order (calls  createOrder  function), authorize USDT payment via MetaMask, and the order status updates to "Paid" after the transaction is on-chain.
下单支付：选择商品创建订单（调用 createOrder 函数），通过MetaMask授权USDT支付，交易上链后订单状态更新为“已支付”。
3. Order Tracking: Check the on-chain order status (Paid/Shipped/Completed) in real time; logistics info is synced with 17Track data.
订单跟踪：实时查看区块链上的订单状态（已支付/已发货/已完成），物流信息与17Track数据同步。
 
Quick Start
 
快速开始
 
Environment Requirements
 
环境要求
 
- Node.js: v16.0+（推荐v18.0，下载地址）
- npm: v8.0+（Node.js自带，可通过 npm -v 查看版本）
- Browser: Chrome/Firefox（需安装MetaMask插件）
 
Prerequisites
 
前置准备
 
1. Install the MetaMask wallet, switch to the Sepolia Testnet, and obtain test ETH (via Sepolia Faucet).
安装MetaMask钱包，切换至Sepolia测试网，领取测试ETH（通过Sepolia水龙头）。
2. Register a Pinata account and create an API Key (enable  pinFileToIPFS  permission).
注册Pinata账号，创建API Key（勾选 pinFileToIPFS 权限）。
3. Register a 17Track developer account and get a logistics API Key.
注册17Track开发者账号，获取物流API Key。
 
Deployment Steps
 
部署步骤
 
1. Clone the Repository
克隆项目代码
bash
  
git clone https://github.com/your-username/fashion-chain.git
cd fashion-chain
 
2. Deploy Smart Contracts
部署智能合约
bash
  
# Navigate to the contract directory
# 进入合约目录
cd contracts
# Install dependencies
# 安装依赖
npm install
# Configure Hardhat (update private key and Infura URL in hardhat.config.js)
# 配置Hardhat（修改hardhat.config.js中的私钥和Infura URL）
# Deploy contracts to Sepolia Testnet
# 部署合约至Sepolia测试网
npx hardhat run scripts/deploy.js --network sepolia
 
 
After successful deployment, record the smart contract address ( CONTRACT_ADDRESS ).
部署成功后，记录智能合约地址（ CONTRACT_ADDRESS ）。
3. Start Backend Service
启动后端服务
bash
  
# Navigate to the backend directory
# 进入后端目录
cd ../backend
# Install dependencies
# 安装依赖
npm install
# Configure .env file (fill in 17Track API Key and CONTRACT_ADDRESS)
# 配置.env文件（填写17Track API Key、CONTRACT_ADDRESS）
# Start the service
# 启动服务
node server.js
 
 
After the service starts, visit  http://localhost:3000  to confirm it’s running.
服务启动后，访问 http://localhost:3000 确认正常运行。
4. Start Frontend Project
启动前端项目
bash
  
# Navigate to the frontend directory
# 进入前端目录
cd ../frontend
# Install dependencies
# 安装依赖
npm install
# Configure contract address (update src/utils/contractConfig.js)
# 配置合约地址（修改src/utils/contractConfig.js）
# Start the project
# 启动项目
npm run dev
 
 
Visit  http://localhost:5173  and connect MetaMask to use the platform.
访问 http://localhost:5173 ，连接MetaMask即可使用。
 
Core Smart Contract Code
 
智能合约核心代码
 
The core contract  FashionCrossBorder.sol  implements product on-chain, order management, and payment settlement. Key functions include:
核心合约 FashionCrossBorder.sol 实现了商品上链、订单管理、支付结算功能，关键函数如下：
 
-  addFashionItem : Merchants add garment info and put it on-chain
 addFashionItem ：商家添加服装信息并上链
-  createOrder : Users create cross-border orders
 createOrder ：用户创建跨境订单
-  payOrder : Users pay for orders via stablecoins
 payOrder ：用户通过稳定币支付订单
-  getItemTrace : Users query product traceability info
 getItemTrace ：用户查询商品溯源信息
-  markOrderShipped : Sync logistics status to the blockchain
 markOrderShipped ：同步物流状态至区块链
 
The complete contract code is available in  contracts/FashionCrossBorder.sol .
完整合约代码见 contracts/FashionCrossBorder.sol 。
 
Project Roadmap
 
项目规划
 
Phase Time Goal 
V1.0 2025Q4 Complete testnet feature development; support USDT payment and basic traceability 
  完成测试网功能开发，支持USDT支付、基础溯源 
V2.0 2026Q1 Deploy to Polygon Mainnet; add platform token (points system) 
  部署至Polygon主网，新增平台通证（积分体系） 
V3.0 2026Q2 Add multi-language support; expand to Southeast Asia and European/American markets 
  接入多语言支持，拓展东南亚、欧美市场 
 
Contribution Guidelines
 
贡献指南
 
1. Fork this repository and create a personal branch ( git checkout -b feature/your-feature ).
Fork本仓库，创建个人分支（ git checkout -b feature/your-feature ）。
2. Commit your code changes ( git commit -m "Add xxx feature" ).
提交代码修改（ git commit -m "Add xxx feature" ）。
3. Push the branch to GitHub ( git push origin feature/your-feature ).
推送分支至GitHub（ git push origin feature/your-feature ）。
4. Submit a Pull Request, describe the changes, and wait for review.
提交Pull Request，描述功能修改内容，等待审核。
 
Contact Us
 
联系我们
 
- Project Repository: github.com/fashion-chain
项目仓库：github.com
Leveraging Web3 to bridge Chinese manufacturers and global consumers
用Web3连接中国智造与全球用户
