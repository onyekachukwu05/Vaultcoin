# Vaultcoin 

A Bitcoin-backed stablecoin protocol built on the Stacks blockchain, enabling users to mint stable value tokens collateralized by Bitcoin.

##  Overview

Vaultcoin is a decentralized stablecoin protocol that allows users to lock Bitcoin as collateral and mint VAULT tokens pegged to USD value. The protocol maintains stability through over-collateralization, liquidation mechanisms, and dynamic price feeds.

### Key Features

- **Bitcoin-Backed Collateral**: Lock BTC to mint stable value tokens
- **Over-Collateralization**: 150% minimum collateral ratio for stability
- **Liquidation Protection**: Automatic liquidation at 120% ratio to protect protocol
- **SIP-010 Compliant**: Full fungible token standard implementation
- **Decentralized**: No central authority controls user funds
- **Transparent**: All operations on-chain and verifiable

##  Architecture

### Smart Contract Components

1. **Vault Management**: Create and manage collateralized debt positions
2. **Token Operations**: Mint, burn, and transfer VAULT tokens
3. **Liquidation System**: Protect protocol from under-collateralized positions
4. **Oracle Integration**: Price feeds for BTC/USD conversion
5. **Emergency Controls**: Safety mechanisms for extreme market conditions

### Core Functions

- `open-vault(btc-amount)` - Create new vault with BTC collateral
- `mint-vaultcoin(amount)` - Mint VAULT tokens against collateral
- `repay-debt(amount)` - Repay debt and burn VAULT tokens
- `withdraw-collateral(amount)` - Withdraw excess collateral
- `liquidate-vault(vault-owner)` - Liquidate under-collateralized vaults

##  Quick Start

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) installed
- [Node.js](https://nodejs.org/) v16 or higher
- Basic understanding of Stacks/Clarity development

### Installation

```bash
# Clone the repository
git clone https://github.com/onyekachukwu05/Vaultcoin.git
cd vaultcoin


### Development Setup

```bash
# Start local development environment
clarinet console

# Check contract syntax
clarinet check

# Run integration tests
clarinet test --coverage
```

##  Usage Examples

### Opening a Vault

```clarity
;; Open vault with 1 BTC (100,000,000 satoshis)
(contract-call? .vaultcoin open-vault u100000000)
```

### Minting Vaultcoins

```clarity
;; Mint $30,000 worth of VAULT tokens (at 150% collateral ratio)
(contract-call? .vaultcoin mint-vaultcoin u30000000000)
```

### Repaying Debt

```clarity
;; Repay $10,000 worth of debt
(contract-call? .vaultcoin repay-debt u10000000000)
```

### Checking Vault Status

```clarity
;; Get vault information
(contract-call? .vaultcoin get-vault 'SP1234...)

;; Calculate collateral ratio
(contract-call? .vaultcoin calculate-collateral-ratio 'SP1234...)
```

##  Configuration

### Protocol Parameters

| Parameter | Value | Description |
|-----------|--------|-------------|
| Collateralization Ratio | 150% | Minimum collateral required |
| Liquidation Threshold | 120% | Point at which liquidation occurs |
| Stability Fee | 5% | Annual fee on outstanding debt |
| Liquidation Penalty | 5% | Bonus for liquidators |

### Token Details

- **Name**: Vaultcoin
- **Symbol**: VAULT  
- **Decimals**: 6
- **Standard**: SIP-010 Fungible Token

##  Security Features

### Risk Management

- **Over-collateralization**: Protects against BTC price volatility
- **Liquidation System**: Prevents protocol insolvency
- **Price Oracle**: Real-time BTC/USD price feeds
- **Emergency Shutdown**: Protocol pause in extreme conditions

### Audit Considerations

- All state changes are atomic
- Proper error handling throughout
- Access controls for admin functions
- Overflow/underflow protection


##  Protocol Economics

### Collateral Management

Users must maintain a minimum 150% collateralization ratio:
- **Example**: $50,000 BTC → Max $33,333 VAULT tokens
- **Liquidation**: Triggered at 120% ratio
- **Incentives**: 5% liquidation bonus for liquidators

### Fee Structure

- **Stability Fee**: 5% annual on outstanding debt
- **Protocol Fee**: 1% on minting operations
- **Liquidation Penalty**: 5% bonus to liquidators

##  Development Roadmap

### Phase 1: Core Protocol 
- [x] Basic vault operations
- [x] SIP-010 token implementation
- [x] Liquidation mechanism
- [x] Test suite

### Phase 2: Oracle Integration 
- [ ] Decentralized price feeds
- [ ] Multiple oracle sources
- [ ] Price deviation protection

### Phase 3: Advanced Features 
- [ ] Multi-collateral support
- [ ] Governance token
- [ ] Yield farming mechanisms
- [ ] Cross-chain bridges