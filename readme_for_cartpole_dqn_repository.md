# Deep Q-Network (DQN) on CartPole-v1

This repository contains the implementation and experimental results for training a **Deep Q-Network (DQN)** agent to solve the `CartPole-v1` control environment from Gymnasium, completed as part of the **Computational Cognitive Science** course.

## Overview

The objective of this project is to balance a pole upright on a moving cart by applying discrete forces (left or right). A DQN agent with Experience Replay and a Target Network is trained to approximate the optimal action-value function $Q^*(s, a)$.

## Repository Structure

```text
cartpole-dqn/
├── README.md
├── requirements.txt
├── .gitignore
├── cartpole_dqn_8_tasks.ipynb
└── assets/
    ├── fig_env.png
    ├── fig_random_baseline.png
    └── fig_state_dynamics.png
```

## Model Architecture

- **Input Layer:** 4 features (Cart Position, Cart Velocity, Pole Angle, Pole Angular Velocity)
- **Hidden Layer 1:** 128 neurons with ReLU activation
- **Hidden Layer 2:** 128 neurons with ReLU activation
- **Output Layer:** 2 neurons (Q-values for Left and Right actions)

## Key Results

| Metric | Average Reward |
| :--- | :--- |
| **Random Agent Baseline** | ~22.3 |
| **Best Validation Reward** | 422.6 |
| **Final Test Reward (100 unseen episodes)** | 444.4 |

*(Note: Ensure the numbers above match your final executed run in the notebook and report.)*

## Installation & Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Install the required dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the notebook:**
   Open `cartpole_dqn_8_tasks.ipynb` in Jupyter Notebook or Google Colab and run all cells sequentially.

## Author

-Team Members
No.	Name	ID
1	Menna Salama Hassan	4231019
2	Yara Talaat Hassan	4241250
3	Omar Mohamed Soliman Omar	4241465
4	Nour Harby Mahmoud	4241471
5	Aya Kamel Zakher	4241640
6	Marenous Ashraf Gaber	4241642
7	Fares Gamil Nagy	4241643
8	Reham Ibrahim Mohamed	4241654

