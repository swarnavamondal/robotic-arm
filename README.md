# Robotic Arm (3-DOF)

Python implementation of kinematics for a **3 degree-of-freedom (3-DOF) robotic arm**, covering forward kinematics (FK), inverse kinematics (IK), trajectory interpolation, and a 2D simulation.

## Overview

This project explores how a 3-DOF arm moves:

- **Forward kinematics (FK):** given joint angles, compute where the end effector ends up.
- **Inverse kinematics (IK):** given a target position, compute the joint angles needed to reach it.
- **Interpolation:** generate smooth motion between positions or joint configurations.
- **2D simulation:** visualize the arm's motion.

## Project Structure

```
robotic-arm/
├── interpolation/          # Interpolation / trajectory generation code
├── 2d_simulation.py        # 2D visualization of the arm
├── forward_kinetics.py     # Early forward kinematics implementation
├── fk_3dof.py              # Forward kinematics for the 3-DOF arm
├── fk_class.py             # Forward kinematics as a reusable class
├── FK_from_controls.py     # Forward kinematics driven by control inputs
├── IK.py                   # Inverse kinematics (general / initial version)
├── IK_3dof.py              # Inverse kinematics for the 3-DOF arm
├── angles.py               # Angle helpers
└── README.md
```

> File descriptions are inferred from file names. Update them if any file does something different.

## Getting Started

### Prerequisites

- Python 3.8+
- Libraries used by the scripts. Likely `numpy` and `matplotlib` for math and plotting; check the imports at the top of each file and adjust this list.

### Installation

```bash
git clone https://github.com/swarnavamondal/robotic-arm.git
cd robotic-arm
pip install numpy matplotlib
```

### Usage

Run any script directly, for example:

```bash
# Forward kinematics for the 3-DOF arm
python fk_3dof.py

# Inverse kinematics for the 3-DOF arm
python IK_3dof.py

# 2D simulation
python 2d_simulation.py
```

## Background

For a planar arm with link lengths *L1, L2, L3* and joint angles *θ1, θ2, θ3*, forward kinematics computes the end-effector position by chaining each link's rotation and translation. Inverse kinematics solves the reverse problem and may have multiple solutions (e.g. elbow-up vs. elbow-down) or none if the target is out of reach.

## Roadmap

- [ ] Add link lengths and joint limits as configurable parameters
- [ ] Handle unreachable targets in IK gracefully
- [ ] Animate trajectories in the 2D simulation
- [ ] Extend to a full 3D simulation
- [ ] Add a `requirements.txt`
- [ ] Remove `__pycache__/` from the repo and add a `.gitignore`

## Contributing

Suggestions and pull requests are welcome. Please open an issue first for larger changes.

## Author

**Swarnava Mondal**: [@swarnavamondal](https://github.com/swarnavamondal)
