# 🚀 Autonomous Lunar Landing using Proximal Policy Optimization (PPO)

A Deep Reinforcement Learning project focused on training an autonomous spacecraft agent to safely land on a designated landing pad using the **Box2D physics engine** and the **LunarLander-v3** environment.

---

# 👨‍💻 Developer Information

**Name:** Avnish Singh

**Registration Number:** 23BCE11090

**Application Number:** IN26011337

**Batch Number:** 1A

**Email ID:** avnish.23bce11090@vitbhopal.ac.in

---

# 🎯 Project Objective

The objective of this project is to train an autonomous lunar landing agent using the **Proximal Policy Optimization (PPO)** algorithm. Instead of manually designing control rules, the agent learns an optimal landing strategy through trial-and-error interactions with the environment, maximizing cumulative rewards while achieving safe and stable landings.

---

# 🌕 Environment Specifications

| Property | Detail |
|----------|--------|
| **Environment** | `LunarLander-v3` |
| **Physics Engine** | Box2D |
| **Observation Space** | 8-dimensional continuous state vector |
| **Action Space** | 4 Discrete Actions |
| **Algorithm** | Proximal Policy Optimization (PPO) |
| **Framework** | Stable-Baselines3 |

### Observation Space

The environment provides:

- Horizontal Position (`x`)
- Vertical Position (`y`)
- Horizontal Velocity (`vx`)
- Vertical Velocity (`vy`)
- Lander Angle
- Angular Velocity
- Left Leg Contact
- Right Leg Contact

### Action Space

| Action | Description |
|---------|-------------|
| **0** | Do Nothing |
| **1** | Fire Left Orientation Engine |
| **2** | Fire Main Engine |
| **3** | Fire Right Orientation Engine |

---

# 📁 Project Structure

```text
LunarLander-PPO/
│
├── models/
│   └── ppo_lunarlander.zip
│
├── logs/
│   └── training_monitor.csv
│
├── videos/
│   └── rl-video-episode-0.mp4
│
├── graphs/
│   └── learning_curve.png
│
├── train.py
├── evaluate.py
├── test.py
├── record_video.py
├── plot_training.py
├── requirements.txt
└── README.md
```

---

# ⚙️ System Requirements

- Python 3.10
- Conda (Recommended)
- Stable-Baselines3
- Gymnasium
- Box2D
- NumPy
- Matplotlib
- Pandas

---

# 🚀 Installation

## 1. Clone the Repository

```bash
git clone <repository-url>

cd LunarLander-PPO
```

## 2. Create Conda Environment

```bash
conda create -n lunar_lander python=3.10 -y

conda activate lunar_lander
```

## 3. Install Dependencies

```bash
conda install -c conda-forge swig -y

pip install -r requirements.txt
```

---

# ⚙️ Hyperparameter Configuration

| Parameter | Value |
|-----------|-------|
| **Policy** | MlpPolicy |
| **Learning Rate** | 3 × 10⁻⁴ |
| **Discount Factor (γ)** | 0.99 |
| **Batch Size** | 64 |
| **Rollout Steps** | 2048 |
| **Optimization Epochs** | 10 |
| **Clip Range** | 0.2 |

---

# ▶️ Execution Guide

## 1. Train the PPO Agent

```bash
python train.py
```

---

## 2. Evaluate the Trained Agent

```bash
python evaluate.py
```

---

## 3. Test the Agent

```bash
python test.py
```

---

## 4. Record Gameplay Video

```bash
python record_video.py
```

---

## 5. Plot Learning Curve

```bash
python plot_training.py
```

---

# 📈 Performance

The PPO agent successfully learned to perform stable lunar landings after training for approximately **500,000 timesteps**.

### Evaluation Results

| Metric | Value |
|---------|-------|
| **Mean Evaluation Score (20 Episodes)** | **170.91 ± 101.20** |
| **Training Timesteps** | 500,000 |
| **Environment** | LunarLander-v3 |

### Sample Episode Scores

| Episode | Score |
|----------|-------|
| 1 | 256.16 |
| 2 | 193.09 |
| 3 | 233.42 |
| 4 | 240.13 |
| 5 | 234.41 |

The trained policy consistently achieves high rewards and demonstrates stable landings on the designated landing pad.

---

# 🛠️ Tech Stack

| Tool / Library | Purpose |
|---------------|---------|
| **Python 3.10** | Programming Language |
| **Stable-Baselines3** | PPO Implementation |
| **Gymnasium** | Reinforcement Learning Environment |
| **Box2D** | Physics Simulation |
| **NumPy** | Numerical Computing |
| **Matplotlib** | Learning Curve Visualization |
| **Pandas** | Log Processing |
| **Conda** | Environment Management |

---

# 👤 Author

| Field | Detail |
|--------|--------|
| **Name** | Avnish Singh |
| **Registration Number** | 23BCE11090 |
| **Application Number** | IN26011337 |
| **Batch Number** | 1A |
| **Email** | avnish.23bce11090@vitbhopal.ac.in |

---

<div align="center">

### 🚀 Built using Stable-Baselines3, Gymnasium & Python

</div>
