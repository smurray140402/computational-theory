# Computational Theory Assessment
This repository contains my work for the Computational Theory module as part of my BSc in Computing and Software Development.  

The assessment involves investigating and implementing the SHA-256 algorithm from the [**Secure Hash Standard (FIPS 180-4)**](https://csrc.nist.gov/pubs/fips/180-4/upd1/final). The implementation is developed step by step across six problems, covering the data used by SHA-256, its bitwise operations, constants, message padding and parsing, compression function and the complete hash function. 

For a general introduction to SHA-256, this [video](https://youtu.be/orIgy2MjqrA) gives a useful overview of how the algorithm works.


## Table of Contents
- [Assessment Problems](#assessment-problems)
- [Repository Structure](#repository-structure)
- [Setup](#setup)
- [References](#references)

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

### Prerequisites
- Python 3.12 or later ([download here](https://www.python.org/downloads/)), which is needed because the notebook uses f-string syntax that earlier versions do not support.
- pip, which is included with Python.
- Git ([download here](https://git-scm.com/downloads)).

You can check the installed versions in the terminal. Python should be 3.12 or later.  
```bash
python --version
pip --version
```
On some macOS and Linux systems the commands are `python3` and `pip3`.

### Step 1: Clone the repository
```bash
git clone https://github.com/smurray140402/computational-theory.git
cd computational-theory
```

### Step 2: Create a virtual environment (optional but recommended)
This keeps the packages for this project separate from others on the computer. It can be skipped, and the remaining steps work the same way. Create it with the following command.
```bash
python -m venv .venv
```
Then activate it.

**Windows**
```bash
.venv\Scripts\activate
```

**macOS or Linux**
```bash
source .venv/bin/activate
```

### Step 3: Install the required packages
```bash
pip install -r requirements.txt
```
NumPy is the only package the notebook code itself uses. The others are needed to run it in Jupyter.

### Step 4: Run the notebook
```bash
jupyter notebook problems.ipynb
```
Run every cell in order using **Run** then **Run All Cells**. Each cell with tests prints `All tests passed.` when its tests succeed. JupyterLab can be used instead with `jupyter lab problems.ipynb`.

## References
- [FIPS 180-4, Secure Hash Standard](https://doi.org/10.6028/NIST.FIPS.180-4) - The standard that defines SHA-256 and which the whole implementation follows.
- [NIST SHA-256 examples](https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/examples/SHA256.pdf) - Published example messages and hashes, used to test the padding, the compression function and the final hash.
- [Module notes](https://github.com/ianmcloughlin/computational-theory) - Course material that the padding and prime number work builds on.
- [`hashlib`](https://docs.python.org/3/library/hashlib.html) - Python's standard library SHA-256, used to test the final function.
- [NumPy documentation](https://numpy.org/doc/stable/) - The fixed-size integer types and array handling used throughout.
