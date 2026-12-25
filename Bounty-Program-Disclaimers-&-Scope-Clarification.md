## Known Issues
### 1. Manipulation of global daily limits on `TimeLockStrategy`.

**Issue description:**

The global daily limits implemented in the code are susceptible to manipulation by an anyone, leading to inconvenience for legitimate users due to the time lock on any outgoing transfers. The system will remain in an undesired state until the smart contract owner intervenes.

**Possible solution:**

We are working on a more sophisticated strategy to decide the delay of a outgoing transfer.

### 2. The lack of support of fee on transfer tokens in `DefaultTimeLock`.

**Issue description:**

The agreement creation precedes the token transfer. If a fee on transfer tokens is used, then the amount of tokens transferred may be reduced (due to transfer fees) and become less than the amount specified in the agreement for claiming.

**Possible solution:**

We are aware of it and will carefully choose assets onboarding.

### 3. Changing the `rewardToken` during distribution in `RewardDistributor` is dangerous.

**Issue description:**

Alterations to the rewardToken in the middle of distribution, especially without verifying the congruence of decimals between the previous and the new token and ensuring price consistency, can lead to potential risks of excessive or insufficient rewards to distribution recipients.

**Possible solution:**

We expect the function `_setRewardToken` can only be set once, we prefer to keep some flexibility here.

### 4. Assets may be unexpectedly seized.

**Issue description:**

During liquidation, collateral may be seized even if the borrower has not entered the market with it. Such behavior is likely unexpected for the borrower.

**Possible solution:**

It is a feature to ensure the protocol's solvency.

### 5. Permit logic doesn't follow the ERC-2612 specification

**Issue description:**

The iToken uses a non-standard way to implement permit. It may cause compatibility issues when used in a third-party project.

**Possible solution:**

Prefer to keep it as it is.

### 6. Currently the ownership is ultimately controlled by a MultiSig.

**Issue description:**

The MultiSig decides the delay before an approved proposal is executed. The delay depends on urgency: bug fixes may be executed immediately. A 24-hour delay is not enforced on-chain.

**Possible solution:**
Prefer to keep it as it is.

### 7. Manipulation of iToken when `TotalSupply` is zero can lead to implicit minimum deposit amount and loss of user funds due to rounding errors

**Issue description:**

iToken contract could be manipulated when totalSupply is 0, leads to implicit minimum deposit amount and loss of user funds due to rounding errors.

The same applies when the attacker first mints the minimum supply of 10,000 share units and then donates the underlying asset to raise the exchange rate. The minimum supply does not remove this behavior. It makes it uneconomic: the donation has to be roughly 10,000 times the deposit being targeted.

**Possible solution:**

when new asset is deployed, make sure a small size will be deposited.

**Additional statement:**

projects like sUSX, sDF and vaults, etc—where the share value is determined by an exchange rate—have similar issues, so we won’t list them separately.

### 8. Debt ceiling bypass via floor division in segregation mode
A user can exceed the segregation mode debt ceiling by repeatedly borrowing amounts too small. While the issue does exist theoretically, the practical constraints like gas costs and collateral requirements are consistent with our own assessment that the risk to the protocol is minimal.

### 9. Interests don't accrue across all collaterals and borrowings in user's position, results in non-realtime equity check.
This represents an intentional design decision rather than a security vulnerability in two aspects:
1. balance gas cost during liquidation, accruing all markets on every borrow or liquidation would impose significant gas costs, especially for positions with multiple collaterals.
2. no realistic risk to Protocol Solvency, in practice, accrual occurs frequently through user interactions, keepers, or normal market activity, making the window for sustained insolvency negligible.

### 10. Debt ceiling for Segragated asset does not accrue interests
The debt ceiling is a limit on the principal borrowed rather than the total outstanding debt including interest due to:
1. Gas Efficiency: To update the debt ceiling counter with interest, the protocol would need to roll over the interest for every single borrower using that specific segregated collateral every time anyone interacts with it. This would be extremely expensive in terms of gas.
2. Definition of Exposure: The debt ceiling is designed to limit the origination of debt. It is a gatekeeper for how much initial capital can be pulled out against a risky asset. While interest grows the debt, the primary risk the protocol manages with this ceiling is the Bad Debt risk from the initial principal if the collateral's price crashes to zero.

**Additional statement:**

1. The counter is kept in units of the borrowed token (0.01 token per unit). It is not converted to USD through the oracle. It approximates USD because only stablecoins are intended to be borrowable in segregation mode.
2. Repayments are deducted in full, including the interest portion. The counter can therefore fall below the outstanding principal. Every position is still subject to the account equity check and liquidation.

### 11. iETH using transfer instead of call (same strategy in TimelockDelay funds claim)
Mainly for the purpose of re-entrancy protection, we will not introduce unnecessary changes that could create risks at this point.

### 12. USX is priced at a fixed $1 with no expiry

**Issue description:**

The oracle prices USX at a fixed $1 reference price. The price does not follow the secondary market, and the age of the last post does not make it invalid.

**Possible solution:**

This is intentional. USX trading volume is low, so a market price would be open to manipulation. The risk is handled by governance: DIP076 sunsets USX and sUSX on Unitus, and DIP079 reduces their LTV to zero (see Public References).

### 13. Composite price feeds report the newer timestamp of their two components

**Issue description:**

`TransitAggregator` combines two feeds and returns the newer of the two update times. An older component can remain in a composite price that passes the freshness check.

**Possible solution:**

The validity interval applies to the composite price, not to each feed separately. We accept the wider window and monitor feed availability. Per-feed validation may be considered as an additional safeguard.

### 14. Price validity intervals are longer than the feed heartbeat

**Issue description:**

A price is accepted until its validity interval ends. The interval is set per asset and includes a buffer on top of the Chainlink heartbeat, so an accepted price can lag the market.

**Possible solution:**

This is intentional. A strict heartbeat would suspend markets on minor network congestion or oracle delay.

### 15. An invalid price on any entered market blocks account operations

**Issue description:**

The account equity check requires a valid price for every market the account has entered, including markets with a zero balance. While any of these prices is invalid, redemption, borrowing, exiting a market and liquidation revert. Operations that depend on BLP eligibility can also revert.

**Possible solution:**

This is intentional, because solvency cannot be determined without valid prices. Repayment remains available. Zero-balance markets are not removed automatically; users should exit markets they no longer use.

### 16. A position can leave the liquidatable state by entering Supercharged Mode

**Issue description:**

An account that is liquidatable in normal mode can enter Supercharged Mode and stop being liquidatable.

**Possible solution:**

This is intentional. Entry requires zero shortfall under the borrow LTV of the target mode. The account's debt and collateral value do not change.

### 17. Liquidation parameters follow the seized collateral, not the borrower's mode

**Issue description:**

The close factor and liquidation incentive are taken from the collateral being seized. If a borrower in Supercharged Mode also holds collateral outside that mode, that collateral is liquidated under the default parameters.

**Possible solution:**

This is intentional and allows mixed positions. Collateral inside the mode keeps the parameters of that mode.

### 18. Interest is calculated from the cash balance at settlement

**Issue description:**

The borrow rate is computed from the market's cash balance when interest settles and is applied to the whole period since the last settlement. A direct transfer of the underlying asset to the iToken can change that rate.

**Possible solution:**

This is a known property of Compound-style markets. Any market interaction settles interest and resets the period. No economically viable attack on the deployed markets has been demonstrated.

### 19. Rounding differences in interest, debt and liquidation

**Issue description:**

Fixed-point math truncates. This can cause:
1. a small loss of interest or reserves when interest is settled very often, mainly in low-decimal markets.
2. a small gap between `totalBorrows` and the sum of individual borrow balances.
3. zero collateral seized for an extremely small liquidation repayment.

**Possible solution:**

Prefer to keep it as it is. The amounts are dust-level. Reports need to show a material loss.

### 20. A liquidation can revert if the debt is partly repaid first

**Issue description:**

Liquidators pass an exact repay amount, and the maximum is calculated from the current debt. A small repayment made just before a liquidation lowers the maximum and can make that liquidation revert.

**Possible solution:**

This is intentional. Liquidators choose the amount and manage this risk.

### 21. Bad debt is not written off automatically

**Issue description:**

When a position's debt exceeds its remaining collateral, the uncollectible debt stays in `totalBorrows`, keeps accruing interest and continues to count in the exchange rate.

**Possible solution:**

This is a known design limitation. The protocol has no automatic write-off mechanism.

### 22. BLP reward eligibility is not refreshed automatically

**Issue description:**

Reward eligibility is cached. Mint, redeem, borrow, repay, transfer and seize do not necessarily refresh it, so an account can keep an outdated status until a refresh.

**Possible solution:**

This is intentional, to avoid extra gas on every action. Anyone can refresh the eligibility of any account.

## Scope Clarification

### Active chains
The bounty program covers Mainnet and Conflux eSpace only. Arbitrum, Optimism, Polygon, BSC and Base are off-boarded: only withdraw, repay and liquidate remain available there, and reports on these deployments are out of scope.

### Contracts
Only active contracts listed on the [Deployments](https://github.com/UnitusLabs/Contracts/wiki/Deployments) page are in scope, unless marked out-of-scope there. The following are out of scope:

• Oracle V2 and `PriceOracleBand`, both deprecated. The current oracle is V3: https://github.com/UnitusLabs/Oracle

• Repository code that is not deployed or not used by a live market, including the LP, Curve, DODO, Uniswap V3 and AMM price models, `MSDS` and `vToken`

• Read-only helper contracts used for off-chain queries

• The legacy `RewardDistributor` and time-locked withdrawals, which are deprecated or not activated

• The Unitus website and front end

### Implementation contracts
Calling `initialize()` directly on an implementation contract does not change the storage of the protocol proxies. Reports based on this alone are not eligible.

### Proof of concept
A PoC must run against the deployed contracts on a private fork. A PoC that replaces protocol contracts or live dependencies with mocks is not sufficient if the deployed contracts behave differently.

## Declared Exceptions

The following categories are not eligible under this bounty program:

• Oracle manipulation that relies on external feeds beyond protocol’s direct control

• Attacks requiring governance/admin role compromise

• Attacks where any step depends on a privileged action, even if the attacker holds no privileged role. Examples: listing a market, changing parameters, upgrading contracts in the wrong order, replacing a reward distributor

• Malicious actions by privileged or whitelisted accounts

• Attacks requiring collusion with centralized infrastructure (RPC providers, validators, custodians, etc.)

• Attacks relying on extreme or unrealistic market conditions that cannot occur in practice (e.g., infinite liquidity, oracle returning 0 price permanently)

• Naming, code style and best-practice suggestions with no security impact

## Public / Out-of-Scope Issues

• Vulnerabilities that have been publicly disclosed, acknowledged, or patched prior to report submission

• Duplicated submissions — only the first valid report will be considered for bounty

## Public References

1. DIP076, sunsetting USX and sUSX on Unitus (passed January 2026): https://snapshot.org/#/s:dforcenet.eth/proposal/0xed2a28e9da44445e9c0be1919d6fa4f009742bc5400fdf3a6f0fad124297a5b4

2. DIP079, reducing the LTV of USX and sUSX to zero (passed March 2026): https://snapshot.org/#/s:dforcenet.eth/proposal/0x74b65a80e978de700bba1845669772c16963ecb44075b1699c37fecd19eeecb6

3. Debt ceiling rounding, related to issue 8: https://github.com/sherlock-audit/2025-01-aave-v3-3-judging/issues/155

4. Empty-market donation attack, related to issue 7: https://hacken.io/discover/onyx-protocol-hack/

## Final Interpretation

The protocol team reserves the right of final interpretation for:

• Determining issue validity

• Assigning severity levels

• Deciding reward amounts within the published bounty framework

## Public Audit Reports

1. https://github.com/dforce-network/documents/tree/master/audit_report/Lending

2. https://github.com/UnitusLabs/Contracts/tree/main/docs/audit

## Update History

• [2026-12-24]: added issues 12–22, the Scope Clarification section and public references; clarified issues 6, 7 and 10. Reports submitted before this date are assessed under the version published at the time of submission.