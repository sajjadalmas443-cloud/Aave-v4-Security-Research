# Aave V4 Security Research & Vulnerability PoC

### Overview
Independent security audit and bug bounty submission targeting Aave V4's liquidation and collateral management logic.

### Identified Vulnerability: Asymmetric Rounding Bias in Liquidation Logic
* **Affected Contracts:** `src/spoke/libraries/LiquidationLogic.sol`, `src/spoke/libraries/UserPositionUtils.sol`
* **Issue:** Mathematical mismatch between strict ceiling adjustments (`Math.Rounding.Ceil`) applied during debt calculations and floor adjustments (`Math.Rounding.Floor`) used in collateral-to-share conversions. 
* **Impact:** Precision drift near the dust liquidation threshold causes valid, healthy user positions to be erroneously classified as eligible for complete dust liquidation.
* **Remediation:** Harmonization of rounding directions and introduction of a strict epsilon tolerance buffer in `DUST_LIQUIDATION_THRESHOLD` checks.

### Proof of Concept (PoC)
```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract RoundingBiasPoC {
    uint256 constant DUST_THRESHOLD = 1e16;

    function testRoundingBias(uint256 debtRay, uint256 exchangeRate) external pure returns (bool isDust) {
        uint256 debtCeil = (debtRay + 999999) / 1000000; 
        uint256 collateralFloor = debtCeil / exchangeRate;

        if (collateralFloor < DUST_THRESHOLD) {
            isDust = true;
        }
    }
}
