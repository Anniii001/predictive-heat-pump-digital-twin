# Predictive Heat Pump Optimization: Digital Twin, MPC & Reinforcement Learning

![Python](https://img.shields.io/badge/Python-3.10+-blue) ![Control](https://img.shields.io/badge/Control-MPC%20%7C%20SAC%20%7C%20Heizkurve-green) ![CasADi](https://img.shields.io/badge/Optimizer-CasADi%20IPOPT-orange) ![SB3](https://img.shields.io/badge/RL-Stable--Baselines3-red) ![Streamlit](https://img.shields.io/badge/UI-Streamlit-ff4b4b)

> A modular Python digital twin and control benchmarking framework comparing a **Weather-Compensated Heating Curve (Baseline)**, **Price-Aware Model Predictive Control (MPC)**, and **Soft Actor-Critic (SAC) Reinforcement Learning** for residential air-to-water heat pump operation under dynamic German electricity tariffs.

![Simulation Framework Architecture](media/architecture.png)

## Overview
Conventional heat pumps rely on static outdoor-temperature heating curves that ignore electricity spot prices, solar gains, and building thermal inertia. Built at **Hochschule Darmstadt (Team Project 2026)** on the *Intelligence for Buildings (i4b)* paradigm, this framework decouples building physics from control logic so competing controllers can be benchmarked fairly over an entire heating season (**Oct 2024 – Apr 2025, 5,087 hours**).

### System Components
* **Data Pipeline:** Merges hourly historical weather & irradiance data from **DWD** (Hannover/Celle/Braunschweig stations), dynamic hourly electricity prices from **Tibber / ENTSO-E**, `pvlib` solar heat gains, and **DIN EN 16798-1** internal occupancy/appliance gains (2021–2026).
* **4R3C Building Digital Twin (`vonovia_model.py`):** Reduced-order RC thermal network modeling a post-war German Multi-Family House (Vonovia, 287.92 m², Hannover) tracking room air ($T_{\text{room}}$), wall mass ($T_{\text{wall}}$), and return water ($T_{\text{hp,ret}}$).
* **Heat Pump & Buffer Tank (`heatpump_model.py`, `tank.py`):** Grey-box Carnot-calibrated model of an **iDM AERO ALM 4-12** (R-290, 4–12 kW modulating + 6 kW backup heater at $-2^\circ\text{C}$ bivalence, Gaussian defrost penalty) coupled with a **500 L buffer tank** (Kermi Compact Cool 500).
* **Interactive Dashboard (`dashboard/`):** Multi-page **Streamlit** app displaying live ENTSO-E day-ahead prices, DWD weather forecasts, and an interactive controller evaluation workbench with Plotly charts.

![4R3C Thermal Network](media/rc_network.png)

---

## Control Strategies

1. **Weather-Compensated Heating Curve (Baseline):** Static feedforward *Heizkurve* ($n = 1.1$, $T_{\text{amb,lim}} = 15^\circ\text{C}$) with Schmitt Trigger thermostat hysteresis. Systematic grid-search tuning (`deadband = 4.0 K`, `on_margin = 0.1 K`) reduced compressor cycling from **747 → 88 cycles** and cut under-heating hours by **73%** (377 h → 102 h).
2. **Model Predictive Control (MPC):** 12-hour receding-horizon nonlinear optimization solved symbolically via **CasADi / IPOPT** using an affine COP surrogate, soft quadratic comfort slacks, and supervisory rules for price pre-charging and cold-spell anticipation.
3. **Reinforcement Learning (SAC):** Model-free continuous-control agent (**Stable-Baselines3**, 2×256 MLP, 2M training steps on 2021–2023 data) observing a 66-dimensional normalized state vector (building states, 24 h price/weather forecasts, 6 h solar forecast, cyclic time encodings, and prior compressor state).

![Weather-Compensated Heating Curve](media/heating_curve.png)

---

## Seasonal Benchmark Results (Oct 2024 – Apr 2025)

| Metric | Baseline (Heat Curve) | MPC (CasADi) | RL (SAC v13) |
| :--- | :---: | :---: | :---: |
| **Comfort Compliance (20–22 °C)** | 62.6% | 77.8% | **83.2%** |
| **Under-heating (< 20 °C)** | 102 h (2.0%) | 45 h (0.9%) | **16 h (0.3%)** |
| **Over-heating (> 22 °C)** | 1,800 h (35.4%) | 1,084 h (21.3%) | **830 h (16.5%)** |
| **Electricity Consumed** | 4,383.1 kWh | **4,363.7 kWh** | 5,051.4 kWh |
| **Thermal Energy Delivered** | 20,441.6 kWh | 15,655.0 kWh | 16,254.7 kWh |
| **Total Operating Cost** | **€1,538.43** | €1,538.69 | €1,777.51 |
| **Compressor Cycles** | **88** | 296 | 726 |
| **Seasonal COP (SCOP)** | **4.66** | 3.59 | 3.22 |

![Comparison Results](media/comparison_results.png)

### Key Takeaways
* **MPC** delivered the best overall engineering trade-off: **+15.2 pp higher comfort** than the baseline at virtually identical electricity cost (€1,538.69 vs. €1,538.43) by cutting unnecessary heat delivery by 23.4%.
* **RL (SAC)** achieved the highest thermal comfort (**83.2%**, reaching 98.5% in December) without needing a building model at runtime, but incurred higher electricity cost (+€239) and compressor cycling (726 starts) due to aggressive cold-restart bursts.
* Remaining overheating in March–April across all controllers is driven by passive solar gains through 51 m² of glazing in a heating-only system.

---

## Interactive Streamlit Dashboard

![Interactive Dashboard](media/dashboard_eval.png)

*A companion multi-page Streamlit dashboard was developed by the team to visualize live ENTSO-E day-ahead prices, DWD weather forecasts, and interactive agent evaluations.*

---

## Repository Structure

```text
├── data/                  # Historical DWD weather, solar gains & Tibber/ENTSO-E prices (2021–2026)
├── media/                 # Architecture diagrams & seasonal benchmark plots
├── models/                # 4R3C building model (vonovia_model.py) & heat pump model (heatpump_model.py)
├── results/               # Evaluation plots
├── runs/                  # Trained SAC RL agent runs
├── src/                   # Core environment & controller modules
├── split.py               # Chronological train/test dataset split
├── train_SAC.py           # SAC reinforcement learning training script
└── evaluate.py            # Seasonal evaluation & KPI reporting script
```

---

## Getting Started

```bash
# 1. Clone the repository
git clone [https://github.com/](https://github.com/)AniketSherigar/predictive-heat-pump-digital-twin.git
cd predictive-heat-pump-digital-twin

# 2. Create a virtual environment and install dependencies
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 3. Run evaluation or launch the dashboard
python evaluate.py
streamlit run dashboard/dashboard.py
```

---

## My Role & Team Credits
* **My Contributions (Aniket Anil Sherigar):** System architecture design (decoupled physics/controller layers), weather-compensated heating-curve baseline controller, Schmitt Trigger hysteresis grid-search tuning, and MPC vs. baseline performance analysis.
* **Team Members (Hochschule Darmstadt, Supervised by Prof. Dr.-Ing. Sven Rogalski):** Timur Bulatov, Shiva Sai Ram Reddy Pallolu, Arjun Mannezhathu Binu, Aniket Anil Sherigar, Samruddhi Rajesh Jambhale, and Saptarshi Bhattacharjee.
