# Four-Week Recall Planning Optimization | Aria Motor

**Operations Research I — Fall 2026**  
**Sharif University of Technology | Department of Industrial Engineering**

A Linear Programming project focused on production planning, inventory management, and transportation optimization for a four-week automotive recall operation.

## Project Overview

This project develops a mathematical optimization model for Aria Motor, an automotive company facing a four-week recall operation involving two types of corrective kits that must be distributed across three after-sales service centers.

The main objective is to determine an optimal production, procurement, and distribution plan while minimizing total operational costs and satisfying production, inventory, transportation, and demand-related constraints.

The project covers mathematical formulation, implementation in optimization software, and interpretation of the resulting optimal solution.

## Problem Description

Aria Motor operates two assembly factories and supplies three service centers located in Tehran, Mashhad, and Isfahan.

The recall operation involves two corrective kits:

- **Kit A:** Used to repair the vehicle braking system. Its weekly demand must be fulfilled on time.
- **Kit B:** Related to the side-warning system. Limited backordering is permitted, subject to a financial penalty, and all outstanding demand must be fulfilled by the end of the planning horizon.

The company must coordinate production capacity, component availability, transportation modes, outsourcing, and inventory levels over four consecutive weeks.

## Mathematical Model

The problem is formulated as a continuous Linear Programming (LP) model.

### Decision Variables

The principal decision variables include:

- Production quantities of each kit at each factory and week.
- Factory overtime hours.
- Express and regular transportation quantities.
- Contractor deliveries to service centers.
- Emergency purchases of electronic components.
- Remaining component inventory.
- Service-center kit inventory.
- Outstanding backorders for Kit B.

### Objective Function

The objective is to minimize total operational costs, consisting of:

1. Assembly costs.
2. Overtime costs.
3. Transportation costs.
4. Contractor delivery costs.
5. Emergency component procurement costs.
6. Inventory holding costs.
7. Backorder penalties.

### Main Constraints

The model incorporates the following operational restrictions:

- Regular and overtime production capacity at both factories.
- Component inventory balance and availability.
- Emergency procurement capacity.
- Express and regular transportation capacity.
- Regular shipment lead time and planning-horizon restrictions.
- Contractor delivery capacity.
- Weekly demand fulfillment and inventory balance.
- Limited Kit B backordering.
- Service-center storage capacity.
- Non-negativity of decision variables.

## Model Parameters

| Parameter | Description |
|---|---|
| Planning horizon | 4 weeks |
| Factories | 2 |
| Service centers | 3 |
| Corrective kits | 2 |
| Component types | 2 (Sensor and Controller) |
| Initial kit inventory | 10 batches of each kit at each center |
| Batch size | 10 physical kits |
| Decision variable domain | Continuous |
| Monetary unit | Million Iranian Tomans |

## Implementation and Optimization

The mathematical model was implemented and solved using **LINGO 22.0.139**.

The implementation includes the complete set of decision variables, objective function, inventory balance equations, and operational constraints.

The solver returned a global optimal solution with zero infeasibility.

### Solver Summary

| Metric | Result |
|---|---:|
| Optimization software | LINGO 22.0.139 |
| Solver status | Global Optimal Solution |
| Optimal objective value | 69,861.25 |
| Decision variables | 188 |
| Constraints | 100 |
| Solver iterations | 92 |
| Infeasibilities | 0 |

## Optimal Cost Breakdown

The minimum total operational cost obtained from the LINGO implementation is **69,861.25 million Tomans**.

| Cost Component | Optimal Cost (Million Tomans) |
|---|---:|
| Assembly | 54,942.50 |
| Overtime | 300.00 |
| Transportation | 7,155.00 |
| Contractor Deliveries | 7,262.50 |
| Emergency Component Purchases | 120.00 |
| Inventory Holding | 81.25 |
| Backorder Penalty | 0.00 |
| **Total** | **69,861.25** |

The optimal solution satisfies Kit A demand on time and does not require any Kit B backorders.

## Additional Analysis — CPLEX Implementation

An additional incentive section extends the base model through a shift-based formulation implemented in IBM ILOG CPLEX.

This extension includes:

- A more detailed representation of production and transportation decisions.
- Separation of regular-shift and overtime production.
- Comparison of the LINGO and CPLEX optimal solutions.
- Investigation of alternative optimal operating plans.

Both implementations achieve the same minimum objective value of **69,861.25 million Tomans**, although their operational allocations differ.

The shift-based CPLEX analysis further identifies **40 optimal vertices**, demonstrating that the optimal solution is not unique.

## Repository Structure

```text
.
├── README.md
├── reports/
│   ├── Phase1_Report_FA.pdf
│   └── Phase1_Report_EN.pdf
├── models/
│   ├── LINGO/
│   └── CPLEX/
└── results/
```

## Team Members

- **Shahrooz Khalili**
- Amir-Mehdi Khalvati
- Mehdi Abazari Aghdam
- Pouya Kalantari Pour

## Academic Information

**Course:** Operations Research I  
**Semester:** Fall 2026 (Fall 1405)  
**Instructor:** Dr. Kourosh Eshghi  
**Institution:** Sharif University of Technology  
**Department:** Industrial Engineering

## Technologies and Methods

`Linear Programming` `Mathematical Optimization` `LINGO` `IBM ILOG CPLEX` `Production Planning` `Inventory Management` `Transportation Optimization`

---

*This repository documents the first phase of a group academic project completed as part of the Operations Research I course at Sharif University of Technology.*
