# PriceCall - XLM Price Prediction Game

PriceCall is a skill-based on-chain price prediction game built on Stellar — powered by Soroban smart contracts and real-time XLM price oracles.

## Overview

Call the price. Win the pot.

Players predict the XLM/USD price at a future time, and the player with the closest prediction without going over wins the pot.

## Game Flow

### Phase 1 — Lobby Opens
- Players pay entry fee
- Round timer starts

### Phase 2 — Commit Guesses
- Players submit hash(price + salt) on-chain
- Blind commitment - no one sees others' guesses

### Phase 3 — Deadline Hits
- Players reveal actual guess + salt

### Phase 4 — Oracle Resolves
- Contract reads XLM/USD from price oracle (Reflector or DIA)

### Phase 5 — Winner Determined
- Closest without going over wins pot
- Tie = split pot equally between tied players

### Phase 6 — Payout
- Winner gets pot minus protocol fee
- 2-3% to treasury, rest to winner

## Contract State

```rust
round_id: u64
deadline_ledger: u32
entry_fee: i128 (XLM)
commitments: Map(addr → hash)
reveals: Map(addr → price)
pot_balance: i128
actual_price: i128
winner_addr: Address
protocol_fee_bps: u32
```

## Prerequisites

### Install Rust
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
```

### Install Stellar CLI
```bash
# Install system dependencies first
sudo apt install -y libdbus-1-dev libudev-dev pkg-config

# Install Stellar CLI
cargo install --locked stellar-cli
```

### Verify Installation
```bash
stellar --version
```

## Development Setup

### 1. Build the Contract
```bash
cargo build --target wasm32-unknown-unknown --release
```

### 2. Run Tests
```bash
cargo test
```

### 3. Optimize WASM (Optional)
```bash
stellar contract optimize --wasm target/wasm32-unknown-unknown/release/pricecall.wasm
```

## Deployment

### Deploy to Testnet (Futurenet)
```bash
# Configure network
stellar network add \
  --global futurenet \
  --rpc-url https://rpc-futurenet.stellar.org:443 \
  --network-passphrase "Test SDF Future Network ; October 2022"

# Create identity
stellar keys generate alice --network futurenet

# Fund account
stellar keys fund alice --network futurenet

# Deploy contract
stellar contract deploy \
  --wasm target/wasm32-unknown-unknown/release/pricecall.wasm \
  --source alice \
  --network futurenet
```

## Project Structure

```
pricecall/
├── Cargo.toml              # Rust dependencies and configuration
├── src/
│   └── lib.rs              # Main contract code
├── .kiro/
│   └── specs/
│       └── pricecall-game/
│           ├── requirements.md  # Feature requirements
│           ├── design.md        # Technical design
│           └── tasks.md         # Implementation tasks
└── README.md               # This file
```

## Implementation Tasks

See `.kiro/specs/pricecall-game/tasks.md` for the complete implementation plan.

## Key Features

- **Commit-Reveal Scheme**: Prevents front-running and ensures fair play
- **Oracle Integration**: Uses Reflector or DIA oracle for XLM/USD price
- **Protocol Fee**: 2-3% fee supports treasury
- **Tie Handling**: Equal pot split for tied winners
- **Phase-Based**: Clear game phases with automatic transitions

## Technical Stack

- **Blockchain**: Stellar
- **Smart Contracts**: Soroban (Rust)
- **Oracle**: Reflector or DIA
- **Token**: XLM (native Stellar token)

## Security

- Commit-reveal prevents prediction copying
- Input validation on all operations
- Access control for admin functions
- Reentrancy protection

## License

MIT

## Contributing

See `.kiro/specs/pricecall-game/` for detailed requirements, design, and tasks.
