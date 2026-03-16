# PriceCall - Implementation Tasks

## 1. Project Setup

- [x] 1.1 Initialize Soroban project structure
  - Create new Soroban contract project using `soroban contract init`
  - Set up Cargo.toml with dependencies (soroban-sdk, soroban-auth)
  - Configure workspace and project metadata

- [x] 1.2 Set up development environment
  - Install Stellar CLI and Soroban tools
  - Configure local Stellar testnet or use Futurenet
  - Set up test accounts with XLM funding

- [x] 1.3 Create project documentation
  - Add README with project overview and setup instructions
  - Document contract interface and usage examples
  - Create deployment guide

## 2. Core Data Structures

- [ ] 2.1 Implement Round struct
  - Define Round struct with all required fields
  - Implement serialization/deserialization for storage
  - Add helper methods for round state queries

- [ ] 2.2 Implement GamePhase enum
  - Define all game phases (Lobby, Commit, Reveal, Oracle, Winner, Payout, Completed)
  - Implement phase transition validation logic
  - Add phase comparison and ordering

- [ ] 2.3 Implement Commitment and Reveal structs
  - Define Commitment struct with player, hash, and timestamp
  - Define Reveal struct with player, price, and salt
  - Implement hash verification logic

- [ ] 2.4 Implement Config struct
  - Define Config with admin, treasury, fees, and oracle settings
  - Add validation for config parameters
  - Implement config update logic

- [ ] 2.5 Define storage keys and storage interface
  - Create StorageKey enum for all storage types
  - Implement storage helper functions (get, set, has, remove)
  - Set up persistent vs instance storage patterns

## 3. Contract Initialization

- [ ] 3.1 Implement initialize function
  - Accept admin, treasury, protocol_fee_bps, oracle_address parameters
  - Validate inputs (non-zero addresses, fee in valid range)
  - Store initial config in persistent storage
  - Prevent re-initialization

- [ ] 3.2 Write initialization tests
  - Test successful initialization
  - Test re-initialization prevention
  - Test invalid parameter rejection

- [ ] 3.3 Write property test for initialization
  **Property: Initialization Idempotence**
  - Multiple initialization attempts should fail after first success
  - Config should remain unchanged after failed re-initialization

## 4. Round Management

- [ ] 4.1 Implement create_round function
  - Require admin authorization
  - Generate unique round_id
  - Initialize round state with entry_fee and deadlines
  - Store round in contract storage

- [ ] 4.2 Implement join_round function
  - Validate round exists and is in Lobby/Commit phase
  - Transfer entry_fee from player to contract
  - Add player to round participants
  - Update pot_balance

- [ ] 4.3 Implement round query functions
  - get_round(round_id) - return round details
  - get_current_phase(round_id) - return current phase
  - get_players(round_id) - return list of players

- [ ] 4.4 Write round management tests
  - Test round creation by admin
  - Test unauthorized round creation
  - Test player joining with correct fee
  - Test joining with insufficient funds

- [ ] 4.5 Write property test for round management
  **Property: Pot Balance Conservation (Property 1)**
  - pot_balance == entry_fee * num_players at all times before payout

## 5. Commit-Reveal Mechanism

- [ ] 5.1 Implement commit_prediction function
  - Validate player has joined round
  - Validate round is in Commit phase
  - Prevent double commitments
  - Store commitment hash with timestamp

- [ ] 5.2 Implement reveal_prediction function
  - Validate player has commitment
  - Validate round is in Reveal phase
  - Verify hash(price || salt || player) matches commitment
  - Store reveal if valid

- [ ] 5.3 Implement hash verification logic
  - Create hash function using SHA256
  - Include price, salt, and player address in hash
  - Compare computed hash with stored commitment

- [ ] 5.4 Write commit-reveal tests
  - Test valid commitment submission
  - Test double commitment prevention
  - Test valid reveal with matching hash
  - Test invalid reveal with wrong salt
  - Test reveal without commitment

- [ ] 5.5 Write property test for commit-reveal
  **Property: Commitment Binding (Property 3)**
  - Valid reveal must produce same hash as commitment
  **Property: No Double Commitment (Property 6)**
  - Each player can only commit once per round

## 6. Oracle Integration

- [ ] 6.1 Define PriceOracle trait
  - Create trait with get_price method
  - Define error types for oracle failures
  - Document expected price format and decimals

- [ ] 6.2 Implement Reflector oracle client
  - Create contract client for Reflector oracle
  - Implement get_price for XLM/USD pair
  - Handle price decimal conversion

- [ ] 6.3 Implement DIA oracle client (alternative)
  - Create contract client for DIA oracle
  - Implement price fetching for XLM/USD
  - Handle response parsing

- [ ] 6.4 Implement resolve_oracle function
  - Validate round is in Oracle phase
  - Call oracle to fetch XLM/USD price at deadline
  - Store actual_price in round state
  - Transition to Winner phase

- [ ] 6.5 Write oracle integration tests
  - Test successful price fetch from mock oracle
  - Test oracle error handling
  - Test price storage and phase transition

- [ ] 6.6 Write property test for oracle
  **Property: Oracle Price Validity**
  - Fetched price must be positive
  - Price must be stored before winner determination

## 7. Winner Determination

- [ ] 7.1 Implement determine_winner function
  - Filter reveals where predicted_price <= actual_price
  - Find maximum valid prediction
  - Return all players with that prediction (handle ties)
  - Handle case where no valid predictions exist

- [ ] 7.2 Implement winner selection logic
  - Call determine_winner after oracle resolution
  - Store winner address(es) in round state
  - Transition to Payout phase

- [ ] 7.3 Write winner determination tests
  - Test single winner scenario
  - Test tie scenario (multiple winners)
  - Test no valid predictions (all over)
  - Test edge case: all players predict exact price

- [ ] 7.4 Write property test for winner determination
  **Property: Winner Validity (Property 4)**
  - Winner's prediction <= actual_price
  - Winner's prediction >= all other valid predictions
  **Property: Tie Splitting Fairness (Property 8)**
  - All tied winners receive equal payout

## 8. Payout Distribution

- [ ] 8.1 Implement calculate_payout function
  - Calculate protocol_fee from pot_balance and fee_bps
  - Calculate prize_pool = pot_balance - protocol_fee
  - Divide prize_pool by number of winners
  - Return per_winner amount and protocol_fee

- [ ] 8.2 Implement distribute_payouts function
  - Transfer protocol_fee to treasury address
  - Transfer per_winner amount to each winner
  - Handle transfer failures gracefully
  - Mark round as Completed

- [ ] 8.3 Implement claim_winnings function (alternative approach)
  - Allow winners to claim their prize
  - Prevent double claiming
  - Transfer prize to caller if they are winner

- [ ] 8.4 Write payout tests
  - Test single winner payout calculation
  - Test multiple winner payout (tie)
  - Test protocol fee calculation
  - Test treasury receives correct fee
  - Test payout with various pot sizes

- [ ] 8.5 Write property test for payouts
  **Property: Payout Sum Equals Pot (Property 2)**
  - sum(winner_payouts) + protocol_fee == pot_balance
  **Property: Protocol Fee Bounds (Property 7)**
  - protocol_fee == (pot_balance * protocol_fee_bps) / 10000
  - 200 <= protocol_fee_bps <= 300

## 9. Phase Management

- [ ] 9.1 Implement phase transition logic
  - Create function to check and update current phase
  - Use ledger sequence to determine phase transitions
  - Enforce phase ordering (no regression)

- [ ] 9.2 Implement phase validation
  - Add require_phase helper function
  - Validate operations are called in correct phase
  - Return clear error messages for invalid phase

- [ ] 9.3 Write phase management tests
  - Test automatic phase transitions based on ledger
  - Test phase validation for each operation
  - Test phase cannot regress

- [ ] 9.4 Write property test for phases
  **Property: Phase Monotonicity (Property 5)**
  - Phases must progress forward, never backward
  **Property: Reveal Deadline Enforcement (Property 9)**
  - Reveals after deadline must be rejected

## 10. Access Control

- [ ] 10.1 Implement admin authorization
  - Add require_admin helper function
  - Protect create_round and update_config with admin check
  - Use Soroban auth framework

- [ ] 10.2 Implement player authorization
  - Verify player has joined before allowing commit/reveal
  - Use address authentication for all player operations

- [ ] 10.3 Write access control tests
  - Test admin-only functions reject non-admin
  - Test player operations require valid player
  - Test unauthorized access is prevented

## 11. Error Handling

- [ ] 11.1 Define comprehensive Error enum
  - Add all error types from design document
  - Implement Display trait for error messages
  - Use descriptive error variants

- [ ] 11.2 Add error handling to all functions
  - Replace panics with Result returns
  - Propagate errors appropriately
  - Add context to errors where helpful

- [ ] 11.3 Write error handling tests
  - Test each error condition is triggered correctly
  - Test error messages are clear
  - Test contract state remains consistent after errors

## 12. Integration Testing

- [ ] 12.1 Write full round lifecycle test
  - Create round
  - Multiple players join
  - Players commit predictions
  - Players reveal predictions
  - Oracle resolves price
  - Winner determined
  - Payouts distributed

- [ ] 12.2 Write multi-round test
  - Create and complete multiple rounds
  - Verify round_id increments correctly
  - Verify rounds are independent

- [ ] 12.3 Write edge case tests
  - Single player round
  - All players predict over actual price
  - All players predict exact actual price
  - Player joins but doesn't commit
  - Player commits but doesn't reveal

## 13. Property-Based Testing Suite

- [ ] 13.1 Set up property testing framework
  - Add proptest or quickcheck dependency
  - Create test generators for Round, Commitment, Reveal
  - Set up property test harness

- [ ] 13.2 Implement all correctness properties
  - Property 1: Pot Balance Conservation
  - Property 2: Payout Sum Equals Pot
  - Property 3: Commitment Binding
  - Property 4: Winner Validity
  - Property 5: Phase Monotonicity
  - Property 6: No Double Commitment
  - Property 7: Protocol Fee Bounds
  - Property 8: Tie Splitting Fairness
  - Property 9: Reveal Deadline Enforcement
  - Property 10: Entry Fee Consistency

- [ ] 13.3 Run property tests with high iteration counts
  - Configure tests to run 1000+ iterations
  - Identify and fix any property violations
  - Document any assumptions or invariants discovered

## 14. Deployment and Documentation

- [ ] 14.1 Deploy to Stellar testnet
  - Build optimized WASM contract
  - Deploy to Futurenet or Testnet
  - Verify deployment and test basic operations

- [ ] 14.2 Create deployment scripts
  - Script to build and deploy contract
  - Script to initialize contract with config
  - Script to create test rounds

- [ ] 14.3 Write user documentation
  - Document how to interact with contract
  - Provide example transactions
  - Document oracle setup and configuration

- [ ] 14.4 Write developer documentation
  - Document contract architecture
  - Explain key design decisions
  - Provide contribution guidelines

## 15. Security Audit and Optimization

- [ ] 15.1 Conduct security review
  - Review for reentrancy vulnerabilities
  - Check access control on all functions
  - Verify input validation is comprehensive
  - Test for integer overflow/underflow

- [ ] 15.2 Optimize gas usage
  - Profile contract operations
  - Optimize storage reads/writes
  - Minimize vector operations
  - Use efficient data structures

- [ ] 15.3 Add monitoring and events
  - Emit events for key operations (join, commit, reveal, payout)
  - Add logging for debugging
  - Create admin dashboard queries

## 16. Optional Enhancements

- [ ]* 16.1 Add configurable winner rules
  - Support "closest absolute" vs "closest without going over"
  - Allow percentage-based predictions
  - Make winner logic pluggable

- [ ]* 16.2 Implement player statistics
  - Track wins/losses per player
  - Calculate win rate and average accuracy
  - Create leaderboard query functions

- [ ]* 16.3 Add automated round creation
  - Create rounds on schedule (e.g., hourly, daily)
  - Use Stellar's time-based triggers
  - Implement round templates

- [ ]* 16.4 Support multiple assets
  - Extend to support other Stellar tokens
  - Add asset configuration to rounds
  - Update oracle integration for multi-asset

- [ ]* 16.5 Build frontend interface
  - Create web UI for game interaction
  - Integrate with Freighter or other Stellar wallets
  - Display round status and leaderboards
  - Show real-time price updates
