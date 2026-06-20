# PRODIGY_GA_03 — Text Generation with Markov Chains

## Task
Implement a simple text generation algorithm using Markov chains. This task involves creating a statistical model that predicts the probability of a character or word based on the previous one(s).

## Overview
This project implements text generation using **Markov chains** in two ways:

1. **Word-level Markov chain** using the `markovify` library
2. **Character-level Markov chain** built from scratch (no library), to demonstrate understanding of the underlying algorithm

## Dataset
- *Pride and Prejudice* by Jane Austen, sourced from [Project Gutenberg](https://www.gutenberg.org/files/1342/1342-0.txt)

## What's Included
- Loading and preprocessing training text
- Building a word-level Markov model with `markovify`
- Generating full and short sentences
- Comparing different `state_size` values (1 vs 3) to show the trade-off between randomness and coherence
- A from-scratch character-level Markov chain implementation
- Generated sample text using the character-level model

## How to Run
1. Open `PRODIGY_GA_03.ipynb` in Google Colab
2. Run all cells in order: **Runtime → Run all**
3. No GPU required — runs on standard CPU runtime

## Dependencies
```
markovify
requests
```

## Key Concepts Demonstrated
- **Markov property**: the next word/character depends only on a fixed window of previous words/characters, not the full history
- **state_size / order**: controls how much context the model uses — higher values produce more coherent but less novel text, lower values produce more random but more creative text

## Results
- Generated multiple full and short sentences in the style of the source text
- Compared low vs high state_size outputs side by side
- Generated character-level text demonstrating a manually implemented Markov chain

## Reference
- [Text Generation with Markov Chains — Towards Data Science](https://towardsdatascience.com/text-generation-with-markov-chains-an-introduction-to-using-markovify-742e6680dc33/)
- [Predictive Text and Text Generation — Allison Parrish](https://github.com/aparrish/predictive-text-and-text-generation/blob/master/predictive-text-and-text-generation.ipynb)

## Author
guru-sud — Prodigy InfoTech Generative AI Internship, Task-03
