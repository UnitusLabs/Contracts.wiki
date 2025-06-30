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

**Possible solution:** 
Prefer to keep it as it is.

### 7. Manipulation of iToken when `TotalSupply` is zero can lead to implicit minimum deposit amount and loss of user funds due to rounding errors

**Issue description:** 

iToken contract could be manipulated when totalSupply is 0, leads to implicit minimum deposit amount and loss of user funds due to rounding errors.

**Possible solution:**

when new asset is deployed, make sure a small size will be deposited.

**Additional statement:**

projects like sUSX, sDF and vaults, etc—where the share value is determined by an exchange rate—have similar issues, so we won’t list them separately.

