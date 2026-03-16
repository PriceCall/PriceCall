# PriceCall - Design Document

## 1. Architecture Overview

PriceCall is implemented as a Soroban smart contract on Stellar. The architecture consists of:

1. **Core Contract**: Main game logic and state management
2. **Oracle Client**: Interface to fetch XLM/USD price from Reflector/DIA
3. **Storage Layer**: Persistent contract state using Soroban storage
4. **Entry Points**: Public functions for player and admin interactions

## 2. Data Models

### 2.1 Round State
```rust
pub struct Round {
    pub round_id: u64,
    pub deadline_ledger: u32,
    pub entry_fee: i128,  // in stroops
    pub pot_balance: i128,
    pub actual_price: Option<i128>,  // in micro-USD (6 decimals)
    pub winner_addr: Option<Address>,
    pub phase: GamePhase,
}
```

### 2.2 Game Phase
```rust
pub enum GamePhase {
    Lobby,      // Accepting entries
    Commit,     // Accepting commitments
    Reveal,     // Accepting reveals
    Oracle,     // Fetching oracle price
    Winner,     // Determining winner
    Payout,     // Distributing prizes
    Completed,  // Round finished
}
```

### 2.3 Player Commitment
```rust
pub struct Commitment {
    pub player: Address,
    pub commitment_hash: BytesN<32>,
    pub timestamp_ledger: u32,
}
```

### 2.4 Player Reveal
```rust
pub struct Reveal {
    pub player: Address,
    pub predicted_price: i128,  // in micro-USD
    pub salt: BytesN<32>,
}
```

### 2.5 Contract Config
```rust
pub struct Config {
    pub admin: Address,
    pub treasury: Address,
    pub protocol_fee_bps: u32,  // basis points (100 = 1%)
    pub oracle_address: Address,
    pub commit_duration_ledgers: u32,
    pub reveal_duration_ledgers: u32,
}
```

## 3. Core Components

### 3.1 Contract Entry Points

#### Admin Functions
- `initialize(admin, treasury, protocol_fee_bps, oracle_address)` - Initialize contract
- `create_round(entry_fee, commit_duration, reveal_duration)` - Start new round
- `update_config(new_config)` - Update contract configuration

#### Player Functions
- `join_round(round_id)` - Pay entry fee and join round
- `commit_prediction(round_id, commitment_hash)` - Submit commitment
- `reveal_prediction(round_id, predicted_price, salt)` - Reveal prediction
- `claim_winnings(round_id)` - Claim prize (if winner)

#### Oracle Functions
- `resolve_oracle(round_id)` - Fetch price from oracle and determine winner

#### Query Functions
- `get_round(round_id)` - Get round details
- `get_commitment(round_id, player)` - Get player's commitment
- `get_reveal(round_id, player)` - Get player's reveal
- `get_config()` - Get contract configuration
- `get_current_phase(round_id)` - Get current game phase

### 3.2 Phase Transition Logic

```
Lobby → Commit: First commitment received
Commit → Reveal: deadline_ledger - reveal_duration reached
Reveal → Oracle: deadline_ledger reached
Oracle → Winner: Oracle price fetched
Winner → Payout: Winner determined
Payout → Completed: Prizes distributed
```

### 3.3 Commitment Scheme

**Commitment Hash**: `SHA256(predicted_price || salt || player_address)`

**Verification**: On reveal, contract recomputes hash and compares with stored commitment.

### 3.4 Winner Determination Algorithm

```rust
fn determine_winner(reveals: Vec<Reveal>, actual_price: i128) -> Vec<Address> {
    let valid_predictions: Vec<_> = reveals
        .iter()
        .filter(|r| r.predicted_price <= actual_price)
        .collect();
    
    if valid_predictions.is_empty() {
        return vec![]; // No winner, refund all
    }
    
    let closest_price = valid_predictions
        .iter()
        .map(|r| r.predicted_price)
        .max()
        .unwrap();
    
    valid_predictions
        .iter()
        .filter(|r| r.predicted_price == closest_price)
        .map(|r| r.player.clone())
        .collect()
}
```

### 3.5 Payout Logic

```rust
fn calculate_payout(pot_balance: i128, protocol_fee_bps: u32, num_winners: u32) -> (i128, i128) {
    let protocol_fee = (pot_balance * protocol_fee_bps as i128) / 10000;
    let prize_pool = pot_balance - protocol_fee;
    let per_winner = prize_pool / num_winners as i128;
    (per_winner, protocol_fee)
}
```

## 4. Oracle Integration

### 4.1 Oracle Interface
```rust
pub trait PriceOracle {
    fn get_price(asset: Symbol, quote: Symbol) -> Result<i128, Error>;
    fn get_price_at_ledger(asset: Symbol, quote: Symbol, ledger: u32) -> Result<i128, Error>;
}
```

### 4.2 Reflector Integration
- Use Reflector's Soroban contract interface
- Fetch XLM/USD price using `get_price()` or `lastprice()`
- Handle price decimals (typically 6-8 decimals)

### 4.3 DIA Integration
- Use DIA's oracle contract on Stellar
- Query price feed for XLM/USD pair
- Parse response and extract price value

## 5. Storage Design

### 5.1 Storage Keys
```rust
pub enum StorageKey {
    Config,
    Round(u64),
    Commitment(u64, Address),
    Reveal(u64, Address),
    Players(u64),  // Vec<Address>
    RoundCounter,
}
```

### 5.2 Storage Types
- **Persistent**: Config, RoundCounter
- **Instance**: Round state, Commitments, Reveals
- **Temporary**: Phase transition flags

## 6. Security Considerations

### 6.1 Commit-Reveal Protection
- Commitments are binding and cannot be changed
- Salt prevents rainbow table attacks
- Player address included in hash prevents commitment stealing

### 6.2 Access Control
- Only admin can create rounds and update config
- Only players who joined can commit/reveal
- Oracle resolution can be called by anyone (permissionless)

### 6.3 Reentrancy Protection
- Use checks-effects-interactions pattern
- Update state before external calls
- Use Soroban's built-in protections

### 6.4 Input Validation
- Validate all addresses are not zero
- Validate amounts are positive
- Validate phase transitions are valid
- Validate reveals match commitments

## 7. Error Handling

### 7.1 Error Types
```rust
pub enum Error {
    AlreadyInitialized,
    NotInitialized,
    Unauthorized,
    InvalidPhase,
    RoundNotFound,
    AlreadyJoined,
    AlreadyCommitted,
    CommitmentNotFound,
    InvalidReveal,
    DeadlinePassed,
    InsufficientFunds,
    OracleError,
    NoWinner,
    PayoutFailed,
}
```

## 8. Gas Optimization

- Use efficient storage patterns (minimize reads/writes)
- Batch operations where possible
- Limit vector sizes (max players per round)
- Use lazy evaluation for expensive operations

## 9. Testing Strategy

### 9.1 Unit Tests
- Test each contract function in isolation
- Test phase transitions
- Test winner determination logic
- Test payout calculations

### 9.2 Integration Tests
- Test full round lifecycle
- Test oracle integration
- Test multi-player scenarios
- Test edge cases (ties, no valid predictions)

### 9.3 Property-Based Tests
See Correctness Properties section below.

## 10. Correctness Properties

### Property 1: Pot Balance Conservation
**Validates: Requirements 3.4**

For any round, the sum of all entry fees must equal the pot balance before payout.

```
∀ round: pot_balance == entry_fee * num_players
```

### Property 2: Payout Sum Equals Pot
**Validates: Requirements 2.5, 3.4**

The sum of all payouts (winners + protocol fee) must equal the pot balance.

```
∀ round: sum(winner_payouts) + protocol_fee == pot_balance
```

### Property 3: Commitment Binding
**Validates: Requirements 2.2, 3.2**

A valid reveal must produce the same hash as the original commitment.

```
∀ commitment, reveal: 
  hash(reveal.price || reveal.salt || reveal.player) == commitment.hash
```

### Property 4: Winner Validity
**Validates: Requirements 2.4, 3.5**

The winner's prediction must be ≤ actual price and ≥ all other valid predictions.

```
∀ winner in winners:
  winner.prediction <= actual_price ∧
  ∀ other_player: other_player.prediction <= actual_price 
    → other_player.prediction <= winner.prediction
```

### Property 5: Phase Monotonicity
**Validates: Requirements 2.6, 3.1**

Game phases must progress forward and never regress.

```
∀ round, t1, t2: t1 < t2 → phase(round, t1) <= phase(round, t2)
```

### Property 6: No Double Commitment
**Validates: Requirements 2.2, 3.2**

A player can only have one commitment per round.

```
∀ round, player: count(commitments[round][player]) <= 1
```

### Property 7: Protocol Fee Bounds
**Validates: Requirements 2.5, 3.4**

Protocol fee must be within configured bounds (2-3% = 200-300 bps).

```
∀ round: 
  protocol_fee == (pot_balance * protocol_fee_bps) / 10000 ∧
  200 <= protocol_fee_bps <= 300
```

### Property 8: Tie Splitting Fairness
**Validates: Requirements 2.4, 2.5**

In case of tie, each winner receives equal share of prize pool.

```
∀ round with tie:
  ∀ winner1, winner2 in winners: payout(winner1) == payout(winner2)
```

### Property 9: Reveal Deadline Enforcement
**Validates: Requirements 2.3, 2.6**

Reveals submitted after deadline must be rejected.

```
∀ reveal: reveal.ledger > deadline_ledger → reveal is rejected
```

### Property 10: Entry Fee Consistency
**Validates: Requirements 2.1, 3.1**

All players in a round must pay the same entry fee.

```
∀ round, player1, player2 in round: 
  entry_fee_paid(player1) == entry_fee_paid(player2) == round.entry_fee
```

## 11. Implementation Notes

### 11.1 Soroban SDK Version
- Use latest stable Soroban SDK (v20.0.0+)
- Follow Soroban best practices for storage and auth

### 11.2 Price Precision
- Store prices in micro-USD (6 decimals): 1 USD = 1,000,000
- XLM amounts in stroops: 1 XLM = 10,000,000 stroops

### 11.3 Ledger Time
- Stellar ledger closes every ~5 seconds
- Duration in ledgers: 1 hour ≈ 720 ledgers

### 11.4 Testing Framework
- Use Soroban SDK test utilities
- Use `proptest` or `quickcheck` for property-based testing
- Mock oracle for deterministic tests

## 12. Future Enhancements

- Multi-asset support (other Stellar tokens)
- Configurable winner rules (closest absolute, percentage-based)
- Player statistics and leaderboards
- Automated round creation
- Dynamic entry fees based on pot size
- Partial reveals (commit to range instead of exact price)
