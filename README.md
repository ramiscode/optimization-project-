# Optimization Project — Gradient Methods, Constrained Optimization & Tensegrity

This project implements and compares several classical numerical optimization
methods, applied to a 1D elliptic (Poisson-type) test problem, a constrained
obstacle problem, and the energy minimization of a tensegrity dome structure.

## Contents

### 1. Unconstrained optimization
- Fixed-step gradient descent
- Optimal-step gradient descent (line search)
- Conjugate gradient method
- Convergence and conditioning analysis as problem dimension increases

### 2. Constrained optimization — obstacle problem
- Reference solution via SLSQP (scipy.optimize)
- Projected gradient method
- KKT condition verification
- Penalization method (sensitivity to the penalty parameter η)
- Uzawa algorithm

### 3. Tensegrity structure optimization
- Energy-based model of a tensegrity dome (bars + cables)
- Smoothed cable energy for numerically stable optimization
- Equilibrium shape found via nonlinear optimization

## Tools
Python, NumPy, SciPy (`optimize`), Matplotlib, Pandas

## Notes
Code comments and print statements are in French.
