HMM-RL Hangman Agent
This project implements a Hangman agent that uses a Hidden Markov Model (HMM) combined with Reinforcement Learning (RL) to improve its letter guessing strategy.

Project Structure
HMM Training: Trains separate HMM models for words of different lengths based on a provided corpus.
RL Training: Trains a Q-Learning agent to generate sequences of letters that have high likelihood according to the trained HMM models.
Hangman Simulation: Evaluates the trained HMM-based agent by simulating multiple games of Hangman.
How to Run
Upload Corpus: Ensure you have a text file named corpus.txt in your Colab environment. This file should contain a list of words, one word per line, that will be used to train the HMM models.
Run Notebook Cells: Execute the notebook cells sequentially from top to bottom.
HMM Details
Separate HMMs are trained for each word length to capture length-specific letter transition patterns.
The state space of each HMM corresponds to the vocabulary size.
Baum-Welch (Forward-Backward) algorithm with scaling is used for training.
RL Details
A Q-Learning agent is trained to generate sequences of letters (represented as indices) that maximize the log-likelihood according to the HMM.
The state of the RL agent is the index of the last generated letter.
The action is the index of the next letter to generate.
The reward is based on the log-likelihood of the sequence generated so far.
Hangman Agent Evaluation
The HMMAgent uses the trained length-specific HMMs to guess letters.
For a given Hangman pattern, the agent evaluates the likelihood of filling in the blanks with each possible un-guessed letter.
The letter that results in the highest hypothetical likelihood for the pattern is chosen as the guess.
A simple fallback strategy is used if no model is available for a specific word length or if the likelihood calculation doesn't yield a clear best guess.
The final score is calculated based on the number of wins, wrong guesses, and repeated guesses over a set number of simulated games.
