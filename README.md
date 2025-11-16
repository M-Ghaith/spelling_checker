# Spelling Checker

A computational linguistics project implementing a statistical spelling correction system using n-gram language models, edit distance algorithms, and lexicon-based frequency analysis.

## Overview

This project explores different approaches to automatic spelling correction by comparing:
- **Edit distance-based candidate generation**: Finding words with minimal character-level edits
- **Frequency-based selection**: Using word frequency from the SUBTLEXus corpus
- **Perplexity-based selection**: Leveraging a trigram language model to select contextually appropriate corrections

## Implementation

The notebook (`spelling_checker.ipynb`) contains a complete implementation including:

### Language Model (`LM` class)
- **N-gram support**: Configurable n-gram size (default: bigrams)
- **Laplace smoothing**: Add-k smoothing with configurable k parameter
- **Perplexity calculation**: Evaluates sentence likelihood under the trained model
- **Vocabulary management**: Automatic extraction from training corpus

### Spelling Correction Pipeline
1. **Task 1**: Statistical language model implementation with complete docstrings
2. **Task 2a**: Lexicon-based typo detection (words not in SUBTLEXus)
3. **Task 2b**: Discussion of context-aware typo detection methods
4. **Task 3**: Edit distance-based candidate generation using NLTK
5. **Task 4**: Best candidate selection by word frequency (log10 frequency from SUBTLEXus)
6. **Task 5**: Best candidate selection by perplexity under a trigram model (k=0.01)
7. **Task 6**: Comparative analysis of frequency vs. perplexity approaches

## Data Requirements

The notebook requires the following data files (not included in this repository):

- **`sentence_with_typos.txt`**: Tab-separated file with sentence IDs and sentences containing typos
- **`SUBTLEXus.txt`**: SUBTLEXus lexicon with word frequency counts from movie subtitles
- **`LM_trainingCorpus.json`**: Pre-processed corpus as a list of tokenized sentences for training the language model

**Note**: The notebook references these files in a `CL/` subdirectory. You'll need to obtain these datasets separately and adjust file paths accordingly.

## Installation & Usage

1. **Clone the repository**:
   ```bash
   git clone https://github.com/M-Ghaith/spelling_checker.git
   cd spelling_checker
   ```

2. **Install dependencies**:
   ```bash
   pip install jupyter pandas numpy nltk spacy
   ```

3. **Prepare data files**: Place the required data files in a `CL/` directory or update the paths in the notebook

4. **Run the notebook**:
   ```bash
   jupyter notebook spelling_checker.ipynb
   ```

## Key Features

- **Multiple correction strategies**: Compare edit distance, frequency, and language model approaches
- **Tie-breaking logic**: Handles multiple candidates with same scores using edit distance and alphabetical ordering
- **Efficient implementation**: Uses NLTK's edit distance and pandas for data manipulation
- **Comprehensive evaluation**: Generates JSON output files for each task

## Results

The notebook compares three approaches:
- **Frequency-based**: Selects the most common word (by SUBTLEXus frequency)
- **Perplexity-based**: Selects the word that minimizes sentence perplexity under a trigram model
- **Baseline comparison**: Results compared against Grammarly.com suggestions

The analysis shows that combining both frequency and perplexity information could lead to better results, and suggests that modern contextual models (BERT, GPT) might provide superior performance.

## License

This project is licensed under the MIT License.


