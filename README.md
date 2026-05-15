# ⚡ AI Dispatcher — Energy-O-Thon Hackathon 2026

> **Team ID: 8056** · Indo-Russia Energy Hackathon · GoBRICS Business Forum  
> *Transforming reactive energy crisis management into mathematically optimized decision-making*

---

## 📋 Table of Contents

- [Problem Statement](#-problem-statement)
- [Our Solution — The AI Dispatcher](#-our-solution--the-ai-dispatcher)
- [System Architecture](#-system-architecture)
  - [Module 1: IoT Telemetry Collection](#module-1-iot-telemetry-collection)
  - [Module 2: Predictive Analysis Engine](#module-2-predictive-analysis-engine)
  - [Module 3: Decision Core & Optimization Engine](#module-3-decision-core--optimization-engine)
  - [Module 4: ESG Reporting & Audit Trail](#module-4-esg-reporting--audit-trail)
- [Decision Tree & 3-Stage Smart Response](#-decision-tree--3-stage-smart-response)
- [Block 2: Resilience to Dirty Data](#-block-2-resilience-to-dirty-data)
- [Block 3: Loss Function Formulation](#-block-3-loss-function-formulation)
  - [Mathematical Model](#mathematical-model)
  - [Optimization Results](#optimization-results)
  - [Pareto Frontier](#pareto-frontier)
- [Block 4: Feasibility, Novelty & Market Analysis](#-block-4-feasibility-novelty--market-analysis)
- [Tech Stack](#-tech-stack)
- [Project File Structure](#-project-file-structure)
- [Installation & Setup](#-installation--setup)
- [Configuration](#-configuration)
- [API Reference](#-api-reference)
- [ESG Audit Log Schema](#-esg-audit-log-schema)
- [Research Foundation](#-research-foundation)
- [Target Industries](#-target-industries)
- [Regulatory Compliance](#-regulatory-compliance)
- [Commercial Business Case](#-commercial-business-case)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🔴 Problem Statement

A large **industrial plant with 500 MW demand** faces a sudden **90 MW power deficit** when a weather anomaly cuts renewable generation by **60%**, and the urban grid cannot compensate due to strict physical limits.

| Parameter | Value |
|---|---|
| Total Plant Demand | 500 MW |
| Normal RES Output (Solar + Wind) | 150 MW |
| Grid Hard Limit | 350 MW |
| RES after 60% weather cut | 60 MW |
| Available Supply | 60 + 350 = **410 MW** |
| **Power Deficit** | **500 − 410 = 90 MW** |

The plant must resolve this deficit **without shutting down critical processes** (electrolysis — downtime cost > $1,000,000), while simultaneously minimizing both **financial costs** and **ESG/carbon penalties**.

**What makes this hard:**
- The deficit must be resolved within seconds of detection
- Diesel generators require a **3-minute (0.05 hr) warm-up** before power flows
- Up to **20% of smart sensors** may fail during the same storm that causes the deficit (dirty data)
- The optimal dispatch strategy changes dynamically based on real-time carbon pricing (ESG β weight)
- A wrong decision risks electrolysis bath solidification — costing tens of millions in recovery (cf. Australia 2016 incident)

---

## ✅ Our Solution — The AI Dispatcher

The **AI Dispatcher** is a real-time, predictive energy management system that automatically allocates deficit coverage across:
1. Diesel backup generation (DGU)
2. Controlled load-shedding of non-critical systems (HVAC, pumping, rolling mill)

It uses a **dynamic weighted loss function** (with a tunable ESG β-slider) to optimize for minimum total loss = operational cost + carbon penalties, while enforcing the critical load as a hardcoded inviolable constraint.

**The core insight:** Instead of reacting to a deficit after frequency has already dropped, the AI Dispatcher acts on a **15-minute predictive window**, starting DGU warm-up before the crisis hits — the same failure mode that caused the Texas 2021 "Cold Start" blackout.

```
Normal EMS:  [Deficit occurs] → [Detect] → [React] → [DGU starts] → 3 min gap 🔴
AI Dispatcher: [Deficit forecast T-15] → [Pre-warm DGU] → [Deficit occurs] → [Instant coverage] ✅
```

**Key innovations:**
- **Predictive Islanding** — LSTM nowcasting identifies frequency decay 15 minutes before collapse
- **MILP Decision Core** — re-ranks assets in milliseconds; enforces 350 MW grid hard constraint
- **ESG β-Slider** — proprietary logic converts CO₂ into real-time financial liability ($150 + β × 81/MWh)
- **Auto-Associative Neural Networks (AANN)** — handles up to 20% sensor failure during storms
- **Physics-Informed Digital Twin** — cross-validates all readings to maintain 500 MW plant balance
- **Immutable Audit Trail** — write-once encrypted ledger; CBAM 2026 compliant

---

## 🏗 System Architecture

The AI Dispatcher is a four-module closed-loop system:

```
┌─────────────────────────────────────────────────────────────────────┐
│                        AI DISPATCHER PIPELINE                       │
│                                                                     │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌────┐ │
│  │  MODULE 1    │    │  MODULE 2    │    │  MODULE 3    │    │ M4 │ │
│  │  IoT Layer   │───▶│  Predictive  │───▶│  Decision    │───▶│ESG │ │
│  │  Telemetry   │    │  Analysis    │    │  Core (MILP) │    │Audit│ │
│  │  Collection  │    │  Engine      │    │  Optimizer   │    │Log │ │
│  └──────────────┘    └──────────────┘    └──────────────┘    └────┘ │
│         │                   │                    │                  │
│  [OPC-UA/Modbus]    [LSTM+XGBoost]         [Dispatch to]           │
│  [1-10 Hz feed]     [15-min ahead]          [SCADA/DCS]            │
└─────────────────────────────────────────────────────────────────────┘
```

### Module 1: IoT Telemetry Collection

A two-layer sensor network continuously ingests real-time signals from the physical plant at **1–10 Hz** via industrial protocols (Modbus TCP / OPC-UA), with data buffered in a local time-series database (InfluxDB / OSIsoft PI).

#### Outer Layer — Meteorological Ring (Outside the facility fence)

| Sensor Type | Location | Data Output |
|---|---|---|
| Sky Imagers / LiDAR | Solar perimeter | Cloud shadow tracking, wind front velocity |
| Pyranometers | Solar panels | Live irradiance (W/m²) |
| Anemometers + Barometric Sensors | Turbine nacelles (outer) | Wind speed + pressure drop → earliest storm signature |
| Power Quality Analyzers | Grid tie-line | Enforce hard 350 MW limit |
| Inverter Telemetry | Solar/wind inverters (inner) | Live generation MW |

#### Inner Layer — Industrial Sensors (Inside the plant)

| Sensor Type | Location | Data Output |
|---|---|---|
| Machine Health + VFD Sensors | HVAC, Pumps, Rolling Mill | Load, temperature, frequency |
| Bus-bar Current Transformers | Sub-feeder meters | Power consumption per load |
| DGU Status Sensors | Diesel generator set | Coolant temp, fuel level, RPM, breaker state |
| SCADA/DCS Heartbeat | All PLCs | System health, watchdog signals |

> ⚠️ **Critical point:** VFD data *enables* safe shutdowns, not just fast ones. The rolling mill and pumps use Variable Frequency Drive sensors to allow graceful ramp-down rather than abrupt disconnection.

**Data flow:** Each sensor → Edge Gateway (timestamps + buffers) → InfluxDB / PI → Module 2

---

### Module 2: Predictive Analysis Engine (15-Minute Advance Warning)

This module runs two parallel forecasting pipelines to detect an approaching deficit **before it materializes**.

#### Pipeline A — Weather Nowcast Model

An **LSTM (Neural Network) + XGBoost (Decision Trees) ensemble** (weighted 50/50):

- **LSTM** handles temporal narrative features (time-series): detects signature of an approaching monsoon/blizzard from barometric pressure drop rates, irradiance decline trends, and wind speed ramp-down patterns
- **XGBoost** handles current snapshot features (tabular): non-linear interactions (e.g., high humidity + low wind speed + dropping pressure = imminent storm)
- **Ensemble output:** `Final Prediction = 0.5 × LSTM + 0.5 × XGBoost` — model retrained weekly with sliding window

**Predicted deficit formula:**
```
D(t + Δt) = L̂(t + Δt) − Ĝ_RES(t + Δt) − P_grid,max
```
Where:
- `L̂` = forecasted load (MW)
- `Ĝ_RES` = forecasted renewable generation (MW)
- `P_grid,max` = 350 MW (hardcoded physical limit)
- If `D > 0` → deficit alert raised

#### Pipeline B — Load Forecast Model

A **gradient-boosted tree (XGBoost)** trained on:
- Production schedules and shift patterns
- Ambient temperature (drives HVAC load)
- Historical consumption curves

#### False-Trigger Prevention

To avoid unnecessary DGU starts, the system requires:
- Predicted deficit must **persist for > 2 consecutive minutes** in forecast
- Confidence level must reach **≥ 90%** before any action is taken

#### Color-Coded Severity Thresholds

| Alert Level | Predicted Deficit | Confidence Required | Response |
|---|---|---|---|
| 🟢 GREEN | 5–20 MW | ≥ 70% | HVAC load shed only |
| 🟡 YELLOW | 5–30 MW | ≥ 70% | HVAC + partial pump scaling |
| 🟠 ORANGE | 30–60 MW | ≥ 89% | HVAC + Pumps + DGU pre-heat |
| 🔴 RED | > 60 MW (conf. ≥ 90%) | ≥ 90% | Full DGU + full load shedding |

#### Soft-Ramp Protocol

Commands VFDs to gradually reduce for 3-minute window (prevents back-EMF, mechanical wear) — "physics respected."

---

### Module 3: Decision Core & Optimization Engine

Upon receiving a deficit alert with magnitude `D` MW and estimated duration `T` hours, the Decision Core solves the loss-minimization problem using a **Mixed-Integer Linear Program (MILP)** solver.

For real-time speed, a **priority-queue greedy algorithm** sorted by marginal cost per MW is also available as a fallback.

**Available compensation resources:**

| Asset | Max Capacity | Penalty / Disconnection Cost | Marginal Cost |
|---|---|---|---|
| HVAC Systems | 20 MW | $3,000/hr | $150/MW/hr |
| Pumping Stations | 30 MW | $5,000/hr | $166.67/MW/hr |
| Diesel Generators (DGU) | Unlimited | $150/MWh fuel + CO₂ penalty | $(150 + 81β)/MW/hr |
| Rolling Mill | 40 MW | $15,000/hr | $375/MW/hr |
| **Critical Electrolysis Load** | **—** | **> $1,000,000 (NEVER SHED)** | **HARDCODED INVIOLABLE** |

**MILP Solver output:** Dispatch vector `x = [x_d, x_h, x_p, x_r]` specifying MW allocated to:
- `x_d` → Diesel generation
- `x_h` → HVAC load shed
- `x_p` → Pumping station shed
- `x_r` → Rolling mill shed

**Dispatch commands issued via SCADA (MODBUS/IEC-61850):**
- DGU controller: start/load setpoint
- BMS: HVAC shed
- VFD controllers: pump ramp-down
- Rolling mill PLC: deceleration command

**Closed-loop monitoring:** After dispatch, actual MW is verified against commanded MW within 2 MW tolerance every second. If deviation > 2 MW → re-dispatch triggered.

---

### Module 4: ESG Reporting & Audit Trail

Every dispatch decision is logged in an **encrypted, write-once immutable ledger** (CBAM 2026 ready):

```
┌─────────────────────────────────────────────────────────┐
│                 SAMPLE AUDIT LOG ENTRY                  │
├─────────────────────────────────────────────────────────┤
│ TIMESTAMP        │ 2026-10-26T14:35:00Z                 │
│ FORECAST DEFICIT │ 112 MW                               │
│ ACTUAL DEFICIT   │ 90 MW                                │
│ ACTION TAKEN     │ DGU (60%), Shed HVAC (15 MW),        │
│                  │ VFD-Pumps (10 MW)                    │
│ FUEL BURNED      │ 322 Liters                           │
│ CO₂ EMITTED      │ 0.9 t/MWh × 60% DGU load = 0.54 t    │
│ ESG PENALTY      │ 0.54t × $90/t = $48.60               │
└─────────────────────────────────────────────────────────┘
```

**Running metrics tracked:**
- Cumulative CO₂ emissions (tonnes/hr, tonnes/event, tonnes/month)
- Carbon cost equivalent: `Total True Cost/MWh = $150 (fuel) + $81 (CO₂) = $231/MWh`
- Dynamic losses from load shedding per event
- ESG penalty weight β (adjustable in real time)
- Alternative dispatch options evaluated and rejected (transparency for auditors)

---

## 🌲 Decision Tree & 3-Stage Smart Response

The AI Dispatcher's decision flowchart:

```
START
  │
  ▼
[COLLECT ALL SENSOR DATA — every 1 second]
  │
  ▼
[DATA VALIDATION LAYER]
  Check for: nulls, zeros, out-of-range → flag as suspect
  If > 20% sensors failed → SWITCH TO SAFE MODE (Block 2)
  │
  ▼
[LSTM + XGBoost Ensemble Prediction Engine]
  Inputs: Weather trends, current RES output, Wind(t+15), Confidence%
  Outputs: Predicted_Solar(t+15), Predicted_Wind(t+15), Confidence%
  │
  ▼
[Calculate Predicted_Deficit]
  = Plant_Load − (Predicted_Solar + Predicted_Wind + Grid_Limit)
  │
  ├─ Deficit ≤ 0? → ✅ GREEN STATUS: Continue monitoring
  │
  └─ Deficit > 0?
      │
      ▼
  [Evaluate Severity + Confidence]
      │
      ├─ YELLOW (5–30 MW, conf ≥ 70%) → Pre-heat DGU, shed HVAC
      │
      └─ RED (60–90+ MW, conf ≥ 90%) → Full DGU + full load shedding
      │
      ▼
  [OPTIMIZATION ENGINE — Loss Function]
      Solve: min Total_Loss = Σ Cᵢ(1−tᵢ) + n·Σ(Pᵢ·tᵢ) + β·y·z·Σ(Pᵢ·tᵢ)
      Subject to: Σ MW ≥ Deficit
      Critical load = UNTOUCHED
      Output: Exact MW allocation to each tool
      │
      ▼
  [EXECUTE DISPATCH COMMANDS via MODBUS/IEC-61850]
      │
      ▼
  [MONITOR EXECUTION — Closed Loop]
      Verify actual MW matches commanded MW (within 2 MW tolerance)
      If deviation > 2 MW → re-dispatch
      │
      ▼
  [ESG AUDIT LOGGER — Module 4]
      Log every decision: timestamp, reason, MW, CO₂ cost
      │
      ▼
  [WEATHER RECOVERY?]
      YES → STAGED RE-ENERGISATION:
            Pumps → HVAC → Rolling Mill (5-min gaps)
            DGU cool-down sequence
      NO  → Continue dispatch loop
      │
      ▼
  [INCIDENT REPORT GENERATED]
  END
```

### 3-Stage Graduated Smart Response (Module 3 Decision Core)

| Stage | Deficit Range | Key Triggers | Operational Actions | Cost Metric |
|---|---|---|---|---|
| **Stage 1 — Mild** | 10–20 MW | Small storm cells, temporary wind drop | HVAC load shed (proportional force — do exactly as much as required, nothing more) | $100–$500/hr (HVAC only) |
| **Stage 2 — Moderate** | 21–50 MW | Sustained rain/cloud cover, localized wind stoppage | HVAC off (20 MW) + Pumping Station partial scale-down (30 MW) — Zero DGU, zero₋carbon, cost capped ≈ $3k–$8k/hr | $20k–$8k/hr (no diesel) |
| **Stage 3 — Severe** | 51–90 MW | Snow blizzard, monsoon (60%+ RES drop) | HVAC off (20 MW) + Pumps off (30 MW) + **DGU launch (40 MW)** — Critical decision point: never use DGU if cost < $9,240/hr; rolling mill (tintrue rolling) never the optimization default | $15,000/hr = $15k/hr (rolling mill reference cost) |

**Safety principle at all stages:** 350 MW Critical Load = **Hardcoded Inviolable** constraint

**Stage 3 Cost Comparison:**
- Option 1 (Rolling Mill underproduction): $15,000/hr
- Option 2 (AI Optimization — DGU launch): **$9,240/hr** ← AI-selected option; physics respected

---

## 🛡 Block 2: Resilience to Dirty Data

Weather anomalies corrupt sensors (flatlines, wild spikes). A naïve AI trusts sensor data blindly → false diesel starts OR missing real deficits. The AI Dispatcher uses a **5-step pipeline to validate data BEFORE dispatch**.

### Step 1 — Kalman Filter: Building a Physics-Based Expectation

The Kalman filter provides a **"ground truth baseline" independent of sensor data** — like dead reckoning without GPS.

```
Sensor Reading Z_k  ───▶  Model Prediction H(x̂_{k|k-1})
```

The filter propagates the last known good state forward using physics models:
- Solar irradiance: cloud-transit model
- Wind power: generator electrical frequency + torque (from turbine controller via separate SCADA channel)
- Load: 5-minute moving average of historical consumption

### Step 2 — Residual Calculation: Quantifying Disagreement

```
γ_k = Z_k − H·x̂_{k|k-1}
      ↑         ↑
 Sensor      Physics
 Says This   Says This
```

`γ_k` is the **disagreement score** — feeds into the three parallel detection algorithms.

### Step 3 — Parallel Detection: Three Algorithms, Three Threat Classes

| Detection Class | MAD (Catches Spikes) | CUSUM (Catches Drift) | KLD (Catches Mass Failure) |
|---|---|---|---|
| **How It Works** | `|γ_k − median(γ)| > τ` | Aggregates small deviations | Shift in statistical distribution |
| **Real-world Threat** | Sudden hardware failure | Slow degradation / calibration errors | Coordinated cyber-attack / manipulation |
| **Example** | `[229, 230, 231, 233, 500]` — median=231, τ=4; `|500−231| >> 4` ✓ | 40 readings drifting +2 MW detected | 80%+ of sensors fail simultaneously |

**Auto-Associative Neural Networks (AANN)** provide an additional layer — handling up to **20% simultaneous sensor failure**.

### Step 4 — Decision Fusion: Turning Three Votes into One Verdict

```
Method   Weight   Output (Anomaly = 1)
MAD       0.3         1
CUSUM     0.4         1
KLD       0.3         0

Score = (0.3 × 1) + (0.4 × 1) + (0.3 × 0) = 0.7
                                             ↑
                                    Threshold: > 0.5 → ANOMALY CONFIRMED ⚠️
```

### Step 5 — Corrective Action: Kalman Substitution & Audit

```
BEFORE: Faulty sensor reading enters dispatcher → ❌ WRONG DECISION

AFTER:  Faulty reading intercepted
        Kalman estimate substituted
        → ✅ CORRECT DECISION
        AI Dispatcher never pauses — UNINTERRUPTED OPTIMIZATION
```

**Example Audit Log for dirty-data event:**

| Timestamp | Sensor ID | Raw Value | Replaced With | Fault |
|---|---|---|---|---|
| 2026-10-26 T15:00:11Z | Sensor_B7 | 90 MW (spike) | 12 MW (Kalman est.) | Voltage spike |

This feeds directly into Block 1 ESG Reporting.

### Conservative Dispatch Safety Margin

When fraction of failed sensors `f_failed` exceeds threshold:

```
D_effective = D_predicted × (1 + α · f_failed)
```

With α = 0.5, 20% sensor failure → deficit estimate inflated by 10% → controlled over-dispatch rather than under-dispatch.

---

## 📐 Block 3: Loss Function Formulation

### Mathematical Model

#### System Setup

- `n` sheddable loads: `[P₁, P₂, ..., Pₙ]` (HVAC, Pumping, Rolling Mill)
- `m` critical loads: `[P₁, P₂, ..., Pₘ]` (Electrolysis — never shed)
- Power balance: `P_grid + P_diesel + P_renewable = Σᵢ Pᵢ + Σⱼ Pⱼ`
- Assumption: Grid + RES covers all critical loads → `P_diesel = Σ Pᵢ` (sheddable loads kept on by diesel)

#### Expanded Loss Function

```
L = Σ Cᵢ·(1−tᵢ) + n·Σ(Pᵢ·tᵢ) + β·y·z·Σ(Pᵢ·tᵢ)
    ─────────────   ──────────────   ─────────────────
    Disconnection   Diesel fuel      ESG/Carbon
    penalties       cost             penalty
```

#### Variable Definitions

| Variable | Description | Unit |
|---|---|---|
| `tᵢ` | ON-duration of load i (how long it stays connected) | hrs ∈ [0, 1 − t_gen] |
| `Pᵢ` | Power of load i | MW |
| `Cᵢ` | Disconnection penalty for load i | $/hr |
| `n` | Diesel generation cost | $/MWh |
| `z` | CO₂ emission intensity | tonne/MWh |
| `y` | Carbon tax | $/tonne CO₂ |
| `β` | ESG penalty weight (the β-Slider) | dimensionless |
| `t_gen` | Generator warm-up time | hrs (= 0.05 hr = 3 min) |

#### Marginal Cost per MW/hr (for greedy ranking)

| Asset | Marginal Cost | Derivation |
|---|---|---|
| HVAC | $150/MW/hr | $3,000/hr ÷ 20 MW |
| Pumping Stations | $166.67/MW/hr | $5,000/hr ÷ 30 MW |
| DGU (β = 1) | $231/MW/hr | $150 fuel + $81 CO₂ × 1.0 |
| DGU (β = 3) | $393/MW/hr | $150 fuel + $81 CO₂ × 3.0 |
| Rolling Mill | $375/MW/hr | $15,000/hr ÷ 40 MW |
| Critical Load | ∞ (> $1M) | NEVER SHED |

#### Constraints

```
x_d + x_h + x_p + x_r ≥ 90 MW        (must cover the deficit)
0 ≤ x_h ≤ 20 MW                       (HVAC capacity limit)
0 ≤ x_p ≤ 30 MW                       (Pumping capacity limit)
0 ≤ x_r ≤ 40 MW                       (Rolling mill capacity limit)
x_d ≥ 0                               (DGU non-negative)
x_crit = 0                            (Critical load HARDCODED inviolable)
tᵢ ∈ [0, 1 − t_gen] = [0, 0.95]      (DGU warmup constraint)
```

### Optimization Results

#### Expanding the Loss Function with Given Parameters

```
L = 3000(1−t₁) + 5000(1−t₂) + 15000(1−t₃) + 150(20t₁ + 30t₂ + 40t₃) + β·90·0.9·(20t₁ + 30t₂ + 40t₃)

→ 23000 + (1620β − 500)t₁ + (2430β − 500)t₂ + (3240β − 9000)t₃
```

#### Case 1: β = 1 (Standard ESG Day)

```
Minimize: 23000 + 1620t₁ + 1930t₂ − 5760t₃

Since coefficient of t₃ is NEGATIVE → maximize t₃ (keep rolling mill ON)
Since coefficients of t₁, t₂ are POSITIVE → minimize t₁, t₂ (shed HVAC and pump)

Solution: t₁ = 0, t₂ = 0 (shed HVAC & pump), t₃ = 0.95 (keep rolling mill on)
```

| Component | Calculation | Cost ($/hr) |
|---|---|---|
| HVAC shed | 20 MW × $150/MW/hr | $3,000 |
| Pumping shed | 30 MW × $166.67/MW/hr | $5,000 |
| DGU fuel | 40 MW × $150/MWh | $6,000 |
| DGU ESG penalty | 40 × 0.9 × $90 × 1.0 | $3,240 |
| **Phase 1 (3-min warmup):** Rolling mill covers 40 MW | (3000+5000+15000) × 0.05 | $1,150 |
| **Phase 2 (57 min):** DGU covers 40 MW | (3000+5000+9240) × 0.95 | $16,378 |
| **Total (with warmup)** | | **$17,528** |
| *(Idealized, no warmup)* | | *$17,240* |
| **Warmup cost premium** | | **$288 (+1.7%)** |

CO₂ emitted: 40 MW × 0.9 t/MWh = **36 tonnes/hour**

#### Case 2: β = 3 (ESG-Critical / BGReport Day)

```
Minimize: 23000 + 4860t₁ + 6790t₂ + 720t₃

All coefficients are POSITIVE → minimize all tᵢ → shed everything

Solution: t₁ = t₂ = t₃ = 0 (all loads shed — no diesel at all)
```

| Component | Cost ($/hr) |
|---|---|
| HVAC shed | $3,000 |
| Pumping shed | $5,000 |
| Rolling mill shed | $15,000 |
| DGU | $0 (not used) |
| **Total** | **$23,000** |

CO₂ emitted: **0 tonnes/hour** ← Zero emissions!

**Key Insight:** Higher β raises ESG weight → Carbon penalty dominates → Optimal to shed all loads regardless of saving. The optimizer forces clean dispatch.

#### Break-Even β Value

DGU cost = Rolling Mill cost when:
```
150 + 81β = 375
81β = 225
β* = 225/81 ≈ 2.78
```

- β < 2.78 → DGU cheaper than rolling mill (use diesel for remainder)
- β > 2.78 → Rolling mill cheaper than DGU (use production penalty, avoid emissions)

### Pareto Frontier

By sweeping β from 0 to ∞, the optimizer traces the cost-vs-emissions Pareto frontier:

| β | DGU (MW) | Rolling Mill (MW) | Financial Cost ($/hr) | CO₂ (t/hr) |
|---|---|---|---|---|
| 0 | 70 | 0 | $13,500 | 63.0 |
| 0.21 | 40 | 0 | $14,000 | 36.0 |
| 1.0 | 40 | 0 | $17,240 | 36.0 |
| 2.78 | 0–40 | 0–40 | $17,240–$23,000 | 0–36.0 |
| 3.0 | 0 | 40 | $23,000 | 0 |

*(HVAC = 20 MW and Pumping = 30 MW in all cases)*

Sharp **Pareto knee at β ≈ 2.78**: below it the system accepts 36 t/hr CO₂ for cost savings; above it it absorbs the production penalty to achieve zero onsite emissions.

---

## 🚀 Block 4: Feasibility, Novelty & Market Analysis

### Feasibility

| Metric | Value |
|---|---|
| DGU Sync Time Modelled | 180 seconds (3 min) |
| Sensor Failure Tolerance | Up to 20% |
| Plant Power Balance | 500 MW (maintained during storm) |
| Grid Limit Enforcement | 350 MW (hard physical constraint) |

**Plug-and-Play Integration:** Deployed as an edge-computing layer on **NVIDIA Jetson AGX modules** via OPC-UA / Modbus TCP. Compatible with legacy **Siemens/ABB SCADA** — zero hardware replacement, zero plant downtime.

**Dirty Data Mitigation:** AANN handles up to 20% sensor failure. AI cross-validates all readings against a **Physics-Informed Digital Twin** to maintain 500 MW plant balance during storms.

**Operational Realism:** Explicitly models the 180s DGU synchronization delay. AI pre-calculates "Warm-up Phase" costs before crisis hits — ensuring Critical Electrolysis Load never faces an unprotected deficit window.

### Novelty — vs. Traditional EMS

| Feature | Traditional EMS (Rule-based) | AI Dispatcher |
|---|---|---|
| Response type | **Reactive** — acts after frequency drops | **Predictive** — acts on 15-min forecast |
| ESG handling | Static penalty table | **Dynamic β-Slider** — real-time carbon pricing |
| Sensor failure | System halts or gives wrong output | **Graceful degradation** via AANN + Kalman |
| Audit trail | Manual logs, not audit-ready | **Immutable encrypted ledger** — CBAM ready |
| DGU warmup | Not modelled (naive) | **Explicitly modelled** — warm-up phase pre-calculated |
| Grid constraint | Soft limit | **Hardcoded 350 MW hard constraint** |
| Decision speed | Minutes (human in loop) | **Milliseconds** (MILP solver) |

**No existing EMS offers the automated ESG audit trail out-of-the-box — key competitive differentiator.**

Historical failure cases solved by AI Dispatcher:
- **Texas 2021 "Cold Start"**: Predictive islanding triggers diesel warming 15 min before RES drop → no cold-start gap
- **India 2012 "Over-draw Cascade"**: MILP enforces 350 MW grid limit in milliseconds vs. human communication lags
- **Australia 2016 Electrolysis Solidification**: Critical load hardcoded inviolable → solidification impossible

### Market Analysis

| Market Metric | Value |
|---|---|
| Total Addressable Market | **$30 Billion** |
| Payback Period | **14 months** |
| CO₂ Cost Optimized | **$90/tonne** |
| CBAM Enforcement | **2026 (Live now)** |

**Target sectors** (high-uptime industries where downtime > $1M/hour):
- Aluminum Smelters (solidification risk critical)
- Oil Refineries (700+ globally, 100–500 MW each)
- Steel Mills / Metallurgical Plants
- Chemical Complexes
- Data Centres

**Regulatory Alpha:** EU-CBAM fully enforced in 2026 — penalises undocumented carbon. Automated ESG Audit Trails provide "Green Compliance" documentation for export licences in carbon-taxed markets.

**Scalability:** Same OPC-UA + Digital Twin + AANN stack redeploys across all sectors — no re-engineering required.

---

## 🛠 Tech Stack

### Core AI/ML

| Component | Technology | Purpose |
|---|---|---|
| Time-series forecasting | **LSTM (PyTorch / TensorFlow)** | 15-minute weather nowcasting |
| Tabular snapshot features | **XGBoost** | Current-state deficit prediction |
| Sensor anomaly detection | **Kalman Filter** (NumPy/SciPy) | Physics-based ground truth baseline |
| Statistical anomaly (spikes) | **MAD — Median Absolute Deviation** | Spike detection |
| Drift detection | **CUSUM** | Slow sensor calibration drift |
| Mass failure detection | **KLD — Kullback-Leibler Divergence** | Coordinated failure / cyber-attack |
| Dirty-data imputation | **AANN (Auto-Associative Neural Network)** | Up to 20% sensor failure tolerance |
| Optimization solver | **MILP (PuLP / Google OR-Tools / CPLEX)** | Dispatch optimization in milliseconds |
| Digital twin | **Physics-Informed Neural Network (PINN)** | Cross-validate sensor readings |

### Industrial Protocols & Infrastructure

| Component | Technology | Purpose |
|---|---|---|
| Sensor communication | **Modbus TCP / OPC-UA** | 1–10 Hz industrial data ingestion |
| SCADA dispatch | **IEC-61850 / MODBUS** | Automated breaker/VFD commands |
| Time-series database | **InfluxDB / OSIsoft PI** | Edge buffering + historian |
| Edge compute | **NVIDIA Jetson AGX** | On-premise inference (<1s latency) |
| SCADA compatibility | **Siemens S7 / ABB 800xA** | Legacy system integration |

### Backend & Data

| Component | Technology | Purpose |
|---|---|---|
| Backend API | **Python (FastAPI)** | Dispatcher REST endpoints |
| Task queue | **Celery + Redis** | Async dispatch command execution |
| Primary database | **PostgreSQL** | Structured plant + config data |
| Time-series store | **InfluxDB** | Sensor readings, ML model inputs |
| Immutable audit ledger | **Write-once DB / Blockchain-anchored hash** | CBAM-compliant ESG log |
| Message broker | **Apache Kafka** | High-throughput sensor data streaming |
| Container runtime | **Docker + Docker Compose** | Service orchestration |
| Orchestration | **Kubernetes (K8s)** | Production deployment, auto-scaling |

### Frontend & Visualization

| Component | Technology | Purpose |
|---|---|---|
| Dashboard | **React + TypeScript** | Real-time plant monitoring UI |
| Charting | **Recharts / D3.js** | Pareto frontier, merit order charts |
| Real-time updates | **WebSocket (Socket.io)** | Live dispatch status |
| State management | **Redux Toolkit** | Global app state |
| Styling | **Tailwind CSS** | Utility-first responsive design |

### DevOps & MLOps

| Component | Technology | Purpose |
|---|---|---|
| Version control | **Git + GitHub** | Source control |
| IDE | **VS Code** | Development environment |
| CI/CD | **GitHub Actions** | Automated test + deploy |
| Model tracking | **MLflow** | LSTM/XGBoost experiment tracking |
| Model registry | **MLflow Model Registry** | Versioned model promotion |
| Monitoring | **Prometheus + Grafana** | System + model performance metrics |
| Secrets management | **HashiCorp Vault** | API keys, SCADA credentials |
| Testing | **pytest + unittest** | Unit, integration, regression tests |

---

## 📁 Project File Structure

```
ai-dispatcher/
│
├── README.md                          # This file
├── .env.example                       # Environment variable template
├── .gitignore
├── docker-compose.yml                 # Full stack local dev
├── docker-compose.prod.yml            # Production stack
├── Makefile                           # Common dev commands
│
├── docs/                              # Documentation
│   ├── architecture/
│   │   ├── system-overview.md
│   │   ├── data-flow-diagram.md
│   │   └── module-specs/
│   │       ├── module1-iot.md
│   │       ├── module2-prediction.md
│   │       ├── module3-optimizer.md
│   │       └── module4-esg.md
│   ├── api/
│   │   └── openapi.yaml               # OpenAPI 3.0 spec
│   ├── loss-function-derivation.pdf   # Mathematical derivation
│   └── research-papers/               # Reference literature
│
├── backend/                           # Python FastAPI backend
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── requirements-dev.txt
│   ├── pyproject.toml
│   ├── alembic/                       # DB migrations
│   │   ├── env.py
│   │   └── versions/
│   │
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py                    # FastAPI app entrypoint
│   │   ├── config.py                  # Settings (pydantic BaseSettings)
│   │   ├── dependencies.py            # DI: DB sessions, auth
│   │   │
│   │   ├── api/                       # REST API routes
│   │   │   ├── __init__.py
│   │   │   ├── v1/
│   │   │   │   ├── dispatcher.py      # POST /dispatch, GET /status
│   │   │   │   ├── sensors.py         # GET /sensors, sensor health
│   │   │   │   ├── esg.py             # GET /esg/audit-log, /esg/emissions
│   │   │   │   ├── forecast.py        # GET /forecast/deficit
│   │   │   │   └── config.py          # GET/PUT /config/beta (β-slider)
│   │   │
│   │   ├── core/                      # Business logic
│   │   │   ├── __init__.py
│   │   │   ├── dispatcher.py          # Main dispatch orchestrator
│   │   │   ├── power_balance.py       # 500 MW balance enforcer
│   │   │   └── constraints.py         # Hard constraints (350 MW grid, critical load)
│   │   │
│   │   ├── models/                    # SQLAlchemy ORM models
│   │   │   ├── __init__.py
│   │   │   ├── dispatch_event.py
│   │   │   ├── sensor_reading.py
│   │   │   ├── esg_log.py
│   │   │   └── plant_config.py
│   │   │
│   │   ├── schemas/                   # Pydantic request/response schemas
│   │   │   ├── __init__.py
│   │   │   ├── dispatch.py
│   │   │   ├── sensor.py
│   │   │   └── esg.py
│   │   │
│   │   └── db/
│   │       ├── session.py             # DB session factory
│   │       └── init_db.py
│   │
│   └── tests/
│       ├── conftest.py
│       ├── test_dispatcher.py
│       ├── test_optimizer.py
│       └── test_dirty_data.py
│
├── ml/                                # Machine learning pipeline
│   ├── Dockerfile
│   ├── requirements.txt
│   │
│   ├── module1_iot/                   # IoT data ingestion
│   │   ├── __init__.py
│   │   ├── kafka_consumer.py          # Consume sensor streams from Kafka
│   │   ├── influxdb_writer.py         # Write to InfluxDB time-series
│   │   ├── sensor_registry.py         # Sensor metadata & calibration config
│   │   └── opc_ua_client.py           # OPC-UA / Modbus TCP client
│   │
│   ├── module2_prediction/            # Predictive analysis engine
│   │   ├── __init__.py
│   │   ├── ensemble/
│   │   │   ├── lstm_model.py          # LSTM weather nowcasting (PyTorch)
│   │   │   ├── xgboost_model.py       # XGBoost snapshot classifier
│   │   │   └── ensemble.py            # 0.5×LSTM + 0.5×XGBoost combiner
│   │   ├── deficit_calculator.py      # D(t+Δt) = L̂ − Ĝ_RES − P_grid_max
│   │   ├── alert_manager.py           # GREEN/YELLOW/ORANGE/RED thresholds
│   │   ├── false_trigger_guard.py     # 2-min persistence + 90% confidence check
│   │   └── training/
│   │       ├── train_lstm.py
│   │       ├── train_xgboost.py
│   │       └── data_pipeline.py       # Feature engineering
│   │
│   ├── module3_optimizer/             # Decision core
│   │   ├── __init__.py
│   │   ├── milp_solver.py             # PuLP/OR-Tools MILP formulation
│   │   ├── greedy_solver.py           # Fallback greedy marginal-cost ranker
│   │   ├── loss_function.py           # L = ΣCᵢ(1-tᵢ) + n·Σ(Pᵢ·tᵢ) + β·y·z·Σ(Pᵢ·tᵢ)
│   │   ├── warmup_handler.py          # 3-minute DGU warmup phase split
│   │   ├── pareto_frontier.py         # β sweep → Pareto cost-vs-CO₂ curve
│   │   └── asset_registry.py          # HVAC/Pump/Rolling mill/DGU capacity + costs
│   │
│   ├── module4_esg/                   # ESG reporting
│   │   ├── __init__.py
│   │   ├── audit_logger.py            # Write-once ledger logging
│   │   ├── co2_calculator.py          # 0.9 t/MWh × DGU load
│   │   ├── cbam_exporter.py           # CBAM 2026 compliant export
│   │   └── esg_reporter.py            # Periodic ESG summary reports
│   │
│   ├── dirty_data/                    # Block 2 — Data resilience pipeline
│   │   ├── __init__.py
│   │   ├── kalman_filter.py           # Physics-based ground truth (Step 1)
│   │   ├── residual_calculator.py     # γ_k = Z_k − H·x̂_{k|k-1} (Step 2)
│   │   ├── mad_detector.py            # Spike detection (Step 3a)
│   │   ├── cusum_detector.py          # Drift detection (Step 3b)
│   │   ├── kld_detector.py            # Mass failure detection (Step 3c)
│   │   ├── fusion.py                  # Weighted vote: 0.3·MAD + 0.4·CUSUM + 0.3·KLD (Step 4)
│   │   ├── aann.py                    # Auto-Associative Neural Network imputation
│   │   ├── kalman_substitutor.py      # Replace bad reading with Kalman estimate (Step 5)
│   │   ├── safe_mode.py               # > 20% failure → switch to safe mode
│   │   └── conservative_dispatch.py   # D_effective = D × (1 + α·f_failed)
│   │
│   ├── digital_twin/                  # Physics-Informed Digital Twin
│   │   ├── __init__.py
│   │   ├── plant_model.py             # 500 MW balance simulator
│   │   └── cross_validator.py         # Sensor vs. twin cross-check
│   │
│   └── mlflow_config/                 # MLOps
│       ├── tracking_server.py
│       └── model_registry.py
│
├── scada_bridge/                      # SCADA integration layer
│   ├── __init__.py
│   ├── modbus_client.py               # Read/write Modbus TCP registers
│   ├── iec61850_client.py             # IEC-61850 GOOSE / MMS commands
│   ├── dgu_controller.py              # Start/stop/setpoint for DGU
│   ├── hvac_controller.py             # BMS HVAC breaker trip
│   ├── vfd_controller.py              # Pump + rolling mill VFD ramp-down
│   ├── closed_loop_monitor.py         # Verify actual vs commanded MW (2 MW tolerance)
│   └── re_energisation.py             # Staged re-energisation sequence
│
├── frontend/                          # React TypeScript dashboard
│   ├── Dockerfile
│   ├── package.json
│   ├── tsconfig.json
│   ├── tailwind.config.js
│   ├── vite.config.ts
│   │
│   ├── public/
│   │   └── index.html
│   │
│   └── src/
│       ├── App.tsx
│       ├── index.tsx
│       │
│       ├── components/
│       │   ├── PlantOverview/         # 500 MW live power balance
│       │   ├── DeficitGauge/          # Real-time deficit indicator
│       │   ├── DispatchPanel/         # Current dispatch status + MW allocation
│       │   ├── AlertBanner/           # GREEN/YELLOW/ORANGE/RED alert display
│       │   ├── BetaSlider/            # ESG β-slider control (1.0 ↔ 3.0)
│       │   ├── ParetoChart/           # Interactive Pareto frontier chart
│       │   ├── MeritOrderBar/         # Live marginal cost ranking bars
│       │   ├── SensorHealthGrid/      # Sensor status + dirty-data flags
│       │   ├── ESGAuditLog/           # Scrollable immutable log
│       │   └── CO2Tracker/            # Running carbon emissions counter
│       │
│       ├── hooks/
│       │   ├── useWebSocket.ts        # Live sensor/dispatch WebSocket
│       │   ├── useDispatch.ts
│       │   └── useSensorHealth.ts
│       │
│       ├── store/                     # Redux Toolkit
│       │   ├── index.ts
│       │   ├── dispatchSlice.ts
│       │   └── sensorSlice.ts
│       │
│       ├── api/                       # API client
│       │   ├── dispatcher.ts
│       │   ├── sensors.ts
│       │   └── esg.ts
│       │
│       └── types/
│           └── index.ts
│
├── infrastructure/                    # IaC & DevOps
│   ├── k8s/                           # Kubernetes manifests
│   │   ├── namespace.yaml
│   │   ├── backend-deployment.yaml
│   │   ├── ml-deployment.yaml
│   │   ├── frontend-deployment.yaml
│   │   ├── influxdb-statefulset.yaml
│   │   ├── kafka-statefulset.yaml
│   │   └── ingress.yaml
│   ├── helm/                          # Helm charts
│   ├── terraform/                     # Cloud IaC (if cloud-deployed)
│   └── grafana/
│       └── dashboards/
│           ├── plant-overview.json
│           ├── ml-model-drift.json
│           └── esg-metrics.json
│
├── scripts/
│   ├── seed_plant_config.py           # Initialize plant asset registry
│   ├── simulate_storm.py              # Simulate 60% RES drop for testing
│   ├── benchmark_milp.py              # Solver performance benchmarks
│   └── generate_audit_report.py       # Generate CBAM compliance PDF
│
└── .github/
    └── workflows/
        ├── ci.yml                     # Lint, test, build on PR
        ├── cd-staging.yml             # Deploy to staging on merge to main
        └── model-retrain.yml          # Weekly LSTM/XGBoost retraining
```

---

## ⚙️ Installation & Setup

### Prerequisites

- Python 3.11+
- Node.js 20+
- Docker Desktop
- VS Code (recommended extensions below)
- Git

### VS Code Recommended Extensions

Add to `.vscode/extensions.json`:
```json
{
  "recommendations": [
    "ms-python.python",
    "ms-python.black-formatter",
    "ms-python.flake8",
    "ms-toolsai.jupyter",
    "bradlc.vscode-tailwindcss",
    "esbenp.prettier-vscode",
    "dbaeumer.vscode-eslint",
    "ms-azuretools.vscode-docker",
    "ms-kubernetes-tools.vscode-kubernetes-tools",
    "GitHub.copilot",
    "humao.rest-client"
  ]
}
```

### Local Development Setup

```bash
# 1. Clone the repository
git clone https://github.com/your-org/ai-dispatcher.git
cd ai-dispatcher

# 2. Copy environment variables
cp .env.example .env
# Edit .env with your configuration

# 3. Start all services (PostgreSQL, InfluxDB, Kafka, Redis)
docker-compose up -d

# 4. Set up Python backend
cd backend
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
pip install -r requirements-dev.txt

# 5. Run database migrations
alembic upgrade head

# 6. Seed plant configuration (asset registry, cost tables)
python ../scripts/seed_plant_config.py

# 7. Start backend API
uvicorn app.main:app --reload --port 8000

# 8. Set up ML pipeline
cd ../ml
pip install -r requirements.txt

# 9. Train initial models (or use pre-trained weights)
python module2_prediction/training/train_lstm.py
python module2_prediction/training/train_xgboost.py

# 10. Set up frontend
cd ../frontend
npm install
npm run dev          # Runs on http://localhost:5173

# 11. Run test storm simulation
python scripts/simulate_storm.py --deficit 90 --beta 1.0
```

### Running the Full Stack

```bash
# One-command full stack (recommended for development)
docker-compose up

# Services will be available at:
# Frontend Dashboard:  http://localhost:5173
# Backend API:         http://localhost:8000
# API Docs (Swagger):  http://localhost:8000/docs
# InfluxDB UI:         http://localhost:8086
# Grafana:             http://localhost:3000
# MLflow UI:           http://localhost:5000
```

---

## 🔧 Configuration

### Plant Asset Registry (`backend/app/config.py`)

```python
PLANT_CONFIG = {
    "total_demand_mw": 500,
    "grid_limit_mw": 350,          # HARDCODED — never exceeded
    "normal_res_mw": 150,
    "dgu_warmup_minutes": 3,       # t_gen = 0.05 hr
    "dgu_fuel_cost_per_mwh": 150,  # n = $150/MWh
    "co2_intensity_t_per_mwh": 0.9,# z = 0.9 t CO₂/MWh
    "carbon_tax_per_tonne": 90,    # y = $90/tonne
    "beta_default": 1.0,           # ESG weight default
    "beta_esg_critical": 3.0,      # β on ESG report days
    "sensor_failure_threshold": 0.20,  # 20% → safe mode
    "conservatism_alpha": 0.5,     # α for D_effective formula
    "closed_loop_tolerance_mw": 2, # ±2 MW re-dispatch trigger
}

SHEDDABLE_LOADS = [
    {"name": "HVAC",         "max_mw": 20, "penalty_per_hr": 3000},
    {"name": "Pumping",      "max_mw": 30, "penalty_per_hr": 5000},
    {"name": "Rolling Mill", "max_mw": 40, "penalty_per_hr": 15000},
]

CRITICAL_LOADS = [
    {"name": "Electrolysis", "mw": None, "penalty": float("inf")},  # NEVER SHED
]
```

### ESG β-Slider Configuration

```python
# Dynamically adjustable via API or dashboard UI
# PUT /api/v1/config/beta
{
  "beta": 1.0   # Normal day: cost-balanced
                # 2.78: break-even (DGU = Rolling Mill)
                # 3.0: ESG priority (no diesel even if cheaper)
}
```

---

## 📡 API Reference

### Core Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/status` | Plant power balance, current dispatch, alert level |
| `POST` | `/api/v1/dispatch` | Manually trigger optimization for given deficit |
| `GET` | `/api/v1/forecast/deficit` | 15-minute deficit forecast with confidence % |
| `GET` | `/api/v1/sensors` | All sensor readings + health status |
| `GET` | `/api/v1/esg/audit-log` | Paginated immutable audit trail |
| `GET` | `/api/v1/esg/emissions` | Running CO₂ totals + carbon cost |
| `GET` | `/api/v1/optimizer/pareto` | Pareto frontier data (cost vs CO₂ across β sweep) |
| `PUT` | `/api/v1/config/beta` | Update ESG β weight in real time |

### Sample Dispatch Request/Response

```json
// POST /api/v1/dispatch
{
  "deficit_mw": 90,
  "duration_hours": 1.0,
  "beta": 1.0
}

// Response
{
  "dispatch_id": "disp-20261026-143500",
  "timestamp": "2026-10-26T14:35:00Z",
  "deficit_mw": 90,
  "solution": {
    "hvac_shed_mw": 20,
    "pumping_shed_mw": 30,
    "rolling_mill_shed_mw": 0,
    "dgu_mw": 40
  },
  "cost_breakdown": {
    "hvac_cost_per_hr": 3000,
    "pumping_cost_per_hr": 5000,
    "dgu_fuel_cost_per_hr": 6000,
    "dgu_esg_penalty_per_hr": 3240,
    "warmup_phase_cost": 1150,
    "total_cost_per_hr": 17528
  },
  "emissions": {
    "co2_t_per_hr": 36.0,
    "carbon_cost_per_hr": 3240
  },
  "alert_level": "RED",
  "critical_load_protected": true
}
```

---

## 📊 ESG Audit Log Schema

Every dispatch is logged to the write-once ledger with the following structure:

```typescript
interface AuditLogEntry {
  timestamp: string;           // ISO 8601
  dispatch_id: string;         // Unique event ID
  forecast_deficit_mw: number;
  actual_deficit_mw: number;
  action_taken: {
    hvac_shed_mw: number;
    pumping_shed_mw: number;
    rolling_mill_shed_mw: number;
    dgu_mw: number;
  };
  fuel_burned_liters: number;
  co2_emitted_tonnes: number;
  esg_penalty_usd: number;     // CO₂ tonnes × $90/t
  total_cost_usd: number;
  beta_at_time: number;
  sensors_failed_pct: number;  // Dirty data context
  alternatives_evaluated: DispatchOption[];  // Transparency for auditors
  hash: string;                // SHA-256 of entry for tamper detection
}
```

---

## 📚 Research Foundation

The AI Dispatcher is grounded in peer-reviewed literature:

| Area | Paper | Relevance |
|---|---|---|
| **System Architecture** | Olivares et al. (2014). "Trends in Microgrid Control." *IEEE Trans. Smart Grid*, 5(4). | Centralized/hierarchical control architecture blueprint |
| **EMS Methods** | Zia et al. (2018). "Microgrids Energy Management Systems: A Critical Review." *Applied Energy*, 222. | MILP, DP, RL methods for real-time dispatch |
| **Demand-Side Management** | Palensky & Dietrich (2011). "Demand Side Management." *IEEE Trans. Industrial Informatics*, 7(3). | Industrial load criticality classification & priority shed |
| **RL for Dispatch** | Vázquez-Canteli & Nagy (2019). "Reinforcement Learning for Demand Response." *Applied Energy*, 235. | Learning-based dispatch policy under uncertainty |
| **Load Forecasting** | Hong & Fan (2016). "Probabilistic Electric Load Forecasting: A Tutorial Review." *Int. J. Forecasting*, 32(3). | ARIMA, neural nets, ensemble forecasting for Module 2 |
| **Solar Forecasting** | Voyant et al. (2017). "Machine Learning Methods for Solar Radiation Forecasting." *Renewable Energy*, 105. | Predicting the RES drop that triggers deficit |
| **Robust Optimization** | Bertsimas et al. (2011). "Theory and Applications of Robust Optimization." *SIAM Review*, 53(3). | Decision-making under uncertain sensor inputs (Block 2) |
| **Sensor Fault Detection** | Ni et al. (2009). "Sensor Network Data Fault Types." *ACM Trans. Sensor Networks*, 5(3). | MAD/CUSUM fault taxonomy for dirty-data pipeline |
| **Multi-objective Optimization** | Mavrotas (2009). "Effective Implementation of the ε-Constraint Method." *Applied Math. & Computation*, 213(2). | Pareto frontier cost vs. CO₂ implementation |

---

## 🏭 Target Industries

| Industry | Downtime Cost | Solidification Risk | CBAM Exposure |
|---|---|---|---|
| Aluminum Smelters | > $1M/hr | ✅ Critical (bath solidifies) | High |
| Oil Refineries | > $500K/hr | Medium | High |
| Steel Mills | > $1M/hr | ✅ Critical (furnace) | High |
| Chemical Complexes | > $300K/hr | Medium | Medium |
| Data Centres | > $100K/hr | Low | Growing |

---

## 📜 Regulatory Compliance

| Regulation | Status | How AI Dispatcher Complies |
|---|---|---|
| **EU CBAM (Carbon Border Adjustment Mechanism)** | Live 2026 | Immutable audit trail with per-event CO₂ documentation |
| **IEC 61850** | Supported | SCADA dispatch uses IEC-61850 GOOSE/MMS protocol |
| **ISO 50001** (Energy Management) | Aligned | MILP optimization + continuous monitoring |
| **ESG Reporting Standards** | Aligned | Automated CO₂ log feeds directly into ESG disclosures |

---

## 💰 Commercial Business Case

```
Investment:  Edge hardware (NVIDIA Jetson) + Software license
Savings:     $90/tonne CO₂ avoided × annual volume
             + Peak demand surcharge avoidance
             + Electrolysis solidification prevention ($10M+ risk)
             + CBAM compliance (avoids undocumented carbon penalties)

Payback Period:  14 months
Total TAM:       $30 Billion (private industrial power market)
```

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Follow the code style: `black` for Python, `prettier` for TypeScript
4. Write tests for all new logic (especially optimizer and dirty-data pipeline)
5. Submit a pull request with a clear description of the change

---

## 📄 License

This project was developed for the **Energy-O-Thon Hackathon 2026** — Indo-Russia Energy Hackathon organized by GoBRICS Business Forum.

---

*Built with ⚡ by Team 8056 | gobricshackathon.org*
