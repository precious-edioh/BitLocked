# 🟠 BitLocked Protocol

### **Transform Idle Bitcoin into Productive Capital**

BitLocked Protocol enables Bitcoin holders to unlock liquidity without selling their BTC. By locking Bitcoin as collateral via **trustless, Bitcoin-anchored smart contracts** on the **Stacks Layer 2**, users can mint stablecoin loans, access liquidity, and retain exposure to BTC price appreciation — all secured by Bitcoin’s immutable base layer.

---

## 🧭 System Overview

**BitLocked** bridges Bitcoin’s store-of-value strength with DeFi utility.
It establishes a decentralized lending framework where:

1. **Users** lock BTC as on-chain collateral.
2. **Smart Contracts** mint stablecoin loans against that collateral.
3. **Risk parameters** (collateral ratio, liquidation threshold, interest rate) ensure loan safety.
4. **Price feeds** (via oracle) maintain accurate BTC valuations.
5. **Liquidation logic** protects the system from undercollateralization.

All protocol operations — from loan creation to repayment — are transparently executed on the Stacks blockchain and settle to Bitcoin, maintaining the security guarantees of BTC Layer 1.

---

## ⚙️ Core Architecture

The **BitLocked Protocol** follows a modular architecture built around four major contract components:

| Module                     | Purpose                                                              |
| -------------------------- | -------------------------------------------------------------------- |
| **Platform Configuration** | Initialization, governance parameters (ratios, fees, thresholds).    |
| **Loan Engine**            | Handles loan creation, repayment, and lifecycle transitions.         |
| **Collateral Registry**    | Tracks deposited collateral and total system exposure.               |
| **Oracle Feed**            | Maintains and validates collateral price data for risk calculations. |

### Key State Variables

| Variable                   | Description                                       |
| -------------------------- | ------------------------------------------------- |
| `platform-initialized`     | Ensures one-time deployment initialization.       |
| `minimum-collateral-ratio` | Required collateralization level for loan safety. |
| `liquidation-threshold`    | Trigger ratio for automatic liquidation.          |
| `total-btc-locked`         | Aggregate collateral value in the system.         |
| `total-loans-issued`       | Running counter of loans issued.                  |

---

## 🧩 Contract Architecture

### **Data Structures**

#### 1. **Loans Map**

Tracks all loan metadata:

```clarity
{ 
  borrower: principal,
  collateral-amount: uint,
  loan-amount: uint,
  interest-rate: uint,
  start-height: uint,
  last-interest-calc: uint,
  status: (string-ascii 20)
}
```

#### 2. **User Loans**

Maps each borrower to a list of active loan IDs (max 10 per user).

#### 3. **Collateral Prices**

Stores oracle-updated BTC/STX prices for valuation and liquidation logic.

---

### **Protocol Workflow**

#### 1. **Initialization**

Only the contract owner can initialize the platform once:

```clarity
(initialize-platform)
```

#### 2. **Collateral Deposit**

Users deposit BTC collateral tracked by:

```clarity
(deposit-collateral (amount uint))
```

#### 3. **Loan Request**

Borrowers create a loan backed by collateral:

```clarity
(request-loan (collateral uint) (loan-amount uint))
```

* Verifies platform initialization.
* Ensures collateral value ≥ required ratio.
* Registers new loan and updates borrower index.

#### 4. **Loan Repayment**

Repay full principal + interest:

```clarity
(repay-loan (loan-id uint) (amount uint))
```

* Interest computed per block.
* Collateral unlocked upon successful repayment.

#### 5. **Liquidation Logic**

If a loan’s collateral ratio falls below the threshold:

```clarity
(check-liquidation (loan-id uint))
```

* Automatically triggers `liquidate-position` to close the position and reclaim collateral.

---

## 🧮 Risk & Economics

| Parameter                    | Default | Purpose                                              |
| ---------------------------- | ------- | ---------------------------------------------------- |
| **Minimum Collateral Ratio** | `150%`  | Ensures overcollateralization of every loan.         |
| **Liquidation Threshold**    | `120%`  | Safety trigger for loan liquidation.                 |
| **Platform Fee Rate**        | `1%`    | Applied to interest/repayment for protocol treasury. |
| **Interest Rate**            | `5%`    | Default loan interest rate per loan lifecycle.       |

---

## 🪙 Price Oracle Integration

Price data is maintained by the platform owner or an authorized oracle:

```clarity
(update-price-feed (asset (string-ascii 3)) (new-price uint))
```

The oracle ensures accurate BTC valuations, which directly impact:

* Loan eligibility,
* Liquidation triggers,
* Collateral ratio enforcement.

---

## 🧠 Design Philosophy

* **Bitcoin-native Security:**
  Anchored to BTC settlement through Stacks consensus.

* **Non-Custodial:**
  Users maintain full control; no centralized intermediaries.

* **Deterministic Risk Logic:**
  Liquidations, interest accrual, and validation are all on-chain.

* **Minimal Governance Surface:**
  Only critical parameters (ratios, price feed) are modifiable.

---

## 🧰 Development Notes

* **Language:** Clarity
* **Platform:** Stacks Layer 2
* **Compatibility:** Clarity v2.5+
* **Contract Entry Points:**

  * `initialize-platform`
  * `deposit-collateral`
  * `request-loan`
  * `repay-loan`
  * `update-price-feed`
  * `update-collateral-ratio`
  * `update-liquidation-threshold`

---

## 🏗️ Example System Flow

```text
[User Wallet]
    │
    │ Deposit BTC
    ▼
[BitLocked Contract]
    │ Calculates Collateral Ratio
    │ Issues Stablecoin Loan
    ▼
[Oracle Updates BTC Price]
    │
    ├─> Loan Ratio Healthy → Continue
    └─> Ratio < Threshold → Liquidate Position
```

---

## 📜 License

MIT License © BitLocked Contributors
Open for research, contribution, and integration with other Bitcoin-native DeFi protocols.
