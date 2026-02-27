# Corpus Linguistics Project

A Python environment for corpus linguistics analysis, including text preprocessing, POS tagging, and KWIC concordance generation.

## Quick Start

### 1. Activate Virtual Environment

```bash
# Create and activate virtual environment (first time only)
python3 -m venv corpus_env
source corpus_env/bin/activate

# On Windows use:
# corpus_env\Scripts\activate
```

### 2. Install Dependencies

```bash
# Install all required packages
pip install -r requirements.txt

# Download spaCy English model
python -m spacy download en_core_web_lg

# Download NLTK data
python -c "import nltk; nltk.download('punkt'); nltk.download('punkt_tab'); nltk.download('averaged_perceptron_tagger_eng')"

# Download Stanza English model
python -c "import stanza; stanza.download('en')"
```

### 3. Start Jupyter Notebook

```bash
jupyter notebook
```

Then open `Corpus_Linguistics_2026_lecture_4.ipynb` to get started.

## Virtual Environment Management

### Starting the Environment
```bash
# Navigate to project directory
cd /path/to/corpus_llinguistic

# Activate virtual environment
source corpus_env/bin/activate
```

### Deactivating
```bash
deactivate
```

### Recreating Environment (if needed)
```bash
# Remove old environment
rm -rf corpus_env

# Create new environment
python3 -m venv corpus_env
source corpus_env/bin/activate
pip install -r requirements.txt

# Re-download models
python -m spacy download en_core_web_lg
python -c "import stanza; stanza.download('en')"
```

## Project Structure

```
corpus_llinguistic/
├── corpus_env/              # Virtual environment
├── requirements.txt         # Python dependencies
├── README.md               # This file
├── Corpus_Linguistics_2026_lecture_4.ipynb  # Main notebook
└── A-PressReport.TXT       # Sample corpus data
```

## Key Libraries

- **NLTK**: Natural Language Toolkit for basic NLP tasks
- **spaCy**: Advanced NLP library with excellent POS tagging
- **Stanza**: Stanford's NLP library for linguistic analysis
- **pandas**: Data manipulation and analysis
- **jupyter**: Interactive notebook environment

## Common Issues & Solutions

### spaCy Model Issues
If spaCy model fails to load:
```bash
python -m spacy download en_core_web_lg --force
```

### NLTK Download Issues
If NLTK data fails to download:
```python
import nltk
nltk.download('all', quiet=True)
```

### Memory Issues
For large texts, increase spaCy's max length:
```python
import spacy
nlp = spacy.load('en_core_web_lg')
nlp.max_length = 2000000  # Increase as needed
```

## Author

Muhammad Mushoffa
