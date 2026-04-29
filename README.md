# House Price Prediction

This project performs exploratory data analysis and predictive modeling on house price data to understand the factors affecting house prices and build a prediction model.

## Dataset

The project uses the House Prices dataset, which contains information about residential properties in Ames, Iowa. The dataset includes:

- **train.csv**: Training dataset with 79 explanatory variables describing various aspects of residential homes
- **test.csv**: Test dataset for making predictions
- **data_description.txt**: Detailed description of all features in the dataset

## Analysis Overview

The Jupyter notebook (`house-price.ipynb`) performs comprehensive analysis including:

### Data Exploration
- Basic data inspection (shape, data types, summary statistics)
- Missing value analysis
- Distribution analysis of target variable (SalePrice)

### Data Cleaning
- Handling missing values (dropping columns with >40% missing, imputing others)
- Outlier detection and removal using IQR method
- Duplicate removal

### Feature Engineering
- Encoding categorical variables
- Feature scaling and transformation
- Correlation analysis

### Modeling
- Train-test split
- Model selection and training
- Performance evaluation

## Requirements

- Python 3.x
- Jupyter Notebook
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

## Installation

1. Clone the repository
2. Install required packages:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
4. Open `house-price.ipynb` and run the cells

## Usage

Run through the notebook cells sequentially to:
1. Load and explore the data
2. Clean and preprocess the data
3. Perform exploratory data analysis
4. Build and evaluate prediction models

## Results

The analysis provides insights into:
- Key factors influencing house prices
- Model performance metrics
- Feature importance rankings

## Contributing

Feel free to contribute by:
- Improving the analysis
- Adding new features
- Optimizing the models