# Inventory-Management-Project
This notebook computes optimal inventory policies (EOQ, Safety Stock, ROP) for a multi-product distribution centre, simulates demand, and analyses the cost of policy deviations.

# Inventory Management Optimisation
## Multi-Product EOQ and Safety Stock Analysis

### Business Problem
A grocery distribution centre supplying 5 product categories needs 
optimal inventory policies to minimise cost while maintaining 
service levels.

### Approach
- Economic Order Quantity (EOQ) for optimal order sizing
- Safety Stock and Reorder Point at target service levels
- Monte Carlo demand simulation to validate policies
- Sensitivity analysis on demand growth and cost deviations

### Key Findings
- Produce and Frozen Foods carry the highest inventory costs 
  due to holding costs of $15 and $12/unit/year respectively
- Underordering is ~3x more costly than overordering 
  by the same percentage deviation from Q*
- Canned Goods demand is stable enough that a 75% target 
  service level still delivers ~99.7% actual service level
- Moving from 95% to 99% service level requires ~20 additional 
  units of safety stock for Canned Goods

### Tools
Python · NumPy · SciPy · Matplotlib · Pandas · Jupyter

### Files
- `inventory_management.ipynb` — main notebook
- `inventory_policy_summary.csv` — exported results table
