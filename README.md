# Python Sampling Techniques

This project demonstrates different **data sampling techniques** using Python on a randomly generated student dataset.

## Overview

A dataset of 100 students is created using NumPy and Pandas. The notebook explores population distribution and applies three sampling methods.

## Sampling Techniques Covered

1. **Simple Random Sampling**
   - Selects 10 students randomly.
   - Uses a fixed random state for reproducibility.

2. **Systematic Sampling**
   - Selects students at regular intervals.
   - Uses a random starting position and a sampling interval.

3. **Stratified Sampling**
   - Selects 20 students while maintaining department proportions.
   - Uses Scikit-learn's `train_test_split()`.

## Dataset

The dataset is generated within the notebook and contains 100 student records with these columns:

- `Student_ID`
- `Name`
- `Gender`
- `Department`
- `Marks`

## Visualizations

- Population vs. selected sample scatter plot.
- Population and stratified sample department comparison using a bar chart.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Installation

Install the required libraries:

```bash
pip install numpy pandas matplotlib scikit-learn
```

## How to Run

1. Clone this repository.
2. Open `Sampling.ipynb` in Jupyter Notebook or Google Colab.
3. Run the cells sequentially to generate the dataset and explore the sampling techniques.

## Project Structure

```text
python-sampling-techniques/
│
├── Sampling.ipynb
└── README.md
```

## Learning Objective

To understand how different sampling techniques select representative subsets from a population and how their distributions compare.
