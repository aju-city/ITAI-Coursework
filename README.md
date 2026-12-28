# IN3062 – Numerai Financial Dataset Analysis

## Project Overview

This project uses machine learning to analyse the Numerai Financial Dataset v6.0 and predict future stock performance.

The following machine learning models are implemented and compared:

- Linear Regression
- Decision Tree
- Random Forest
- LightGBM
- Neural Network

## Project Structure

```text
ITAI-Coursework/
│
├── data/
│   ├── train.parquet
│   ├── train_processed.parquet
│   ├── val_processed.parquet
│   └── test_processed.parquet
│
├── notebooks/
│   └── main.ipynb
│
└── README.md
```

## Requirements

The project uses Python 3 and the following libraries:

- pandas – Data loading and manipulation.
- NumPy – Numerical operations.
- Matplotlib – Data visualisation.
- scikit-learn – Machine learning models, preprocessing and evaluation.
Keras – Neural network development.

Note: All required libraries are imported within the Jupyter Notebook. They do not need to be imported manually. However, the libraries must already be installed in the Python environment before running the notebook.
## Installation and Setup

1. Clone the repository

```text
git clone https://github.com/aju-city/ITAI-Coursework.git
```

2. Navigate to the project directory

```text
cd ITAI-Coursework
```

3. Install the required Python libraries
   
```text
python -m pip install pandas numpy matplotlib seaborn scikit-learn lightgbm tensorflow pyarrow jupyter
```

4. Start Jupyter Notebook

```text
jupyter notebook
```

5. Run the project
   
```text
Open notebooks/main.ipynb and execute the notebook cells in order.
```

## Dataset

The project uses the Numerai Financial Dataset v6.0.

The original training dataset should be located at:

```text
data/train.parquet
```

The processed training, validation and testing datasets are stored in the data/ directory.

Note: If the dataset files are not included when cloning the repository, they must be downloaded separately, from the numerai website and placed in the correct directory before running the notebook.

