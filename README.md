# Cliff Walking using Q-Learning

## 📌 Project Overview

This project implements **Q-Learning**, a model-free Reinforcement Learning algorithm, to train an intelligent agent to navigate the Cliff Walking environment.

The agent learns to reach the goal from the starting position while avoiding the cliff. It improves its decisions through trial and error by receiving rewards and penalties from the environment.

## 🎯 Objective

- Understand the working of Q-Learning.
- Train an agent using Reinforcement Learning.
- Learn the optimal path from the starting point to the goal.
- Avoid falling into the cliff to maximize cumulative rewards.

## 🛠️ Technologies Used

- Python
- NumPy
- Gymnasium
- Random

## 🧠 Algorithm: Q-Learning

Q-Learning is a model-free Reinforcement Learning algorithm that learns the best action to take in a particular state.

The agent maintains a Q-table containing values for every state-action pair.

**Q-Learning Update Formula:**

\[
Q(s,a) \leftarrow Q(s,a)+
\alpha[r+\gamma\max Q(s',a')-Q(s,a)]
\]

Where:
- **Q(s,a):** Current Q-value
- **α (Alpha):** Learning rate
- **γ (Gamma):** Discount factor
- **r:** Reward received
- **s':** Next state

## ⚙️ Environment Details

The project uses the `CliffWalking-v1` environment from Gymnasium.

- Total States: 48
- Total Actions: 4
- Starting Position: Bottom-left corner
- Goal Position: Bottom-right corner
- Cliff: Dangerous region between the start and goal.

### Available Actions

| Action | Movement |
|---|---|
| 0 | Up |
| 1 | Right |
| 2 | Down |
| 3 | Left |

## 📊 Hyperparameters

| Parameter | Value |
|---|---:|
| Learning Rate (Alpha) | 0.5 |
| Discount Factor (Gamma) | 0.99 |
| Exploration Rate (Epsilon) | 0.1 |
| Training Episodes | 500 |

## 🔄 Working Process

1. Initialize the CliffWalking environment.
2. Create a Q-table with 48 states and 4 actions.
3. Initialize all Q-values with zero.
4. Select actions using the Epsilon-Greedy policy.
5. Perform actions and observe rewards.
6. Update Q-values using the Q-Learning formula.
7. Repeat the process for 500 episodes.
8. Use the trained Q-table to select the best action and reach the goal.

## 📈 Results

After training, the agent learns to navigate the environment and reach the goal while avoiding the cliff.

**Final Evaluation:**

- Total Reward: -13
- Episode Length: 13 steps

The trained agent successfully reaches the goal in 13 steps during the final evaluation.

## 🚀 How to Run the Project

**Step 1:** Clone the repository.

```bash
git clone <your-repository-link>
```

**Step 2:** Install the required libraries.

```bash
pip install numpy gymnasium
```

**Step 3:** Open the Jupyter Notebook.

```bash
jupyter notebook
```

**Step 4:** Open `Cliff_walking(Q-LEARNING).ipynb` and run all cells.

## 📂 Project Structure

```text
Cliff-Walking-Q-Learning/
│
├── Cliff_walking(Q-LEARNING).ipynb
└── README.md
```

## 📚 Key Learnings

- Understanding Reinforcement Learning.
- Implementation of the Q-Learning algorithm.
- Working with Q-tables.
- Understanding Exploration vs. Exploitation.
- Applying the Epsilon-Greedy policy.
- Training an agent through rewards and penalties.

## 👩‍💻 Author

**Nikita Sharma**

B.Tech Computer Science Student

---

⭐ If you find this project useful, consider giving this repository a star!
