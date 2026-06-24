# FX VaR and Liquidity Risk Analysis

## Overview

This project analyzes a foreign exchange risk management case involving Crédit Général, S.A., a European bank exposed to a large sterling position during a sudden liquidity shock.

The objective was to evaluate why realized losses significantly exceeded Value-at-Risk (VaR) estimates, assess alternative risk-reduction strategies, and recommend an optimal response to reduce overnight exposure while minimizing additional market disruption.

The case highlights a key lesson in risk management:

> VaR measures market risk under normal trading conditions but may fail to capture liquidity and execution risk during stressed market environments.

---

## Case Background

Crédit Général agreed to convert a £1 billion client transaction into Deutschemarks and expected to gradually distribute the resulting sterling exposure through the market.

Instead, market liquidity deteriorated rapidly, causing:

* Significant price declines
* Reduced market depth
* Forced execution losses
* A remaining overnight exposure of £700 million

As a result, realized losses exceeded the bank's established VaR limits by a substantial margin.

---

## Key Findings

### 1. VaR Was Not Necessarily Wrong

The bank's one-day and ten-day VaR calculations were consistent with historical market behavior under normal liquidity assumptions.

However, the realized losses significantly exceeded VaR estimates because:

* Actual exposure exceeded the original risk limits
* Liquidity evaporated unexpectedly
* Execution costs became material
* VaR does not directly capture market impact or forced liquidation risk

### 2. Liquidity Risk Was the Primary Driver

The largest losses were not caused solely by exchange-rate volatility.

Instead, losses were amplified by:

* Inability to exit positions efficiently
* Market depth deterioration
* Rapid widening of bid-ask spreads
* Forced selling into a falling market

### 3. Hedging Was Preferable to Full Liquidation

Several risk-reduction strategies were evaluated:

* Immediate liquidation
* Partial liquidation
* Currency options
* Cross-currency hedging
* Maintaining the position

The analysis concluded that a combination of partial liquidation and cross-currency hedging offered the most attractive tradeoff between risk reduction and execution cost.

---

## Recommended Strategy

### Proposed Trade

* Sell £200 million sterling in the spot market
* Hedge the remaining £500 million using a cross-currency ($/DM) hedge

This approach:

* Reduces nominal exposure
* Limits additional market disruption
* Lowers portfolio VaR
* Preserves flexibility if market conditions improve

---

## Methodology

### Risk Measurement

* One-Day VaR Analysis
* Ten-Day VaR Analysis
* Historical Stress Scenario Review

### Portfolio Risk Assessment

* Exposure Scaling
* Liquidity Risk Evaluation
* Market Impact Analysis
* Hedge Effectiveness Analysis

### Risk Reduction Alternatives

* Spot Market Liquidation
* Currency Hedging
* Portfolio VaR Comparison
* Minimum-Variance Hedge Ratio Analysis

---

## Repository Structure

```text id="bzb6s7"
fx-var-and-liquidity-risk-analysis/

├── credit_general_risk_management_memo.pdf
└── README.md
```

---

## Skills Demonstrated

* Market Risk Management
* Value-at-Risk (VaR)
* Foreign Exchange Risk
* Liquidity Risk Analysis
* Hedging Strategy Design
* Portfolio Risk Assessment
* Stress Testing
* Risk Communication

---

## Conclusion

The analysis demonstrates that risk models can perform as designed while still failing to capture losses arising from liquidity shocks and execution constraints.

The case emphasizes the importance of supplementing traditional VaR frameworks with liquidity risk analysis, stress testing, and practical hedging strategies when managing large market exposures.

---

## Disclaimer

This project was completed for educational purposes and does not constitute investment or risk-management advice.
