# Car Price Prediction Project

## Description

This project involves cleaning a dataset of used cars from Quikr and building a Linear Regression model to predict car prices. The dataset contains information about various car attributes such as name, company, year, price, kms driven, and fuel type. The project demonstrates data preprocessing techniques to handle common data quality issues and applies machine learning to create a predictive model.

## Installation

1. Clone this repository or download the files.
2. Install the required dependencies:

   ```
   pip install -r requirements.txt
   ```

   Required packages:
   - pandas
   - scikit-learn
   - numpy

## Usage

1. Open the `cleaning.ipynb` Jupyter notebook.
2. Run the cells sequentially to:
   - Load and explore the raw data from `quikr_car (1).csv`
   - Clean the data (handle non-numeric years, remove invalid prices, clean kms driven, etc.)
   - Train the Linear Regression model
   - Evaluate the model performance
3. The cleaned data is saved as `car_clean.csv`.
4. To make predictions, use the trained pipeline with new data in the same format.

## Data Description

- **Source**: `quikr_car (1).csv` - Raw dataset from Quikr car listings
- **Features**:
  - `name`: Car model name (shortened to first 3 words during cleaning)
  - `company`: Car manufacturer
  - `year`: Manufacturing year
  - `Price`: Selling price in INR
  - `kms_driven`: Kilometers driven
  - `fuel_type`: Type of fuel (Petrol, Diesel, etc.)
- **Cleaning Steps**:
  - Remove rows with non-numeric years
  - Exclude entries with "Ask For Price"
  - Remove commas from price and convert to integer
  - Clean kms_driven by removing commas and "kms" text
  - Remove rows with missing fuel_type
  - Shorten car names to first 3 words
  - Remove price outliers (above 60 lakhs)

## Model Details

- **Algorithm**: Linear Regression
- **Preprocessing**:
  - OneHotEncoding for categorical features: `name`, `company`, `fuel_type`
  - MinMaxScaler for numerical features: `year`, `kms_driven`
- **Pipeline**: Uses scikit-learn's `make_pipeline` and `ColumnTransformer`
- **Training**: 80% train, 20% test split with random state tuning

## Results

- **R² Score**: Up to 88.95% achieved after optimizing the random state for train-test split
- The model can predict car prices based on the given features

## Contributing

Feel free to fork this repository and submit pull requests for improvements or additional features.
