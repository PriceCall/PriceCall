# PriceCall Setup Guide

This guide will help you set up your development environment for the PriceCall project.

## Step 1: Install System Dependencies

### Ubuntu/Debian
```bash
sudo apt update
sudo apt install -y build-essential libdbus-1-dev libudev-dev pkg-config
```

### macOS
```bash
brew install pkg-config
```

## Step 2: Install Rust

If you don't have Rust installed:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
```

Add the wasm32 target:

```bash
rustup target add wasm32-unknown-unknown
```

## Step 3: Install Stellar CLI

The Stellar CLI installation may take 10-15 minutes:

```bash
cargo install --locked stellar-cli
```

If the installation fails due to missing dependencies, install them and retry:
- `libdbus-1-dev` - D-Bus development files
- `libudev-dev` - udev development files  
- `pkg-config` - Package config tool

## Step 4: Verify Installation

```bash
# Check Rust
rustc --version
cargo --version

# Check Stellar CLI
stellar --version
```

## Step 5: Configure Stellar Network

### Add Futurenet (Testnet)
```bash
stellar network add \
  --global futurenet \
  --rpc-url https://rpc-futurenet.stellar.org:443 \
  --network-passphrase "Test SDF Future Network ; October 2022"
```

### Create Test Identity
```bash
stellar keys generate alice --network futurenet
```

### Fund Test Account
```bash
stellar keys fund alice --network futurenet
```

## Step 6: Build the Project

```bash
# Build for development
cargo build

# Build for deployment (optimized WASM)
cargo build --target wasm32-unknown-unknown --release
```

## Step 7: Run Tests

```bash
cargo test
```

## Common Issues

### Issue: `libdbus-1-dev` not found
**Solution:**
```bash
sudo apt install -y libdbus-1-dev
```

### Issue: `libudev` not found
**Solution:**
```bash
sudo apt install -y libudev-dev
```

### Issue: Stellar CLI installation timeout
**Solution:** The installation can take a long time. Be patient or try:
```bash
cargo install --locked stellar-cli --jobs 1
```

### Issue: WASM target not found
**Solution:**
```bash
rustup target add wasm32-unknown-unknown
```

## Next Steps

1. Review the requirements: `.kiro/specs/pricecall-game/requirements.md`
2. Review the design: `.kiro/specs/pricecall-game/design.md`
3. Start implementing tasks: `.kiro/specs/pricecall-game/tasks.md`

## Useful Commands

```bash
# Build contract
cargo build --target wasm32-unknown-unknown --release

# Run tests
cargo test

# Run specific test
cargo test test_name

# Check code
cargo check

# Format code
cargo fmt

# Lint code
cargo clippy

# Deploy contract
stellar contract deploy \
  --wasm target/wasm32-unknown-unknown/release/pricecall.wasm \
  --source alice \
  --network futurenet
```

## Resources

- [Soroban Documentation](https://soroban.stellar.org/docs)
- [Stellar CLI Documentation](https://developers.stellar.org/docs/tools/developer-tools/cli)
- [Rust Book](https://doc.rust-lang.org/book/)
- [Soroban Examples](https://github.com/stellar/soroban-examples)
