# Computational Theory Assessment
This repository contains my work for the Computational Theory module as part of my BSc in Computing and Software Development.  

The assessment involves investigating and implementing the SHA-256 algorithm from the [**Secure Hash Standard (FIPS 180-4)**](https://csrc.nist.gov/pubs/fips/180-4/upd1/final). The implementation is developed step by step across six problems, covering the data used by SHA-256, its bitwise operations, constants, message padding and parsing, compression function and the complete hash function. 

For a general introduction to SHA-256, this [video](https://youtu.be/orIgy2MjqrA?si=iZDWtHPXjTfIvp7Q) gives a useful overview of how the algorithm works.


## Table of Contents
- [Assessment Problems](#assessment-problems)
- [Repository Structure](#repository-structure)
- [Setup](#setup)

## Assessment Problems
The notebook is organised into the following problems:

1. **Representing SHA-256 Data** - Investigating how the different types of data used by SHA-256 can be represented in Python.
2. **SHA-256 Bitwise Operations** - Implementing and testing the bitwise functions used by SHA-256.
3. **Generating the SHA-256 Constants** - Generating and verifying the constants used by SHA-256.
4. **Padding and Parsing Messages** - Implementing SHA-256 message padding and parsing messages into blocks.
5. **The SHA-256 Compression Function** - Implementing the compression algorithm and its 64 rounds.
6. **Complete SHA-256** - Combining the previous components into a complete SHA-256 implementation and comparing the results with Python's `hashlib.sha256`.

## Repository Structure
```
computational-theory/  
├── README.md                          # Project overview and setup instructions  
├── problems.ipynb                     # Main notebook containing the investigation, explanations, implementations and tests.  
├── requirements.txt                   # Python packages required to run the notebook.  
├── AGENTS.md                          # Guidelines provided for AI-assisted work on the assessment.  
└── .gitignore                         # Files and folders excluded from version control.  
```

## Setup
Make sure Python and pip are installed. You can check this in the terminal:  
```bash
python --version
pip --version
```

### Step 1: Clone the repository
```bash
git clone https://github.com/smurray140402/computational-theory.git
cd computational-theory
```

### Step 2: Install the required packages
```bash
pip install -r requirements.txt
```

### Step 3: Run the notebook
```bash
jupyter notebook problems.ipynb
```