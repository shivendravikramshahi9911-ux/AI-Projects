# Sentence Parser (NLP)

Parses English sentences using a context-free grammar and extracts noun phrase chunks using `nltk`.

## What It Does
- Preprocesses and tokenizes input sentences into lowercase alphabetic tokens (`preprocess`)
- Builds syntax trees from a defined grammar using `nltk.ChartParser`
- Extracts maximal noun phrase chunks (`np_chunk`)

## How to Run
```bash
python parser.py
