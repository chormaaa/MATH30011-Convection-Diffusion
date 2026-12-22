# Solving Convection–Diffusion Problems

**Author:** Ting Wang Ng  
**Module:** MATH30011 Mathematics Project  
**Institution:** University of Manchester  
**Academic Year:** 2026/27  

## Overview

This repository contains the Python implementation supporting the numerical investigations presented in the project report *Solving Convection–Diffusion Problems*.

The project investigates central finite-difference approximations of the steady one-dimensional convection-diffusion problem

$$
-u''(x)+wu'(x)=1,\qquad x\in(0,1),
$$

subject to the homogeneous Dirichlet boundary conditions $u(0)=u(1)=0$.

Particular attention is given to the influence of convection strength and mesh allocation on the accuracy and convergence of the numerical approximations.

The numerical investigations include:

- Numerical oscillations and the mesh Péclet number.
- Maximum-norm and weighted discrete L²-norm convergence.
- Spatial distribution of numerical errors.
- Comparison of uniform, Shishkin and Shishkin-type meshes.
- Investigation of a logarithmically modified error model.

## Repository Structure

- `convection_diffusion.ipynb`: Python implementation and numerical results.
- `requirements.txt`: Required Python packages.
- `figures/`: PDF figures presented in the project report.

## Notebook Structure

| Notebook Section | Corresponding Report Section |
| --- | --- |
| 1. Analytical Solution | Section 2 |
| 2. Uniform Mesh Implementation | Sections 3 and 4.1 |
| 3. Numerical Investigations on Uniform Meshes | Section 4 |
| 4. Shishkin Mesh Numerical Experiments | Sections 5 and 6 |

## Requirements

- Python 3
- NumPy
- Matplotlib
- Jupyter Notebook

## Reproducing the Numerical Results

- Download or clone this repository.
- Navigate to the project directory in a terminal.
- Install the required Python packages:

  ```bash
  python -m pip install -r requirements.txt
  ```

- Launch Jupyter Notebook:

  ```bash
  jupyter notebook
  ```

- Open `convection_diffusion.ipynb`.
- Restart the kernel and run all cells in order.

The numerical results are displayed within the notebook,
and the figures presented in the report are automatically
saved as PDF files in the `figures/` directory.

Additional numerical results are included for parameter
combinations not individually presented in the report.