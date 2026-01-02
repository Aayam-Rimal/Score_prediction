# Student Score Prediction

A machine learning project to predict student exam scores based on various demographic and academic factors. This is a Kaggle competition submission.

## Project Overview

This project aims to build predictive models that can accurately forecast student exam scores using features like:
- Gender
- Internet access
- Sleep quality
- Facility rating
- Exam difficulty
- Study method
- Course information
- And other relevant student metrics

## Current Status

**Stage**: Early development with base model implementation

### Current Model
- **Base Model**: Linear Regression
- **Evaluation Metric**: Root Mean Squared Error (RMSE)

This serves as a reference baseline. Additional models will be added in future iterations.

## Installation

### Requirements
- Python 3.x
- pandas
- numpy
- scikit-learn
- category_encoders
- matplotlib
- seaborn

### Setup

1. Clone or download this repository
2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Data

The project uses three CSV files:
- `train.csv` - Training dataset with labeled exam scores
- `test.csv` - Test dataset for predictions
- `sample_submission.csv` - Sample submission format for Kaggle

## Notebook Structure

The main analysis and modeling is done in `main.ipynb`:

1. **Data Loading** - Import and explore the training data
2. **Data Exploration** - Check for missing values
3. **Feature Engineering** - Encode categorical features using OneHotEncoder
4. **Base Model** - Implement Linear Regression as a reference model
5. **Evaluation** - Calculate RMSE on test set

## Features Implemented

✅ Data loading and preprocessing  
✅ Categorical feature encoding (OneHotEncoder)  
✅ Train-test split with random state  
✅ Base Linear Regression model  
✅ RMSE evaluation  

## Future Work

- [ ] Implement additional regression models (Ridge, Lasso, ElasticNet)
- [ ] Add ensemble methods (Random Forest, Gradient Boosting)
- [ ] Feature scaling and normalization
- [ ] Cross-validation and hyperparameter tuning
- [ ] Model comparison and selection
- [ ] Generate final predictions for test set

## How to Run

1. Open `main.ipynb` in Jupyter Notebook or JupyterLab
2. Run cells sequentially to:
   - Load and preprocess the data
   - Train the base model
   - View RMSE results

## Usage

To make predictions on new data:
```python
# After model training
new_predictions = model.predict(X_test)
```

## Contributing

This is a personal learning project. Updates and new models will be added regularly.

## License

Open source - feel free to use and modify as needed.

---

**Note**: This README will be updated as new models and features are added to the project.
