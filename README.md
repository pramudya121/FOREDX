# FOREDEX - Wolf-branded DEX on Neura Testnet

A fully functional decentralized exchange (DEX) running on Neura Testnet with a bold wolf-themed design.

## 🐺 Features

- **Swap**: Exchange tokens directly via the Router contract
- **Liquidity**: Add/remove liquidity to pools
- **Pools**: View all available trading pairs with TVL and reserves
- **Analytics**: Charts showing volume, TVL, and fees over time
- **Portfolio**: Track your positions and transaction history
- **Wrap/Unwrap**: Convert ANKR ↔ WANKR

## 🔗 Deployed Contracts (Neura Testnet)

| Contract | Address |
|----------|---------|
| UniswapV2Factory | `0x0F99EEc59DB34cE812dab9fF8c5Aef20268fb47E` |
| UniswapV2Router02 | `0xb9b9F7f19e30a8c0bc5d77749Ae358cE213A8532` |
| WETH9 (WANKR) | `0x6B3802F8A06B9965Df23bf3C3aDfE9C5Ebb89432` |
| Multicall | `0xd312254a84667Aa58Fa8d10BBcd4b721783AB5E5` |
| UniswapV2Library | `0x4e35c81DdDE1BeCfAF168AF387D10C9eF25Cb0b3` |

## 🪙 Supported Tokens

| Token | Address |
|-------|---------|
| OKB | `0xBe554Fd6039279f32822098d6CF3F69e28Ae84C7` |
| BNB | `0x70540Bf81c0c7D0Dc1d3Af6D4d523D3eb6d4C9B5` |
| ETH | `0x2f94dFc03E76F15dFB15d782a1Dc066efC1c4ED2` |

## 🌐 Network Configuration

- **Network Name**: Neura Testnet
- **RPC URL**: https://testnet.rpc.neuraprotocol.io
- **Chain ID**: 267
- **Symbol**: ANKR
- **Block Explorer**: https://testnet-blockscout.infra.neuraprotocol.io

## 💼 Supported Wallets

- MetaMask
- OKX Wallet
- Rabby Wallet
- Bitget Wallet

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn
- A supported wallet with Neura Testnet ANKR tokens

### Installation

```bash
# Install dependencies
npm install

# Start development server
npm run dev
```

### Adding Neura Testnet to Your Wallet

The app will automatically prompt you to add Neura Testnet when you connect your wallet. You can also add it manually:

1. Open your wallet settings
2. Add a new network with the following details:
   - Network Name: Neura Testnet
   - RPC URL: https://testnet.rpc.neuraprotocol.io
   - Chain ID: 267
   - Symbol: ANKR
   - Block Explorer: https://testnet-blockscout.infra.neuraprotocol.io

## 📋 Contract Feature Implementation Status

### UniswapV2Factory
- ✅ createPair
- ✅ getPair
- ✅ allPairs
- ✅ allPairsLength
- ✅ feeTo
- ✅ feeToSetter
- ✅ INIT_CODE_PAIR_HASH

### UniswapV2Router02
- ✅ addLiquidity
- ✅ addLiquidityETH
- ✅ removeLiquidity
- ✅ removeLiquidityETH
- ✅ swapExactTokensForTokens
- ✅ swapExactETHForTokens
- ✅ swapExactTokensForETH
- ✅ getAmountsOut
- ✅ getAmountsIn
- ✅ quote

### WETH9
- ✅ deposit (wrap)
- ✅ withdraw (unwrap)
- ✅ approve
- ✅ transfer
- ✅ balanceOf

### ERC20 Tokens
- ✅ balanceOf
- ✅ allowance
- ✅ approve
- ✅ transfer

### UniswapV2Pair
- ✅ getReserves
- ✅ token0/token1
- ✅ totalSupply
- ✅ balanceOf

## 🎨 Design

- Dark theme with red/black wolf branding
- Animated wave background
- Glass morphism UI elements
- Responsive design for all screen sizes

## 📄 License

MIT
