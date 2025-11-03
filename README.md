🧠 HMM-RL Hangman Agent

A Hangman-playing AI that combines Hidden Markov Models (HMM) and Reinforcement Learning (RL) to guess letters intelligently.

⚙️ Project Overview

HMM Training: Trains separate HMMs for each word length using a given corpus to learn letter transition patterns.

RL Training: A Q-Learning agent learns to generate letter sequences that have high likelihood according to the HMMs.

Hangman Simulation: Evaluates the trained agent by simulating games of Hangman.

🧩 How It Works
🔹 HMM

Each word length has its own model to capture unique transitions.

States correspond to letters in the vocabulary.

Trained using the Baum-Welch (Forward–Backward) algorithm.

🔹 Reinforcement Learning

State: last guessed letter

Action: next letter to guess

Reward: log-likelihood of the generated sequence (from HMM)

Uses ε-greedy policy to balance exploration and exploitation.

🔹 Hangman Agent

Uses HMM likelihoods to pick the next letter that best fits the current pattern.

Falls back to simple guessing if no model exists for that word length.

🚀 How to Run

Upload corpus.txt (one word per line) in Colab.

Run the notebook cells sequentially:

1.train_hmm_models("corpus.txt")
2.train_q_agent()
3.evaluate_agent()


View performance metrics like win rate and average wrong guesses.

📘 Requirements
pip install hmmlearn numpy pandas tqdm

💡 Summary
Component	Purpose
HMM	Learns letter transition probabilities
RL (Q-Learning)	Optimizes guessing policy
Agent	Combines both for intelligent guessing
