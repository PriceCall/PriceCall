# PriceCall - XLM Price Prediction Game Requirements

## 1. Overview

PriceCall is a skill-based on-chain price prediction game built on Stellar using Soroban smart contracts. Players predict the XLM/USD price at a future time, and the player with the closest prediction without going over wins the pot.

## 2. User Stories

### 2.1 Game Participation
**As a player**, I want to join a price prediction round by paying an entry fee, so that I can compete to win the pot.

**Acceptance Criteria:**
- Player can pay entry fee in XLM to join an active round
- Entry fee is added to the pot balance
- Player receives confirmation of successful entry
- Player cannot join after the commit phase ends

### 2.2 Price Prediction Submission
**As a player**, I want to submit my XLM price prediction privately, so that other players cannot see my guess and copy it.

**Acceptance Criteria:**
- Player submits a commitment hash(price + salt) during commit phase
- Commitment is stored on-chain without revealing the actual price
- Player cannot see other players' predictions during commit phase
- Player can only submit one prediction per round
- Commitment must be submitted before deadline

### 2.3 Prediction Reveal
**As a player**, I want to reveal my actual prediction after the commit phase, so that my guess can be evaluated.

**Acceptance Criteria:**
- Player reveals actual price and salt during reveal phase
- Contract verifies hash(revealed_price + revealed_salt) matches commitment
- Invalid reveals are rejected
- Player must reveal before oracle resolution
- Unrevealed commitments are disqualified

### 2.4 Winner Determination
**As a player**, I want the winner to be determined fairly based on oracle price data, so that the game is provably fair.

**Acceptance Criteria:**
- Contract fetches actual XLM/USD price from oracle at deadline
- Winner is the player with closest prediction without going over
- If multiple players tie, pot is split equally
- Players who predict over the actual price are disqualified
- Winner determination is deterministic and verifiable

### 2.5 Prize Distribution
**As a winner**, I want to claim my winnings automatically, so that I receive my prize.

**Acceptance Criteria:**
- Winner receives pot balance minus protocol fee
- Protocol fee (2-3% in basis points) goes to treasury
- Payout happens automatically after winner determination
- In case of tie, pot is split equally among tied winners
- Failed payouts can be retried

### 2.6 Round Lifecycle
**As a game operator**, I want rounds to progress through phases automatically, so that the game runs smoothly.

**Acceptance Criteria:**
- Round progresses: Lobby → Commit → Reveal → Oracle → Winner → Payout
- Each phase has clear time boundaries based on ledger numbers
- Phase transitions are enforced by contract logic
- Round state is always queryable
- New rounds can be created after previous round completes

## 3. Functional Requirements

### 3.1 Smart Contract Core
- Implement Soroban smart contract for game logic
- Support multiple concurrent rounds with unique round_id
- Maintain contract state: round_id, deadline_ledger, entry_fee, commitments, reveals, pot_balance, actual_price, winner_addr, protocol_fee_bps
- Enforce phase-based access control

### 3.2 Commit-Reveal Scheme
- Accept commitment hashes during commit phase
- Verify reveals match commitments using hash verification
- Reject invalid or late reveals
- Prevent double commitments from same address

### 3.3 Oracle Integration
- Integrate with Reflector or DIA price oracle on Stellar
- Fetch XLM/USD price at specified deadline ledger
- Handle oracle failures gracefully
- Validate oracle data before using

### 3.4 Payment Handling
- Accept XLM entry fees
- Accumulate fees in pot balance
- Calculate protocol fee using basis points
- Distribute winnings to winner(s)
- Handle split pots for ties

### 3.5 Winner Logic
- Find closest prediction without going over actual price
- Handle ties by splitting pot equally
- Disqualify predictions that exceed actual price
- Disqualify unrevealed commitments

## 4. Non-Functional Requirements

### 4.1 Security
- Prevent front-running through commit-reveal scheme
- Validate all inputs and state transitions
- Protect against reentrancy attacks
- Ensure only authorized addresses can perform admin functions

### 4.2 Fairness
- All players have equal opportunity to participate
- Oracle price is fetched after commit phase ends
- No player can see others' predictions before revealing
- Winner determination is deterministic

### 4.3 Transparency
- All game state is queryable on-chain
- Round history is preserved
- Winner determination logic is auditable

### 4.4 Performance
- Contract operations complete within Stellar ledger time constraints
- Gas-efficient implementation
- Support reasonable number of players per round (e.g., 100+)

### 4.5 Usability
- Clear error messages for invalid operations
- Simple interface for common operations
- Query functions for game state

## 5. Technical Constraints

### 5.1 Platform
- Built on Stellar blockchain
- Uses Soroban smart contract runtime
- Written in Rust using Soroban SDK

### 5.2 Oracle
- Compatible with Reflector or DIA oracle on Stellar
- Handles oracle data format and pricing

### 5.3 Token
- Uses native XLM for entry fees and payouts
- Amounts specified in stroops (1 XLM = 10^7 stroops)

## 6. Assumptions

- Players have Stellar wallets with sufficient XLM balance
- Oracle provides reliable XLM/USD price data
- Network conditions allow timely transaction submission
- Players understand commit-reveal mechanism
- Minimum 2 players required per round

## 7. Out of Scope

- Frontend/UI implementation
- Multi-token support (only XLM in v1)
- Complex betting strategies or side bets
- Player reputation or ranking system
- Automated market making or liquidity pools
