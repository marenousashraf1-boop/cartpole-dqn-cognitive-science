# Deep Q-Network (DQN) on CartPole-v1

This repository contains the implementation and experimental results for training a **Deep Q-Network (DQN)** agent to solve the `CartPole-v1` control environment from Gymnasium. It was completed as the project of the **Computational Cognitive Science** course (Fall 2026, Prof. Alaa E. Abdel-Hakim).

## Overview

The objective is to balance a pole upright on a moving cart by pushing the cart left or right. A DQN agent with **Experience Replay** and a **Target Network** is trained to approximate the optimal action-value function $Q^*(s, a)$. The notebook walks through the project in stages: environment exploration and a random baseline, the replay buffer and Q-network, the full training pipeline with validation, visualization and analysis, a hyperparameter sweep, and an architecture comparison.

## Repository Structure

```text
cartpole-dqn-cognitive-science/
├── README.md
├── project_requirements.txt
├── cartpole-dqn-cognitive-science.ipynb   # main notebook (all tasks, with outputs)
├── cartpole_dqn.pth                       # trained model + training/validation curves
├── cartpole_agent.gif                     # trained agent balancing the pole
├── cartpole_random.gif                    # random agent, for comparison
├── results_summary.json                   # main numbers of every experiment
├── hp_results.csv                         # hyperparameter sweep results
├── architecture_results.csv               # architecture comparison results
├── fig_env.png
├── fig_random_baseline.png
├── fig_state_dynamics.png
├── fig_training_progress.png
├── fig_epsilon_vs_reward.png
├── fig_policy.png
├── fig_hyperparameters.png
└── fig_architectures.png
```

## Model Architecture

- **Input layer:** 4 features (cart position, cart velocity, pole angle, pole angular velocity)
- **Hidden layer 1:** 128 neurons, ReLU
- **Hidden layer 2:** 128 neurons, ReLU
- **Output layer:** 2 neurons (Q-values for push left and push right)

Total: 17,410 parameters.

## Training Setup

| Setting | Value |
| :--- | :--- |
| Episodes | 500 |
| Learning rate (Adam) | 1e-3 |
| Discount factor | 0.99 |
| Batch size | 64 |
| Replay buffer capacity | 10,000 |
| Target network update | every 10 episodes |
| Epsilon schedule | exponential decay from 1.0 to 0.01 |
| Random seed | 42 |

Training uses one environment. A separate validation environment (fixed seeds) evaluates the greedy policy every 50 episodes, and the best checkpoint is kept. The final test uses 100 unseen episodes.

## Key Results

| Metric | Value |
| :--- | :--- |
| Random agent baseline | 22.3 average reward |
| Best validation reward (5 episodes) | 422.6 |
| Final test reward (100 unseen episodes) | **444.4** |

**Architecture comparison** (500 episodes each):

| Architecture | Parameters | Best validation | Test reward |
| :--- | :--- | :--- | :--- |
| Shallow (4-128-128-2) | 17,410 | 422.6 | 444.4 |
| Deep (4-256-128-64-2) | 42,562 | 500.0 | 500.0 |
| Wide (4-512-2) | 3,586 | 237.4 | 234.7 |

**Hyperparameter sweep** (11 configurations, 200 episodes each): a learning rate of 1e-3 gave the best results, with hidden sizes 64 and 128 both reaching a best validation reward of 500.0. See `hp_results.csv` and `fig_hyperparameters.png` for all configurations.

All results come from a single seed (42), so small differences between configurations should not be over-interpreted. Exact numbers vary across hardware and library versions.

## Installation & Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com/marenousashraf1-boop/cartpole-dqn-cognitive-science.git
   cd cartpole-dqn-cognitive-science
   ```

2. **Install the required dependencies:**
   ```bash
   pip install -r project_requirements.txt
   ```

3. **Run the notebook:**
   Open `cartpole-dqn-cognitive-science.ipynb` in Jupyter Notebook or Google Colab and run all cells sequentially. The notebook saves the model, figures, GIFs and result files to its working directory.

## Team Members

| No. | Name | ID |
| :--- | :--- | :--- |
| 1 | Menna Salama Hassan | 4231019 |
| 2 | Yara Talaat Hassan | 4241250 |
| 3 | Omar Mohamed Soliman Omar | 4241465 |
| 4 | Nour Harby Mahmoud | 4241471 |
| 5 | Aya Kamel Zakher | 4241640 |
| 6 | Marenous Ashraf Gaber | 4241642 |
| 7 | Fares Gamil Nagy | 4241643 |
| 8 | Reham Ibrahim Mohamed | 4241654 |
