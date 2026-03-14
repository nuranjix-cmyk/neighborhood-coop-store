## Overview

This smart contract facilitates community ownership of neighborhood stores by:

- **Tokenized Ownership**: Residents buy shares representing fractional ownership
- **Profit Distribution**: Quarterly dividends paid proportionally to shareholders
- **Democratic Governance**: Vote on store policies, product selection, and operational decisions
- **Membership Management**: Track shareholders and their voting power
- **Financial Transparency**: On-chain records of revenue, expenses, and profit allocation

## Core Features

### Share Management
- Purchase shares at fixed price per unit
- Transfer shares between members
- Redeem shares for proportional store equity value
- Maximum and minimum share limits per member

### Revenue & Profit Distribution
- Store operators deposit daily/weekly revenue
- Operational expenses tracked and deducted
- Quarterly profit calculations
- Automatic dividend distribution to shareholders
- Unclaimed dividends roll over to next period

### Governance System
- Propose changes to store operations
- Vote on proposals weighted by share ownership
- Approval threshold based on total voting participation
- Time-bounded voting periods
- Proposal execution after successful vote

### Store Operations
- Register store location and details
- Update operational status
- Track inventory requests from members
- Record customer satisfaction metrics

## Contract Functions

### Administrative
- `initialize-store`: Set up cooperative store parameters
- `update-store-status`: Change operational status
- `set-share-price`: Adjust share pricing

### Member Actions
- `purchase-shares`: Buy ownership stakes
- `transfer-shares`: Send shares to another member
- `redeem-shares`: Cash out ownership position
- `claim-dividends`: Withdraw earned profits

### Financial Operations
- `deposit-revenue`: Record store income
- `record-expense`: Log operational costs
- `calculate-profit`: Determine quarterly earnings
- `distribute-dividends`: Allocate profits to members

### Governance
- `create-proposal`: Submit governance proposal
- `cast-vote`: Vote on active proposals
- `execute-proposal`: Apply approved changes
- `close-proposal`: Finalize voting period

## Data Structures

- **Members**: Share balances, dividend tracking, membership status
- **Store Details**: Location, status, operational metrics
- **Financial Records**: Revenue, expenses, profit calculations
- **Proposals**: Governance proposals with voting data
- **Share Registry**: Ownership records and transfer history

## Configuration

Default parameters (customizable):
- Share price: 100 STX per share
- Minimum shares: 1
- Maximum shares per member: 1000
- Dividend period: 90 days (quarterly)
- Proposal voting period: 14 days
- Governance quorum: 30% of total shares

## Security Features

- Owner-only administrative functions
- Share transfer validation
- Dividend calculation verification
- Proposal execution safeguards
- Balance checking before distributions

## Use Cases

1. **Community Investment**: Neighbors pool resources to open local grocery store
2. **Profit Sharing**: Members receive quarterly returns based on ownership percentage
3. **Democratic Control**: Shareholders vote on product selection, hours, policies
4. **Local Economy**: Keep profits circulating within the neighborhood
5. **Food Access**: Ensure underserved areas have quality retail options

## Getting Started

### Prerequisites
- Clarinet CLI installed
- Stacks wallet for testing

### Development
```bash
# Check contract syntax
clarinet check

# Run test suite
clarinet test

# Open console for interactive testing
clarinet console
```

### Deployment
```bash
# Deploy to testnet
clarinet deploy --testnet

# Deploy to mainnet
clarinet deploy --mainnet
```

## License

MIT License - Community-focused open source project
