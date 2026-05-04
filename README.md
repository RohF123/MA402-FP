# README.md

# 2D Heat Equation Solver using petsc4py (DMDA + TS)

## MA402 Final Project

NC State University --- Spring 2026

------------------------------------------------------------------------

## 1. Problem Overview

This project implements a numerical solver for the 2D heat equation:

∂u/∂t = Δu

on a square domain using PETSc via petsc4py. The equation models
diffusion of heat over time, where an initial temperature distribution
spreads smoothly across the grid.

We discretize the spatial domain using a structured grid (DMDA) and
solve the resulting system using PETSc's time-stepping framework (TS)
with an implicit θ-method.

------------------------------------------------------------------------

## 2. Numerical Method

-   Spatial discretization: Finite differences on a 2D grid\
-   Grid structure: PETSc DMDA (structured mesh with ghost points)\
-   Time integration: PETSc TS (Theta method, implicit solver)\
-   Boundary treatment: Implicitly handled via ghost regions\
-   Initial condition: Gaussian heat bump centered at (0.5, 0.5)

Discrete Laplacian:

Δu ≈ (u\[i+1,j\] - 2u\[i,j\] + u\[i-1,j\]) / hx\^2 + (u\[i,j+1\] -
2u\[i,j\] + u\[i,j-1\]) / hy\^2

------------------------------------------------------------------------

## 3. AI Translation Experience

This project was built through an iterative debugging process
translating a heat equation solver into petsc4py.

Key issues encountered:

-   DMDA vs DMPLEX confusion\
-   Vec locking errors from incorrect array access\
-   Incorrect use of getArray / restoreArray\
-   Missing ghost updates causing stencil errors\
-   TS setup order issues (setDM, setIFunction, setUp, etc.)

------------------------------------------------------------------------

## 4. Final Design

Heat2D class: - DMDA grid - Global vector u - Gaussian initial
condition - TS Theta solver with implicit residual

------------------------------------------------------------------------

## 5. Lessons Learned

-   PETSc requires strict ownership rules for Vec access\
-   DMDA ghost regions are essential for stencil correctness\
-   Most errors were state/lifecycle issues, not math errors\
-   TS/SNES/KSP stack runs implicitly once configured correctly

------------------------------------------------------------------------

## 6. Output

The solver simulates heat diffusion where the initial Gaussian smooths
out over time.

------------------------------------------------------------------------

## 7. Dependencies

-   petsc4py\
-   PETSc\
-   NumPy\
-   Matplotlib
