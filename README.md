# Physics-Informed Neural Networks for Forward and Inverse Structural Vibration

This repository contains codes developed during my **SURGE 2025 Internship** at IIT Kanpur, Department of Mechanical Engineering.

## 📌 Project Overview
We use Physics-Informed Neural Networks (PINNs) to solve forward and inverse vibration problems for:
- Spring-Mass-Damper Systems
- 1D Rods
- 2D Plates
- Circular Rings

PINNs are trained to satisfy governing PDEs and boundary/initial conditions, achieving <5% error compared to analytical solutions.

## 📂 Repository Structure
- `spring_mass_damper/` — Forward & inverse problems for varying damping.
- `rod_1D/` — Fixed-fixed rod vibration forward & inverse problems.
- `plate_2D/` — Simply supported rectangular plate.
- `circular_ring/` — Radial/tangential coupled vibration of tyre-shaped rings.

## 🛠 Technologies Used
- Python
- DeepXDE, TensorFlow, NumPy, Matplotlib
- SymPy for analytical solutions

## 📜 Reference
Seth, S. P., "Physics-Informed Neural Network for Forward and Inverse Structural Vibration Analysis", SURGE 2025, IIT Kanpur.
