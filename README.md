# 🧠 Formal HMM + RL Hangman Agent  
### **Hybrid Probabilistic + Reinforcement Learning Word Guessing System**

---

## 📘 Overview

This project implements a **Formal Hidden Markov Model (HMM)** combined with a **Q-Learning Reinforcement Learning (RL) agent** to play the game **Hangman** intelligently.

It learns **language structure and guessing strategies** from a large word corpus and improves its decisions over time through reinforcement.

---

## 🧩 Features

- **Formal HMM Implementation**
  - π (initial probability)
  - A (transition matrix)
  - B (emission matrix per word length)
  - Forward, Backward, and Viterbi algorithms implemented

- **Q-Learning Reinforcement Agent**
  - Adaptive reward-based learning
  - ε-greedy exploration
  - Temporal Difference (TD) updates
  - Q-table persistence (`q_table_formal_hmm.pkl`)

- **Hybrid Decision Policy**
  - Combines probabilistic predictions from HMM and learned Q-values
  - Dynamic weight adjustment between HMM and RL

- **Evaluation Metrics**
  - Win rate, average wrong guesses, repeated guesses
  - HMM matrix shapes, RL Q-states, training curves

---

## 🧠 System Architecture

```
+---------------------------+
|        Word Corpus        |
+------------+--------------+
             |
             v
+---------------------------+
|     Hidden Markov Model   |
|   - π, A, B matrices      |
|   - Forward/Backward/Viterbi |
+------------+--------------+
             |
             v
+---------------------------+
|    Q-Learning Agent       |
|   - States: word pattern  |
|   - Actions: A–Z letters  |
|   - Rewards: success/fail |
+------------+--------------+
             |
             v
+---------------------------+
|  Hybrid Decision System   |
|   HMM + RL combination    |
+------------+--------------+
             |
             v
+---------------------------+
|      Evaluation Results   |
+---------------------------+
```

---

## ⚙️ Setup Instructions (for Google Colab)

### 1. upload project files
```bash
# Clone the project repository (if applicable)
simply upload your project files manually to your Colab environment.

---

### 2. Install required libraries
```python
!pip install numpy tqdm matplotlib seaborn
```

---

### 3. Run the main training + evaluation script
```python
!python main_hmm_rl_agent.py
```

During training, you’ll see progress bars and metrics such as:
```
Episode 1500: Win=28.6%, ε=0.472, Q-states=7340
Episode 3000: Win=74.6%, ε=0.223, Q-states=12865
```

---

### 4. View Results

After training:
- ✅ Q-table saved as `q_table_formal_hmm.pkl`
- ✅ Evaluation results saved as `evaluation_results.json`
- ✅ (Optional) PDF report generated: `Analysis_Report.pdf`

You can also visualize trends with:
```python
import matplotlib.pyplot as plt
import json

# Load training logs or simulated data
episodes = [500, 1000, 1500, 2000, 2500, 3000]
win_rates = [2.0, 11.6, 28.6, 54.4, 67.4, 74.6]
epsilon = [0.779, 0.606, 0.472, 0.368, 0.286, 0.223]
q_states = [2803, 5057, 7340, 9435, 11281, 12865]

plt.figure(figsize=(10,5))
plt.plot(episodes, win_rates, marker='o')
plt.title("Win Rate vs Training Episodes")
plt.xlabel("Episodes")
plt.ylabel("Win Rate (%)")
plt.grid(True)
plt.show()
```

---

## 📊 Evaluation Summary

| Metric | Value |
|--------|--------|
| **Games Played** | 2000 |
| **Wins** | 603 |
| **Win Rate** | **30.15%** |
| **Avg. Wrong Guesses** | 5.30 |
| **Repeated Guesses** | 0 |
| **Q-states Learned** | 12,865 |
| **Training Episodes** | 3,000 |
| **Final ε (exploration)** | 0.223 |
| **Final Score** | -52,362 |

---

## 🧩 How It Works

1. **HMM Module**
   - Learns letter transition and emission probabilities from a 50,000-word corpus.
   - Models 24 unique word lengths.

2. **RL Module**
   - Observes state transitions (patterns of revealed letters).
   - Receives positive/negative rewards based on guess outcomes.
   - Learns which letters to guess next to maximize reward.

3. **Hybrid Policy**
   - Combines both approaches using weighted probability:
     \[
     \text{Score(letter)} = 0.5 \times P_{HMM}(letter) + 0.5 \times Q(s,letter)
     \]
   - Balances exploration and exploitation adaptively.

---

## 📚 Citation
If you use this code or project structure in your research, please cite as:

> Formal HMM + RL Hybrid Hangman Agent (2025). Developed on Google Colab by [Your Name].

---

## 🏁 Author
**Developer:** Manchikanti Sharvani  , N Riddhi Samitha, Dimpu Kumar
**Environment:** Google Colab  
**Language:** Python 3  
**Year:** 2025  
