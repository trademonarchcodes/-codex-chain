# CODEX — Architecture Blueprint

**Status:** Draft for technical validation  
**Repository:** `trademonarchcodes/-codex-chain`  
**Network direction:** Independent Layer 1 blockchain with a coin-launchpad ecosystem  
**Development constraint:** No required personal expenditure during the initial development phase

## 1. Product vision

CODEX is intended to become an independent blockchain network with:
- A native network asset called CODEX.
- Permissionless participation in network validation, subject to transparent protocol rules.
- A token creation and launchpad experience.
- Wallet connectivity, transaction history and a public block explorer.
- Transparent protocol fees, validator rewards and a development treasury.

The launchpad and supporting applications must ultimately use the CODEX network rather than merely presenting a website that is disconnected from the chain.

## 2. Architecture principles

1. **Independent network:** CODEX is intended to have its own consensus and chain identity. It will not be deployed as a token on another chain as its final design.
2. **Open participation:** Mainnet validator admission, voting power, staking, commission and penalties must be determined by published protocol rules, not private founder discretion.
3. **Mobile-friendly operations:** Operators should be able to monitor and manage their remote nodes from a mobile web dashboard. A phone is not assumed to be the consensus server.
4. **Open-source first:** Prefer maintained open-source components and free development tools. Check licenses, maintenance status, compatibility and security before adoption.
5. **Security before value:** No public mainnet or real-value launchpad activity until the chain, contracts, wallet flows and operational procedures have been tested and independently reviewed.
6. **Transparent economics:** Fee allocation, issuance, treasury controls and validator rewards must be specified before mainnet. No reward or profit is guaranteed.

## 3. Candidate technical direction — not yet locked

The initial candidate for evaluation is:
- Cosmos SDK for application-chain functionality.
- CometBFT for Byzantine fault-tolerant consensus.
- Cosmos EVM, if its current compatibility and maintenance status meet CODEX requirements, for EVM-compatible accounts and Solidity contracts.
- Solidity and Foundry for launchpad contracts if the selected chain architecture supports them.
- A web application for the launchpad and operator portal.
- An independently operated indexer and block explorer.

This is a proposal, not an implementation commitment. Before choosing versions, we must verify current official documentation, supported releases, compatibility, licensing, hardware requirements and known security advisories. We should compare alternatives before pinning dependencies.

## 4. Logical components

### Blockchain node
- Validates transactions and executes state transitions.
- Participates in consensus according to protocol rules.
- Persists chain state and block history.
- Exposes only the required, secured interfaces.

### Native asset and staking
- Native denomination and decimal precision to be decided.
- Genesis supply, issuance policy and distribution to be decided.
- Staking, delegation, unbonding, slashing and validator-set rules to be specified and tested.

### Launchpad
- Token creation and metadata.
- Token discovery and project pages.
- Trading mechanism and fee disclosure.
- Liquidity and migration rules.
- Administrative safeguards and emergency procedures.

The selected launch mechanism is a bonding curve with hybrid graduation. Its mathematical formula, thresholds, reserve rules and liquidity transition parameters must be modelled and tested before implementation.

### User applications
- Launchpad website.
- Wallet connection and transaction signing.
- Block and transaction explorer.
- Validator dashboard designed for mobile screens.
- Public treasury and governance views.

### Indexing and infrastructure
- Read-only indexing of chain events for search and analytics.
- Public RPC endpoints with abuse controls.
- Monitoring, backups, alerting and documented recovery.
- Independent node operators and hosting-provider diversity.

## 5. Validator operating model

The first 5–10 interested people form a founding **testnet operator cohort**, not an automatically approved mainnet validator set.

During development:
- Participants can use a mobile dashboard for registration, learning, monitoring and alerts.
- Actual consensus nodes run on suitable computers or servers.
- Testnet keys and tokens have no promised monetary value.
- Each operator controls their own validator signing keys.
- No operator should send seed phrases or private keys to the project team.

Mainnet must support open admission under published requirements. Voting-power concentration, downtime policy, double-signing penalties, unbonding and recovery procedures require explicit design.

## 6. Development and deployment stages

1. **Specification:** Decide chain architecture, native asset, transaction model, staking and governance requirements.
2. **Local development network:** Build and run a reproducible local chain; produce blocks and execute basic transactions.
3. **Native asset:** Implement and test transfers, fees and the chosen staking model.
4. **Launchpad contracts/modules:** Implement token creation and the selected launch/trading mechanism with automated tests.
5. **Applications:** Build wallet integration, launchpad, explorer/indexer and mobile validator dashboard.
6. **Public testnet:** Recruit independent operators, test failures, upgrades, recovery and network behaviour.
7. **Security and economics review:** Independent review, threat modelling, load testing and transparent tokenomics.
8. **Mainnet readiness:** Proceed only after critical issues are resolved and the community has clear operational documentation.

## 7. Funding and sustainability constraints

Initial source development should use free tools and open-source components wherever practical. This does not mean a public blockchain can operate indefinitely at zero cost. Public nodes require compute, electricity, connectivity, monitoring, maintenance and security work.

The project will seek volunteer-operated or donated infrastructure for testnet. Mainnet operating costs must have a credible funding plan. Transaction fees may be insufficient at low usage and must not be treated as guaranteed income.

## 8. Decisions required before implementation

- Final chain framework and supported version set.
- Native asset supply, decimals, issuance and genesis allocation.
- Validator admission, minimum stake (if any), active-set policy and voting-power limits.
- Fee model, validator reward formula and treasury allocation.
- Governance and upgrade authority.
- Final token creation supply limits, token standards and liquidity design.
- RPC, indexer and explorer deployment model.
- Security review and mainnet launch criteria.

## 9. Initial acceptance criteria

The first technical milestone is complete only when a reproducible local development network can:
- Start from documented configuration.
- Produce blocks.
- Submit and execute a basic transaction.
- Restart and recover its state.
- Run automated tests in CI.

No claim of public decentralization, production readiness or mainnet operation should be made at this stage.


## 10. Launchpad design — hybrid bonding-curve graduation

**Selected direction:** Hybrid graduation. This is a design decision; the parameters below remain open until economic modelling and security review.

### 10.1 Launch lifecycle

1. **Create:** A creator deploys or registers a token using a versioned launch configuration. The configuration records token supply, curve parameters, fees, graduation condition, liquidity destination and any applicable restrictions.
2. **Curve trading:** Buyers pay the native CODEX asset. The curve calculates each trade using a deterministic on-chain formula. The contract accounts for reserve assets and outstanding curve tokens. Sells are subject to the reserve and exact redemption formula.
3. **Threshold reached:** A deterministic on-chain condition is met, such as a specified reserve target and/or sold-token threshold. The contract changes the launch to a graduation-pending state and prevents trades that could invalidate the transition.
4. **Preflight checks:** The transition checks the configured token and reserve balances, supply accounting, fee accounting, target pool, minimum liquidity, pool parameters, and that the launch has not already graduated or been cancelled.
5. **Execute transition:** If all checks pass, the contract performs the liquidity transition atomically where the selected exchange integration permits it. The resulting pool address, amounts and transaction are recorded on-chain.
6. **Graduated:** The launch page identifies the pool and directs trading to the open market. The bonding curve is permanently closed to ordinary trading.
7. **Failed preflight:** No partial graduation should be treated as successful. The launch enters a clearly defined retryable or paused state, with an on-chain reason code and documented recovery path. User funds must not be silently redirected or trapped.

### 10.2 What “hybrid” means

Graduation is automatic when objective protocol conditions are satisfied, but it is not a blind transfer. Smart-contract checks enforce the published rules. Human intervention must not be required for routine approval, and administrators must not be able to secretly change a live launch's terms or seize its reserve.

Any emergency pause authority, if included, must be narrowly scoped, publicly disclosed, time-limited where feasible, and governed by a documented process. A pause must not provide a hidden withdrawal path.

### 10.3 Reserve and liquidity accounting

- Maintain separate accounting for curve reserves, collected fees, and any treasury allocation.
- Never count fees allocated elsewhere as seller redemption reserves.
- Specify the exact buy and sell formulas, rounding direction, slippage bounds and minimum/maximum trade sizes.
- Ensure a sell cannot withdraw more than the available redeemable reserve.
- Define whether the curve is fully collateralized for its stated redemption formula; do not imply a guaranteed fixed-value redemption unless the reserve mechanics actually support it.
- Define the exact amount and asset pair used to seed the post-graduation pool.
- Define liquidity ownership, lock duration or permanent-lock mechanism, withdrawal authority and disclosures before a creator can launch.
- Prevent double use of the same reserve assets in both redemption accounting and liquidity seeding.

### 10.4 Market and user protections

- Every trade must support user-specified minimum output / maximum input and a deadline or equivalent stale-transaction protection.
- Show estimated price impact, fees, slippage, reserve status and graduation progress before confirmation.
- Clearly distinguish the curve's marginal quoted price from the average execution price for a trade.
- Display that token prices can fall and that curve redemption is limited by contract rules and available reserves.
- Publish creator allocations, vesting, supply distribution and any privileged token controls.
- Avoid claims that graduation guarantees price appreciation, profit or permanent liquidity.

### 10.5 Open parameters requiring modelling

No numerical values are locked yet for:
- Curve function and starting price.
- Initial virtual reserves, if any, and their non-withdrawable accounting treatment.
- Actual reserve target and/or sold-token threshold.
- Token supply allocated to the curve versus creator, community and other allocations.
- Trading fees and fee recipients.
- Graduation liquidity ratio and asset pair.
- Liquidity lock or ownership policy.
- Failed-transition retry, cancellation and refund rules.
- Anti-bot and fair-launch controls.

These parameters must be simulated against small and large buys, sells, volatile trading, low liquidity, rounding boundaries, failed pool creation and adversarial transaction ordering before deployment.

### 10.6 Required testing and review

- Property and invariant tests for supply conservation and reserve solvency.
- Buy/sell round-trip and rounding tests.
- Boundary tests immediately below, at and above the graduation threshold.
- Tests for repeated graduation calls, reentrancy, slippage, front-running / transaction ordering and malicious token behaviour.
- Failure injection for pool creation and liquidity transfer.
- Independent security review before any real-value launch.



## 11. Token creation supply model

**Selected direction:** Offer both recommended supply presets and creator-entered custom supply, subject to published protocol limits.

### 11.1 Creator experience

At launch creation, the interface should offer:
- Recommended supply presets (the exact preset values remain to be selected).
- A custom total-supply field.
- A clear display of the smallest token unit and decimal precision.
- A supply-allocation preview showing curve inventory, creator allocation, community allocation, liquidity allocation and any vesting allocations.
- A confirmation screen that explains whether supply is fixed or whether any minting authority remains.

### 11.2 Protocol rules

- The protocol must enforce a configurable maximum and minimum supply. These values are not yet decided and must be chosen after testing and economic review.
- Use safe integer arithmetic and explicit decimal handling; never use floating-point arithmetic for on-chain token amounts.
- Default token precision should be consistent across the launchpad unless a different precision is explicitly supported and clearly displayed. The native CODEX asset's selected 18 decimals do not automatically force every launched token to use 18 decimals.
- The default launch model should mint the declared total supply at creation and disable further minting. If a future token template permits ongoing minting, its authority, cap, schedule and controller must be disclosed before launch and visible on the token page.
- Token supply and allocation must reconcile exactly: curve inventory + creator allocation + community allocation + vesting + liquidity allocation + any other declared allocation must equal total supply.
- Tokens reserved for the bonding curve must not be confused with tokens already sold or held by buyers.
- Creator allocations and vesting schedules must be public and enforced on-chain where applicable.
- Supply presets are convenience choices, not endorsements or guarantees of token value.

### 11.3 User interface requirements

The creation form should show:
1. Token name and symbol.
2. Description, logo and project links.
3. Total supply preset or custom amount.
4. Decimal precision.
5. Allocation breakdown and recipient addresses.
6. Whether additional minting is possible.
7. Bonding-curve configuration and fees.
8. Graduation conditions and liquidity policy.
9. A human-readable summary of all irreversible settings before the creator signs.

The UI must explain that a large total supply does not by itself make a token cheap, valuable, safe or likely to succeed.

### 11.4 Open decisions before implementation

- Minimum and maximum custom supply.
- Exact preset supply choices.
- Default token decimals and whether creators may choose alternatives.
- Standard allocation templates and permitted creator allocation ranges.
- Whether any explicitly disclosed mintable token template will be supported.
- Creator vesting options and enforcement.
- Token metadata storage and update policy.

### 11.5 Tests

- Supply and allocation conservation at creation.
- Boundary tests for minimum, maximum and invalid custom supplies.
- Decimal conversion, rounding and overflow tests.
- Proof that fixed-supply tokens cannot be minted beyond their declared supply.
- Vesting release and unauthorized-transfer tests where vesting is used.
- Tests that the UI summary exactly matches the on-chain configuration.


## 12. Complete token lifecycle and launchpad operating rules

This section defines the intended lifecycle from token creation through post-graduation trading. It is a product and protocol specification, not deployed functionality.

### 12.1 Launch types

The launchpad should support three launch configurations using the same underlying token and bonding-curve engine:

- **Fair Launch:** No special creator or private-sale allocation by default. All curve inventory is offered under the published curve rules.
- **Community Launch:** A declared portion is reserved for a disclosed community distribution. Eligibility, claim window, allocation method and unclaimed-token handling must be published before launch.
- **Creator Launch:** A declared creator allocation is permitted. The amount, recipient and any vesting schedule must be visible before launch. Where vesting is promised, it must be enforced by on-chain logic rather than a website promise.

Launch type is a configuration and disclosure choice, not a separate consensus system. Any allocation outside the curve must be deducted from total supply at creation and accounted for exactly once.

### 12.2 State machine

Each launch follows explicit on-chain states:

1. **Draft:** Creator prepares metadata and launch settings. No public trading is possible.
2. **Review-ready:** Required fields and configuration validations pass. This is a technical validation state, not an endorsement or guarantee of legitimacy.
3. **Created:** Token and immutable launch configuration are deployed or registered on-chain.
4. **Live:** Bonding-curve buys and sells are enabled under the published rules.
5. **Graduation-pending:** Objective threshold reached; ordinary curve trading is stopped while preflight checks run.
6. **Graduated:** Liquidity transition succeeded, pool details are recorded, and curve trading is permanently closed.
7. **Paused:** A narrowly scoped safety condition prevents specified actions. The reason and affected actions must be visible.
8. **Cancelled / Refunding:** Only available under predefined conditions before irreversible trading or liquidity transition. Refund rules and deadlines must be specified in advance.

Transitions must be deterministic and validated on-chain. The frontend must never display a state that is not supported by chain data.

### 12.3 Creation and launch transaction

The creator reviews and signs a single configuration summary containing:
- Token identity and metadata reference.
- Total supply and decimals.
- Fixed-supply or explicitly disclosed minting policy.
- Allocation table and recipient addresses.
- Launch type and any community distribution rules.
- Bonding-curve version and parameters.
- Fee schedule and fee recipients.
- Graduation condition.
- Liquidity pair, seeding amount and ownership/lock policy.
- Any vesting schedule and privileged permissions.

The protocol validates supply limits, allocation conservation, valid addresses, parameter bounds and required fee payment before creating the launch. Any metadata stored off-chain must use a content-addressed reference where practical; critical economic rules must remain on-chain and must not depend on mutable website content.

### 12.4 Trading rules

- Users submit buys and sells with minimum-output / maximum-input bounds and transaction expiry protection.
- The contract or chain module calculates quotes and execution using the same versioned deterministic formula.
- Fees and reserve changes are accounted for atomically with the trade.
- Failed trades must revert without partially changing balances or accounting.
- The UI displays estimated output, price impact, fees, slippage and current launch state before signature.
- The token page distinguishes total supply, circulating supply, curve inventory, creator/community allocations, reserve balances and liquidity-pool balances.
- Market capitalisation figures must disclose the price source and supply basis used; the interface must not present a misleading fully diluted or circulating figure as the other.

### 12.5 Graduation and post-graduation

When the configured objective threshold is reached, the launch enters Graduation-pending. The protocol checks all preconditions, executes the configured liquidity transition and records the resulting pool and amounts. If a check or external pool operation fails, the system follows the documented retry or recovery path without pretending that graduation succeeded.

After graduation:
- Curve buys and sells remain closed.
- The launch page links to the recorded pool and shows the final transition amounts.
- Pool liquidity ownership, lock or withdrawal rules remain visible.
- Any further trading takes place through the supported pool/DEX integration.
- The token's supply and minting permissions remain governed by its original token rules.
- Graduation is not represented as a guarantee of price, demand or liquidity depth.

### 12.6 Safety, abuse resistance and transparency

Before mainnet, the design must include:
- Rate limits or spam controls for token creation that do not create arbitrary hidden approval powers.
- Clear metadata and impersonation reporting processes.
- Public disclosure of creator-controlled permissions and allocations.
- Protection against reentrancy, arithmetic errors, unsafe external calls and transaction-ordering manipulation.
- A defined emergency pause scope, authority, monitoring and unpause process, if a pause mechanism is adopted.
- Public event logs for creation, allocation, trading, fee collection, state transitions, graduation and any pause.
- A clear distinction between protocol verification and endorsement of a project's claims.

No automated review badge should imply that a token is safe, audited or guaranteed to be legitimate unless a specific verifiable review has actually occurred.

### 12.7 Open decisions before implementation

- Exact community distribution mechanism and eligibility rules.
- Whether a launch can be cancelled after creation, and under which conditions.
- Creation fee and anti-spam policy.
- Metadata storage and update permissions.
- Emergency pause governance and limits.
- DEX/pool implementation and liquidity custody model.
- Market-cap and circulating-supply definitions.
- Reporting, moderation and abuse-response workflow.

### 12.8 Acceptance tests

- Every allowed and disallowed state transition.
- Creation with valid and invalid supply/allocation configurations.
- Fair, Community and Creator launch allocation accounting.
- Buy/sell execution, slippage, fee and reserve invariants.
- Pause, retry, cancellation and refund boundaries.
- Graduation success and injected failure scenarios.
- Post-graduation curve closure and correct pool recording.
- UI state and displayed balances match canonical on-chain state.


## 13. Wallet architecture — native wallet and external wallet support

**Selected direction:** CODEX will support both a built-in wallet experience and compatible external wallets. Both must interact with the same chain rules and transaction interfaces.

### 13.1 Built-in wallet

The built-in wallet should provide:
- Wallet creation and import.
- Secure recovery-phrase display and backup confirmation.
- Account addresses and QR-based receive flow.
- CODEX and supported token balances.
- Send flow with recipient, amount, network fee and final confirmation.
- Transaction history with pending, successful and failed states.
- Launchpad connection for token creation, buying and selling.
- Network status and chain identity display.

The first implementation should be a self-custody wallet. The project must not receive, store or transmit users' recovery phrases or private keys to its servers. Key generation, signing and encryption should happen locally in the user's device/browser using reviewed libraries and established standards. Avoid inventing cryptography.

### 13.2 External wallet compatibility

The chain should expose documented, standard interfaces for external wallets. If the selected chain stack supports EVM compatibility, support common EVM wallet connection standards such as injected providers and WalletConnect where compatible and maintained. MetaMask is an example, not a mandatory exclusive wallet.

The launchpad must verify the connected chain ID, account address and transaction target before requesting signatures. It must never silently switch networks or ask users to paste seed phrases/private keys.

### 13.3 Shared transaction experience

Both wallet paths should support the same user-facing operations:
- Connect or select account.
- Read balances and token metadata.
- Estimate network fees.
- Review recipient, amount, contract/action and expected effects.
- Sign locally in the wallet.
- Submit the signed transaction.
- Track confirmation and finality using canonical chain data.

A wallet connection does not itself authorize a transaction. Each value-moving action requires an explicit transaction review and signature.

### 13.4 Security and recovery requirements

- Never store plaintext private keys or recovery phrases in application databases, analytics, logs or support tools.
- Use established key derivation, encryption and signing libraries; independently review dependencies and implementation.
- Warn users that losing their recovery phrase may permanently lose access and that anyone who obtains it can control the wallet.
- Provide a clear phishing warning and show the verified CODEX network identity.
- Do not offer a hidden administrator reset or recovery backdoor for self-custody accounts.
- Use hardware-backed protections where supported, without making them mandatory for initial access.
- Test malicious websites, fake tokens, wrong-chain connections, address substitution, replay protection and transaction simulation/decoding.

### 13.5 Mobile-first design

The wallet and launchpad must work in modern mobile browsers. A progressive web app may be evaluated, but installability must not be confused with secure key custody. Smartphone users should not need Termux or node software to create a wallet, hold tokens or use the launchpad.

### 13.6 Open decisions before implementation

- Final chain account/address format and signing algorithms.
- EVM compatibility and supported wallet standards after stack validation.
- Whether to ship a browser extension, mobile app or responsive web wallet first.
- Recovery phrase standard and supported import formats.
- Hardware-wallet support.
- Transaction simulation and token-risk warnings.
- WalletConnect and external-wallet integration versions.

### 13.7 Acceptance tests

- Wallet creation/import and recovery on supported browsers.
- Key material never leaves the client during self-custody operations.
- Send/receive, fee estimation and transaction status.
- Wrong-chain and unsupported-network rejection.
- External-wallet connection and explicit signature flows.
- Token creation and bonding-curve buy/sell through both wallet paths.
- Phishing, malicious metadata, address substitution and replay-protection tests.
- Accessibility and responsive behaviour on common mobile screen sizes.


## 14. Public block explorer

**Selected direction:** The CODEX block explorer is public and read-only for visitors. No account or wallet connection is required to inspect public chain data. Connecting a wallet is only needed when a user chooses an action that requires signing.

### 14.1 Public explorer sections

- **Network overview:** chain identity, current height, latest block time, validator participation, transaction throughput and other metrics with clear definitions.
- **Blocks:** block height, hash, timestamp, proposer, transaction count and links to transactions.
- **Transactions:** transaction hash, status, block, sender/recipient where applicable, fee, execution result and decoded action when reliable.
- **Addresses:** public address, native CODEX balance, token balances, transaction history and relevant staking activity.
- **Tokens:** token name, symbol, verified metadata status, total supply, decimals, holder count and disclosed minting permissions.
- **Launchpad:** launch type, creator address, supply/allocation, curve state, trades, fees, graduation progress and recorded pool details.
- **Validators:** validator identity, voting power, commission, status, uptime/participation metrics and public staking information.
- **Network statistics:** historical charts and aggregates with methodology and time range clearly stated.

### 14.2 Data integrity and indexing

- The explorer reads canonical data from the CODEX chain and a separately operated indexer.
- The indexer is a derived read model, not the authority for balances or transaction validity.
- Important details should link to the underlying block, transaction or state query.
- The explorer must distinguish confirmed/finalized data from pending or indexer-delayed data.
- Show the last indexed block and a clear degraded/stale-data warning if the indexer falls behind.
- Reconcile indexed balances and events against canonical chain state; provide re-indexing and recovery procedures.
- Never fabricate missing fields or display estimated values as confirmed chain facts.

### 14.3 Privacy and safe display

- Public blockchain data is public; do not promise transaction anonymity.
- Do not expose off-chain personal information, private keys, recovery phrases or private account data.
- Treat token names, logos, descriptions and external links as untrusted user-supplied content.
- Sanitize metadata and external links to prevent script injection, phishing and malicious redirects.
- Clearly label unverified tokens and projects. Explorer inclusion is not endorsement, audit or safety certification.
- Avoid exposing unnecessary IP addresses or operational details of node operators.

### 14.4 Search and navigation

The explorer should support lookup by:
- Block height or block hash.
- Transaction hash.
- Wallet address.
- Token address or token identifier.
- Validator identity.

Search must validate input formats, rate-limit abusive traffic and return clear not-found or unsupported-network responses.

### 14.5 Mobile and accessibility

The explorer must be responsive on phones, tablets and desktop browsers. Tables should remain readable on small screens, with concise summaries and expandable technical details. Key values should be copyable, and pages should provide accessible labels and status text.

### 14.6 Open decisions before implementation

- Indexer technology and data store.
- Public RPC provider topology and rate limits.
- Finality terminology and confirmation display.
- Historical data retention and archival strategy.
- Metrics definitions and chart intervals.
- Token metadata verification process.
- Explorer deployment, caching and abuse protection.

### 14.7 Acceptance tests

- Search and resolve valid blocks, transactions, addresses, tokens and validators.
- Correct not-found and malformed-input behaviour.
- Cross-check balances and transaction data against canonical chain queries.
- Detect and display indexer lag, outages and re-indexing.
- Correct pending, failed and finalized status display.
- Sanitize hostile token metadata and links.
- Verify no account is required for public read-only browsing.
- Responsive and accessibility tests across supported devices.


## 15. Validator and consensus architecture

**Goal:** Open, independently operated validation under transparent protocol rules. Anyone may run a non-validating full node. Any operator may seek active validator status by meeting published technical, security and economic requirements. The initial 5–10 founding operators are a testnet cohort, not a permanent or privileged mainnet committee.

### 15.1 Node roles

- **Full node:** Stores and verifies chain data and serves read requests. It does not necessarily have voting power in consensus.
- **Validator:** Runs a consensus node, signs consensus messages with its own validator key and participates in block agreement while in the active set.
- **Delegator:** Assigns stake to a validator under protocol rules without handing over their wallet recovery phrase or validator signing key.
- **Infrastructure / RPC operator:** Provides public or private access endpoints and indexing services; this role does not automatically grant consensus voting power.

A smartphone may access the dashboard, approve ordinary wallet transactions and receive alerts. It is not the expected host for a production consensus node. CODEX onboarding must not require Termux or node software on a phone.

### 15.2 Consensus behaviour

The candidate consensus direction remains CometBFT-style Byzantine fault-tolerant proof-of-stake, subject to stack validation. In such a design:
- Validators propose and vote on blocks according to deterministic protocol rules.
- A block is committed when the consensus protocol's required voting-power threshold is met.
- Voting power is derived from the chain's staking rules, not a private admin list.
- Validator signing keys must be independently controlled and protected.
- The protocol must define how the network behaves when too many validators are offline or the voting threshold cannot be reached.
- Safety and liveness assumptions, including the consequences of concentrated voting power, must be documented.

Exact consensus parameters, block timing, active-set size, voting-power caps and minimum stake are intentionally not fixed in this draft.

### 15.3 Validator admission and active set

- Anyone can download, run and verify a full node using documented releases.
- Validator candidates register on-chain and satisfy published protocol requirements.
- If the active validator set is capped, selection and rotation must be deterministic and publicly inspectable, for example by eligible bonded voting power subject to any adopted concentration limits.
- Admission must not depend on undisclosed founder approval.
- Any identity, commission, self-delegation, minimum stake or hardware requirements must be published before mainnet.
- The protocol should make validator status, voting power, commission and performance metrics publicly inspectable.

### 15.4 Staking and delegation

The staking model must define:
- How CODEX is bonded and unbonded.
- Unbonding delay and whether bonded funds are unavailable during that period.
- Validator self-bond requirements, if any.
- Delegation and redelegation rules.
- Validator commission limits and change rules.
- Reward calculation, distribution frequency and compounding behaviour.
- What happens to delegations when a validator leaves the active set or becomes jailed.
- User-facing warnings that staking and delegation carry protocol, slashing, liquidity and validator-performance risks.

Delegation does not transfer custody of a delegator's wallet keys to the validator. The validator cannot spend delegated funds as if they were its own.

### 15.5 Downtime, double-signing and slashing

The protocol must distinguish recoverable downtime from provable consensus faults:
- Downtime penalties, if any, should be proportional and based on a published measurement window and threshold.
- Double-signing or conflicting consensus signatures require clear evidence rules and a defined penalty process.
- Jailing, unjailing and appeal or governance review procedures must be documented.
- Slashing must never be triggered by an opaque administrator decision.
- Signing-key rotation and secure backup procedures must prevent accidental double-signing.
- Testnet penalties must be clearly labelled as testnet-only and have no promised monetary value.

Exact penalty rates, evidence windows, downtime thresholds and unjail conditions remain open pending implementation and security review.

### 15.6 Rewards and network treasury

No reward percentages are fixed by this specification. Before mainnet, the protocol must publish:
- Which fees are collected and which transactions pay them.
- Whether fees are distributed to validators, delegators, treasury or burned.
- Whether block issuance exists, its schedule and maximum supply implications.
- Validator reward weighting and commission calculation.
- Treasury custody, spending authority, reporting and governance.
- How rewards behave when blocks are not produced or validators are ineligible.

Rewards are not guaranteed income. At low network usage, fee revenue may be low or zero. Any issuance is an economic dilution decision and must be disclosed and modelled.

### 15.7 Decentralization and operational resilience

- Encourage independent operators across different providers, regions and network paths.
- Monitor voting-power concentration and publish concentration metrics.
- Avoid a single cloud provider, RPC provider, key custodian or project-controlled signing service becoming a critical point of failure.
- Operators control their own validator keys; the project must not collect private signing keys.
- Provide documented upgrade, snapshot, backup, restore and incident procedures.
- Mobile dashboards provide visibility and safe management workflows, not remote custody of validator keys.
- Public RPC and explorer services should be replaceable and should not be required for consensus correctness.

### 15.8 Governance and upgrades

The design must specify how protocol upgrades are proposed, reviewed, scheduled and activated. Emergency procedures must be narrow, transparent and auditable. Governance power, proposal deposits, voting periods, quorum, thresholds, veto rules and treasury authority remain open decisions. A founder-only upgrade key or hidden override is not an acceptable permanent governance model.

### 15.9 Founding testnet operator programme

The first 5–10 interested people form an initial testnet cohort:
1. Register operator contact and technical capability.
2. Complete key-safety and node-operation training.
3. Run nodes on suitable computers or donated/volunteer servers.
4. Use the mobile dashboard for status, alerts and governance visibility.
5. Practise upgrades, downtime recovery, backup restoration and key rotation.
6. Report bugs and performance results.
7. Publish transparent testnet participation records.

Testnet participation does not guarantee mainnet validator admission, token allocations, airdrops or monetary rewards.

### 15.10 Open decisions before implementation

- Final consensus engine and supported release.
- Staking module and active validator-set selection.
- Minimum stake, self-bond and any voting-power concentration limits.
- Block timing, evidence parameters and finality presentation.
- Unbonding duration and redelegation rules.
- Downtime and double-signing penalties.
- Issuance, transaction-fee split and treasury policy.
- Governance and upgrade authority.
- Minimum hardware, network and operational requirements.

### 15.11 Acceptance tests

- Reproducible multi-validator local network.
- Block production and commit under normal operation.
- Correct behaviour when validators disconnect and reconnect.
- Consensus safety tests under partitions and adversarial voting scenarios.
- Staking, delegation, unbonding and reward accounting invariants.
- Downtime, double-signing evidence, jailing and unjailing tests.
- Validator key backup, rotation and recovery procedures.
- Active-set changes and voting-power concentration monitoring.
- Upgrade coordination and rollback/recovery procedures.
- Public dashboard data reconciles with canonical chain state.


## 16. Backend-first delivery and portable data architecture

**Binding project requirement:** Build and validate the blockchain, backend services and data layer before developing native mobile or desktop applications. Applications are a later delivery phase and must consume stable, documented backend APIs. Do not make the core system dependent on a particular app.

**Portability requirement:** CODEX must be able to migrate its off-chain databases and supporting services between hosting providers or to self-managed infrastructure without redesigning the application.

### 16.1 Separate canonical blockchain state from off-chain data

- Consensus-critical balances, token ownership, staking, governance and launchpad state must live in the blockchain's canonical state and be validated by the chain.
- PostgreSQL is for off-chain application data, search/indexing, analytics, user preferences, operational records and other data that does not define consensus truth.
- The indexer is a derived read model. It must be possible to rebuild it from chain history or a documented snapshot plus subsequent events.
- Never treat an editable database row as authority to change a user's on-chain balance or transaction outcome.

### 16.2 Portable database baseline

Use PostgreSQL as the initial relational database candidate, subject to stack validation. Keep the schema and queries portable:
- Prefer standard PostgreSQL features and documented SQL.
- Keep schema changes in version-controlled, ordered migration files.
- Avoid making core business logic depend on proprietary managed-database functions or vendor-only extensions.
- Keep database credentials and connection settings in environment configuration, never committed to source control.
- Document supported PostgreSQL versions and extension dependencies.
- Provide repeatable export, restore and migration procedures.

### 16.3 Service boundaries and APIs

- Blockchain node, indexer, API/backend, launchpad website and later mobile/desktop apps must have clear service boundaries.
- Publish versioned API contracts and stable identifiers.
- Applications must not connect directly to internal database tables.
- Keep business rules in backend services or on-chain modules/contracts as appropriate, not duplicated across each client application.
- Build authentication and authorization so they can be reused by future clients without tying identity to one app.

### 16.4 Migration, backup and recovery

- Maintain automated database backups and regularly test restoration.
- Support logical exports in standard formats and documented full backups.
- Test migration to a clean PostgreSQL instance and to a different hosting provider.
- Define retention, encryption, access control and recovery objectives before production.
- Store large files and user-uploaded media using an object-storage interface with an exportable, S3-compatible option where practical; keep references and metadata in PostgreSQL.
- Keep infrastructure configuration, deployment instructions and secrets-management procedures documented separately from application data.
- Never claim a backup is valid until restoration has been tested.

### 16.5 Later application delivery

The initial delivery order is:
1. Chain and reproducible local network.
2. Core protocol modules and contracts.
3. Backend APIs, PostgreSQL schema, indexer and data migration tooling.
4. Operational monitoring, backup and restore tests.
5. Web applications and public explorer.
6. Mobile and desktop apps later, reusing the same APIs and backend.

The later apps must not require a database redesign or a separate copy of core business logic.

### 16.6 Portability acceptance tests

- Export all off-chain application data to documented formats.
- Restore a backup into a clean PostgreSQL instance.
- Apply all migrations from an empty database.
- Move the backend to a second provider or self-managed test environment using configuration changes and documented procedures.
- Rebuild indexer read models from canonical chain data.
- Verify applications continue working through the documented API after migration.
- Confirm no provider-specific service is an undocumented single point of failure.


## 17. Native CODEX monetary model — controlled issuance

**Decision approved:** CODEX will launch with an initial supply of 1,000,000,000 CODEX and use controlled additional issuance subject to a hard maximum lifetime supply. The maximum cap, allocation percentages and issuance schedule are deliberately still open and must be modelled before implementation.

### 17.1 Supply principles
- Initial supply: 1,000,000,000 CODEX.
- Decimal precision: 18.
- Additional issuance may occur only through transparent, deterministic protocol rules.
- Total supply must never exceed a hard maximum lifetime cap once that cap is approved and encoded.
- No founder, administrator, validator or treasury operator may have unrestricted mint authority.
- Governance-controlled monetary parameters must have explicit bounds, public proposals, timelocks and on-chain records; governance must not bypass the hard cap.
- Supply accounting must distinguish initial allocation, newly issued amounts, burned amounts and circulating supply.

### 17.2 Potential issuance purposes
Subject to economic modelling, new issuance may support validator and delegator security rewards and, if approved, defined community or ecosystem incentives. Issuance is not guaranteed income; rewards must follow a published schedule and sustainability requirements.

### 17.3 Fees and treasury separation
- Transaction fees and newly issued rewards are separate sources and must be reported separately.
- Fee allocation to validators, treasury, burn or community must be specified before launch.
- Treasury funds must be transparently accounted for and subject to published spending and governance controls.
- The same CODEX units must never be counted simultaneously as curve reserves, liquidity, treasury funds or rewards.
- The protocol must expose verifiable total-supply and issuance accounting.

### 17.4 Open economic decisions
Do not hard-code or advertise final values until research, scenario modelling and review are complete: maximum lifetime supply; initial allocation categories and percentages; vesting and unlock schedules; validator/delegator reward formula and issuance rate; fee split and burn policy; issuance changes over time; governance authority and parameter bounds.

### 17.5 Required economic and security tests
- Initial allocations sum exactly to the initial supply.
- Issuance cannot exceed the maximum lifetime cap.
- Unauthorized accounts cannot mint or alter supply.
- Reward and fee accounting reconcile exactly.
- Burns, vesting, unlocks and transfers preserve supply invariants.
- Boundary, rounding and overflow tests cover monetary calculations.
- Economic simulations test low, medium and high network activity, validator participation, fee revenue and adverse market conditions.
- Independent review is required before mainnet monetary parameters are finalized.


## 18. Founder and core-team allocation — design decision

**Decision approved:** The initial 1,000,000,000 CODEX supply may include a disclosed allocation for the founder and core contributors. This allocation must be subject to a transparent, on-chain vesting schedule and must not be immediately transferable in full.

The allocation size, eligible recipients, vesting start, cliff, duration, release frequency and treatment of contributors who leave the project remain open. They must be modelled and publicly disclosed before genesis parameters are finalized.

Requirements:
- The allocation and vesting contract or protocol mechanism must be publicly inspectable.
- Vesting releases must be deterministic and independently verifiable.
- No private administrator override may accelerate releases.
- Unvested balances must not be presented as circulating supply.
- The initial allocation categories must sum exactly to 1,000,000,000 CODEX.
- The team allocation must be evaluated alongside validator security, community, ecosystem, treasury and liquidity needs; no percentage is approved yet.


## 19. Scheduled issuance halving

**Decision approved:** CODEX will use a Bitcoin-style halving mechanism for its protocol-defined block/validator reward issuance.

The halving reduces the amount of newly issued CODEX allocated as protocol rewards at predetermined intervals. It does **not** halve existing balances, token supply, transaction fees, or the maximum lifetime supply.

Requirements:
- Halving rules must be deterministic, public and enforced by consensus; no administrator may change them unilaterally.
- The schedule must be defined by a protocol milestone (for example, a fixed number of blocks or another precisely specified chain measure), not an informal calendar announcement.
- The initial reward, halving interval, number of halvings and final reward/issuance behavior remain undecided.
- Issuance must stop at the hard maximum lifetime supply. The halving schedule must never permit the cap to be exceeded.
- If rewards become too small to represent at 18 decimal places, the protocol must define deterministic rounding and the final issuance behavior.
- Transaction fees are accounted for separately and are not automatically halved.
- Economic simulations must test validator incentives and network security as issuance declines, including the possibility that transaction fees may not be sufficient to support validators.


## 20. Halving trigger: block-based schedule

**Decision approved:** CODEX issuance halvings will be triggered by block height, not by calendar dates.

The protocol will define a fixed number of blocks between halving events. When the chain reaches each scheduled halving height, the protocol-defined block reward is reduced by 50%.

The exact starting block reward and number of blocks per halving period remain open. The final specification must also define rounding, minimum reward, maximum supply enforcement and the behavior when the reward reaches zero. Block production time may vary, so calendar estimates are informational only; block height is authoritative.


## 21. Halving interval target

**Decision approved:** CODEX will target one issuance halving approximately every four years.

The halving is still triggered by block height, not by the calendar. The protocol must calculate the block interval from the target block production time and the four-year target, then define the exact integer block count in the genesis/protocol parameters. The target block time and exact halving block count remain to be finalized alongside consensus configuration. Calendar dates are estimates only; the scheduled block height is authoritative.


## 22. Initial block reward

**Decision approved:** The initial protocol-defined block reward is 10 CODEX per block.

This is the total newly issued block reward for a block, not 10 CODEX paid separately to every validator. The protocol's validator/delegator distribution rules, commission treatment and any community or treasury share remain to be designed.

At each scheduled halving, the block reward is reduced by 50%. With 18 decimal places, the protocol can represent fractional rewards such as 5, 2.5, 1.25 and 0.625 CODEX. Exact rounding rules for later halvings must be deterministic.

The initial reward is approved as a parameter, but the full issuance schedule must still be simulated against the lifetime supply cap and the target four-year halving interval before genesis parameters are finalized.


## 23. Validator and delegator block-reward distribution — proposed baseline

**Proposed baseline for economic simulation; not yet a genesis parameter:** Allocate 100% of each block's newly issued reward to the staking reward pool. Distribute it proportionally according to eligible bonded voting stake over the applicable reward period. A validator's commission is taken from the delegator-attributable portion according to the commission rate that the validator publicly registered on-chain.

Rules:
- The 10 CODEX initial reward is the total pool for the block, not a payment to each validator.
- The protocol must prevent the same stake from earning twice for the same block.
- Inactive, jailed or otherwise ineligible validators do not earn rewards for periods in which protocol rules make them ineligible.
- Validator self-bond and delegator rewards must be separately visible.
- Commission changes must follow published limits, notice periods and on-chain records.
- Rewards accrue only when the chain commits blocks under consensus rules; no guaranteed daily or annual return is promised.
- Exact reward accounting, rounding, commission bounds and treatment of missed blocks must be implemented and tested before mainnet.

## 24. Maximum lifetime supply and issuance simulation

**Working cap proposal:** 2,000,000,000 CODEX maximum lifetime supply, including the 1,000,000,000 genesis supply and all future issuance. The cap is a hard protocol ceiling, not a target that must be fully issued. No governance action or privileged key may exceed it.

Illustrative model only:
- Initial reward: 10 CODEX per block.
- Halving target: every four years, triggered by block height.
- Assumed average block interval for calculation: 5 seconds.
- Approximate blocks per four-year period: 25,228,800.
- Approximate total geometric issuance if the 10-CODEX reward is paid for each block and halves every period indefinitely: 504,576,000 CODEX.
- Approximate total supply after that theoretical issuance: 1,504,576,000 CODEX, below the proposed 2-billion cap.

This is a mathematical illustration, not a forecast or final guarantee. Actual issuance depends on the chosen consensus block interval, skipped/committed blocks, reward eligibility, integer rounding and the precise reward schedule. The protocol must stop issuance at the cap even if the scheduled reward would otherwise continue. Before genesis, run a reference implementation that calculates every epoch and proves the cap cannot be exceeded.

The four-year schedule must be converted into an exact integer block interval only after the target block time is selected and measured on testnet. The 5-second assumption above is not yet an approved consensus setting.

## 25. Transaction fees and treasury — proposed policy for simulation

Keep transaction fees separate from newly issued block rewards. The initial simulation should compare at least these fee policies rather than silently hard-code one:
- fees distributed to eligible validators and delegators;
- a defined treasury share for independently governed ecosystem/security costs;
- an optional burn component only if its long-term security and sustainability effects are modelled.

No fee percentage, burn rate or treasury spending authority is approved by this section. The recommended starting comparison is 80% to staking rewards and 20% to a governed treasury, against alternatives including 100% to staking rewards. All fee flows must be visible on-chain and reconcile exactly. Treasury spending must require public proposals, transparent voting and auditable execution; no founder-only withdrawal key.

## 26. Monetary safety invariants

The implementation must enforce:
1. Genesis allocations sum exactly to 1,000,000,000 CODEX.
2. Total supply at any height is never greater than 2,000,000,000 CODEX if the proposed cap is approved.
3. Issuance at each halving height follows the exact deterministic schedule.
4. A block reward is minted at most once for a committed block.
5. Rewards are distributed only to eligible participants and cannot be claimed twice.
6. Fees, issuance, burns, vesting releases and transfers are distinct ledger events.
7. All monetary calculations use integer base units at 18 decimal precision; no floating-point arithmetic is permitted.
8. Rounding dust is handled by a deterministic rule and cannot accumulate into an unaccounted mint.
9. No administrator or emergency function can bypass the supply cap or seize user balances.
10. Independent tests reproduce total issuance from genesis through arbitrary block heights.

## 27. Economic review checklist before genesis

Before mainnet parameters are locked:
- Simulate low, expected and high block production and participation.
- Model validator operating costs and the effects of falling issuance.
- Model fee revenue at low, medium and high transaction activity; do not assume fees will cover costs at launch.
- Test concentration risks caused by stake delegation and validator commission.
- Publish the complete genesis allocation, team vesting and treasury controls.
- Publish the full reward-by-height schedule and a supply calculator.
- Obtain independent tokenomics and security review and publish the findings.
- Run a public testnet long enough to measure real block timing, node performance, missed blocks and operational burden.

## 28. Remaining decisions and implementation gates

The following are not complete merely because this architecture document exists:
- Genesis allocation percentages and recipient addresses, including the founder/team vesting amount and schedule.
- Exact consensus framework, supported release, target block time and validator-set parameters.
- Final halving block interval, reward rounding and cap enforcement implementation.
- Fee schedule and fee distribution policy.
- Governance voting, quorum, proposal deposit, timelock and upgrade process.
- Bonding-curve equation, reserve parameters, fees, graduation threshold and liquidity custody/lock rules.
- Token creation supply presets, limits, decimals and metadata policy.
- RPC, indexer, explorer, wallet and backend implementation details.
- Threat model, audits, deployment, monitoring, recovery and mainnet readiness.

These items must be resolved through explicit specification, simulations and tests. The architecture is a blueprint; it is not a deployed blockchain, audited protocol or functioning launchpad. No database needs to be provisioned at this architecture stage. The project should be notified when backend implementation reaches the point where persistent off-chain data is actually required, and the chosen database must remain exportable and migration-friendly.


## 29. Phase 1 technology evaluation — December 2026

This evaluation records the current preferred direction, not a claim that the software has been installed, compiled or tested.

### Preferred base architecture for a first local prototype

- **Blockchain application framework:** Cosmos SDK. It provides modular application logic for native balances, staking, governance and custom CODEX modules.
- **Consensus:** CometBFT, using only a Cosmos-published supported release family whose exact component versions are verified together.
- **Smart-contract compatibility:** Evaluate Cosmos EVM as a separate integration gate. It offers Ethereum JSON-RPC, Solidity and familiar EVM wallet compatibility, but its repository currently notes ongoing changes while code is audited and tested. Do not pin it into the prototype until the supported SDK/CometBFT/EVM combination is verified and a minimal build succeeds.
- **Launchpad implementation:** Keep the bonding-curve and graduation logic in a versioned, independently tested module or contract boundary. Choose native modules versus EVM contracts only after the EVM integration gate and security comparison.
- **Developer language/tooling:** Go for Cosmos SDK chain application work; Solidity/Foundry only if the EVM route passes compatibility and security validation.
- **Applications and APIs:** Defer frontend and mobile/desktop apps. Build stable backend APIs and an indexer after the local chain milestone.
- **Database:** Do not provision one for the initial chain prototype. Chain state is maintained by the blockchain node; PostgreSQL is only for later off-chain API/indexing needs.

### Why this direction is preferred

The CODEX requirements include native staking, transparent issuance, validator rewards, governance and custom protocol logic. Cosmos SDK plus CometBFT is a direct fit for an independently operated application-specific chain. Cosmos EVM could later provide EVM compatibility, but it is not a prerequisite for proving the first local chain.

Polkadot SDK remains a credible alternative, especially for teams comfortable with Rust and its runtime/pallet model. It would introduce a different development stack and does not by itself give CODEX the same direct EVM integration path. The project should not combine both frameworks in one chain.

### Version and security gate

Before pinning dependencies:
1. Read the canonical Cosmos supported release-family page.
2. Select a complete supported family, not individually guessed versions.
3. Confirm Cosmos EVM is in that family and review its current audit status, known issues and migration notes.
4. Confirm Go toolchain, operating-system and hardware requirements.
5. Build the smallest official example from a clean environment.
6. Record exact versions, checksums/commit references and reproducible build instructions.
7. Re-run CI and security checks before upgrading any component.

### First prototype acceptance criteria

The first CODEX local prototype must:
- Build from a clean checkout using documented commands.
- Initialize a local chain with a unique CODEX chain ID and native denomination.
- Start a single-node development network and produce blocks.
- Create test accounts and execute a native transfer.
- Query balances and block data through documented node interfaces.
- Stop and restart without losing committed state.
- Run automated tests in CI.

This single-node milestone proves basic chain execution only. It does not prove decentralization, validator security, production readiness, or the final CODEX monetary rules. A multi-validator local network follows after the basic prototype works.

### Development environment constraint

Compiling a blockchain node is resource-intensive and should be done on a suitable computer or hosted development environment, not forced onto a smartphone. A phone can be used to manage GitHub, read logs and monitor progress. Do not require Termux. Before choosing the build route, confirm whether a computer or an accessible hosted development environment is available.
