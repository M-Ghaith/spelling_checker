# Spelling Checker

A computational linguistics tool that detects and corrects spelling typos in English sentences using lexicon lookup, edit distance, and statistical language models.

## Features

- **Typo detection** via SUBTLEXus lexicon lookup — identifies out-of-vocabulary words in sentences
- **Candidate generation** using NLTK edit distance to find the closest real words
- **Frequency-based correction** selects the most common candidate using SUBTLEXus log-frequency counts
- **Perplexity-based correction** selects the contextually best candidate using a trigram language model with Laplace smoothing

## Tech Stack

- Python 3
- Jupyter Notebook
- pandas, numpy
- NLTK (tokenization, edit distance)
- spaCy

## Quick Start

```bash
# Clone the repository
git clone https://github.com/M-Ghaith/spelling_checker.git
cd spelling_checker

# Install dependencies
pip install jupyter pandas numpy nltk spacy

# Place required data files in a CL/ directory:
#   CL/sentence_with_typos.txt
#   CL/SUBTLEXus.txt
#   CL/LM_trainingCorpus.json

# Launch the notebook
jupyter notebook spelling_checker.ipynb
```

## Future Improvements

- [ ] Add a combined frequency + perplexity scoring method to improve candidate ranking
- [ ] Integrate a contextual language model (e.g., BERT) for more accurate context-aware corrections
- [ ] Package the pipeline as a standalone CLI tool that accepts arbitrary input text
