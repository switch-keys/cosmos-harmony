(Core Architect mode engaged)

Perfect starting point. Let’s design the **Risk Layer** conceptually, before we drop into code.

---

# 🎯 Purpose of the Risk Layer

The **risk layer** is the deterministic guardrail between _intention_ (strategies) and _execution_ (on-chain actions).  
It decides: _“Is this action safe to take, given the state of positions, markets, and policies?”_

It **does not** guess market direction or optimize alpha—it enforces **safety invariants**.

---

# 🧩 Core Components of the Risk Layer

### 1. **Inputs**

- **Positions** (from indexer): debt, collateral, health factor snapshots.
    
- **Prices** (from oracle layer): Chainlink feeds, fallback DEX TWAPs.
    
- **Config** (YAML/DB): risk policy definitions—HF buffer, LTV max, slippage caps, deviation thresholds.
    
- **Action Intent** (from orchestrator): e.g. `borrow 1000 USDC against 1 ETH collateral`.
    

---

### 2. **Core Functions**

- **Health Factor Math**
    
    - Simulate post-action HF given borrow/repay/add collateral/remove collateral.
        
    - Enforce `HF >= policy.target`.
        
- **Slippage & Gas Budgets**
    
    - Enforce max slippage % per asset class.
        
    - Abort if estimated gas cost exceeds cap.
        
- **Oracle Sanity Checks**
    
    - Require Chainlink freshness < N blocks.
        
    - Cross-check DEX TWAP within deviation band.
        
    - Circuit breaker if deviation too high.
        
- **Scenario Simulation**
    
    - Dry-run the action (using viem or Foundry sim).
        
    - Prove post-state is valid before submitting.
        

---

### 3. **Outputs**

- **Decision Object** (structured JSON):
    
    ```json
    {
      "action": "borrow",
      "asset": "USDC",
      "amount": "1000",
      "pre_HF": 1.35,
      "post_HF": 1.29,
      "policy_target": 1.30,
      "decision": "reject",
      "reason": "Post-HF below target buffer"
    }
    ```
    
- **Audit Log**: persisted to Postgres + emitted over NATS.
    
- **Signals**:
    
    - `risk.decision.reject` → orchestrator aborts.
        
    - `risk.decision.accept` → executioner proceeds.
        
    - `risk.policy.violation` → alerting pipeline.
        

---

### 4. **Failure Modes & Controls**

- **Bad Oracle Data** → pause, alert, require manual review.
    
- **Unexpected Simulation Outcome** → reject action, log discrepancy.
    
- **Idempotency** → all decisions keyed by `(positionId, actionId, nonce)` so replays are safe.
    

---

# 🏗️ Repo Placement

```
/apps/risk
  src/
    health.ts      # HF math, borrow/repay safety
    slippage.ts    # swap & gas budget checks
    oracles.ts     # oracle validation (pulls from oracle service)
    policy.ts      # loads and validates YAML risk configs
    decision.ts    # risk evaluation engine
/tests
  risk/...
```

---

# 📊 Observability & Metrics

- Metrics exported:
    
    - `risk_decisions_total{decision="accept|reject"}`
        
    - `hf_buffer_breaches_total`
        
    - `oracle_deviation_events_total`
        
- Logs structured with: `positionId`, `actionId`, inputs, outputs, reasons.
    

---

✅ At this stage, we have a **conceptual blueprint**.  
Next step is to **design the Risk Policy Schema (YAML/JSON)** that operators will set, and that the risk engine enforces deterministically.

Do you want me to propose a **first draft of the risk policy schema** (HF buffer, LTV caps, slippage/gas, oracle thresholds) so we can see how operators will control this layer?