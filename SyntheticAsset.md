# Overview
Users can mint synthetic assets in the form of fToken (Flow Token), such as fEUR, fJPY, fXAU (Gold) etc to trade on underlying pricing fluctuation without actually owning the physical assets. These synthetic assets are over-collateralized using supported USD stable-coin such as aUSD ([Acala Dollar](https://acala.network/)). These synthetic assets can be used

* as the basis for margin trading protocol
* as general purpose stable-coin/currency for payments
* as a sore of value where holders can deposit it into money market to earn interest

# Guides
Below are simple guidelines for
1. check available liquidity pools to mint synthetic assets
2. mint fTokens
3. redeem fTokens
4. liquidate 
5. add more collaterals to a pool
6. withdraw some collaterals from a pool

Testnet available tokens

| Currency ID   | Symbol        | Description                                 |
| ------------- |:-------------:| -------------------------------------------:|
| 0             | LAMI          | Laminar network token for fees, rewards etc.|
| 1             | aUSD          | Acala USD stablecoin                        |
| 2             | fEUR          | EUR synthetic fToken                        |
| 3             | fJPY          | JPY synthetic fToken                        |

## Polkadot-UI User Guide
### 1. Check available liquidity pools
**Check Chain State of liquidityPool**
![Check](./img/checkpool.png)
Use `nextPoolId()` to know pools that are available.
Use `balance` to know how much liquidity the pool has. Note this includes the funds already used in collateral. 
Use `liquidityPoolOptions` to see details of 
- supported fToken
- additional collateral ratio in permill e.g. `10%` is input as `100000`, it is the extra amount of collateral the pool chip in to provide for price fluctuation
- bid and ask spread in permill, note this will be upgraded to pips in next version

**Used collaterals - Check Chain State of syntheticTokens**
![Check collateral](./img/checkcollateral.png)
Check `Chain State` for `syntheticTokens` module
Use `Positions` check funds used for collaterals for a particular pool and a particular fToken
Convert hex to decimal number, about 10 aUSD used as collateral. 

### 2. Mint fTokens
![Mint](./img/mint.png)
Use USD stablecoin as collateral to mint fEUR. 

### 3. Redeem fToken
![Redeem](./img/redeem.png)
Deposit fToken back to obtain USD stablecoin collateral. The price fluctuation in between time and spread taken by the pool would determine whether it is a profiting or losing trade. 

### 4. Liquidate
![Liquidate](./img/liquidate.png)
The `current collateral ratio` is re-calculated at every deposit/withdraw action with exchange rate at the time. If the `current collateral ratio` is below the `liquidation ratio` which is defined per fToken, then the liquidity pool is open for public liquidation incentivized by a monetary reward.

### 5. Add More Collateral to Pool
![Add Collateral](./img/depositliquidity.png)
Anyone can deposit more liquidity to a pool.

### 6. Withdraw Some Collateral from Pool
![Withdraw Collateral](./img/withdrawliq.png)
Only the pool owner can withdraw liquidity from the pool.

### 

## DApp UI User Guide (coming soon)

## SDK Guide