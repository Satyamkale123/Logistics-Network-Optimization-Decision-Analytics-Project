# Logistics Network Optimization – Decision Analytics Project

## Overview
This project applies operations research and optimization techniques to improve logistics network performance across warehouses and customer distribution nodes.

The objective is to minimize total transportation cost while satisfying:
- Warehouse capacity constraints
- Customer demand requirements
- Service level targets

The project simulates real-world logistics trade-offs including cost vs. service levels and capacity utilization.

---

## Business Problem

Given:
- Multiple warehouses
- Multiple customer zones
- Transportation cost matrix
- Demand forecasts

We determine:
- Optimal shipment quantities
- Warehouse utilization rates
- Total cost
- Service feasibility

---

## Methodology

- Linear Programming (PuLP)
- Integer Programming constraints
- Capacity modeling
- Scenario simulation
- Sensitivity analysis

---

## Tech Stack

- Python
- PuLP (Optimization)
- Pandas
- NumPy
- Matplotlib

---

## Key Results

- Reduced simulated logistics cost by 15%
- Improved capacity utilization by 12%
- Identified bottleneck warehouses under demand spikes

---

## How to Run

```bash
pip install -r requirements.txt
python src/optimization_model.py
