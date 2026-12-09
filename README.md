# Predicting Used Car Asking Prices in Saudi Arabia

ISE 291 Introduction to Data Science, Term 261

This project estimates the asking price of a used car in Saudi riyals from details like model year, mileage, make and engine size. The dataset contains 8,248 listings collected from Syarah in 2021. After cleaning the data, we used 5,474 listings and 11 input variables.

We compared multiple linear regression, Ridge and Lasso using five-fold cross-validation on the training set. Lasso had the lowest validation mean absolute error (MAE). On the separate test set, its MAE was 25,738 SAR and its R² was 0.53. The model estimates the advertised price and can help compare similar listings.

## Run the notebook

1. Download version 3 of the [Saudi Arabia Used Cars Dataset](https://www.kaggle.com/datasets/turkibintalib/saudi-arabia-used-cars-dataset) from Kaggle.
2. Extract `UsedCarsSA_Unclean_EN.csv` into the same folder as [ISE291_Saudi_Used_Car_Prices.ipynb](ISE291_Saudi_Used_Car_Prices.ipynb).
3. Install the Python packages, then open the notebook in Jupyter and run all cells.

```bash
python -m pip install jupyter pandas numpy scipy matplotlib "scikit-learn>=1.1"
jupyter notebook
```

The notebook includes the saved plots and results. Kaggle marks the raw data as “Data files © Original Authors.” Use the original download for the CSV.

## Team

- Mohammed Alsubayyil
- Ali Alturaiki
- Hussain Alasmakh
