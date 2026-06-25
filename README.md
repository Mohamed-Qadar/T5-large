# Automatic Question Generation with T5 on SQuAD

This repository documents a thesis-style experiment for automatic question generation using T5 models on the SQuAD dataset. The goal is to compare `t5-base` and `t5-large` on a filtered version of SQuAD where answers are limited to seven words or fewer, then evaluate the generated questions with both lexical and semantic metrics.

The project is designed to run end-to-end in Google Colab and includes the full training, evaluation, and inference workflow needed for a reproducible experiment.

## Project Goals

- Train T5-based question generation models on SQuAD.
- Compare `t5-base` and `t5-large` under the same preprocessing and evaluation setup.
- Measure quality with BLEU, ROUGE, METEOR, and BERTScore.
- Save trained checkpoints, tokenizers, metrics, and visualizations.
- Provide a simple inference demo for generating questions from context and answer pairs.

## Dataset

The experiment uses a filtered SQuAD dataset prepared for question generation. Each training example is based on:

- a context paragraph
- an answer span
- a target question

Only examples with short answers are kept to make the generation task more focused and consistent.

## Training Setup

The notebook workflow uses the Hugging Face ecosystem and supporting NLP libraries, including:

- `transformers`
- `datasets`
- `evaluate`
- `sentencepiece`
- `accelerate`
- `nltk`
- `rouge_score`
- `bert_score`

The Colab environment also installs plotting and optional generation utilities for analysis and demos.

## Evaluation

Model outputs are compared with multiple metrics to capture different aspects of quality:

- BLEU for n-gram overlap
- ROUGE for recall-oriented overlap
- METEOR for alignment-aware similarity
- BERTScore for semantic similarity

These metrics help show whether the larger model produces better questions than the smaller baseline.

## Expected Outputs

The experiment produces:

- trained model checkpoints
- tokenizers
- evaluation metric files
- training and validation plots
- generated question samples
- inference examples for manual inspection

## How To Run

The notebook is intended for Google Colab, but the same workflow can be adapted to a local Python environment with GPU support.

Typical steps are:

1. Install the required Python packages.
2. Load and preprocess the SQuAD dataset.
3. Fine-tune `t5-base` and `t5-large`.
4. Evaluate both models with the selected metrics.
5. Compare results and inspect generated questions.

## Repository Purpose

This repository is kept intentionally minimal so the README clearly explains the experiment, its scope, and the evaluation workflow used in the thesis.