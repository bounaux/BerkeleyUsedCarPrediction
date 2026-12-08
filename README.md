# BerkeleyUsedCarPrediction
ML exercise using Berkely used car data sets

## Intro
This project demonstrates the CRISP-DM framework using a dataset from a used car dealership. We use this dataset to train and evaluate ML models to predict vehicle prices for the dealer. CRISP-DM framework has the following steps:

## CRISP-DM Model

1. Business Understanding
We understand the needs for the dealer to predict a vehicle's price, ideally it's as close as possible to the vehicle's true price. The dealer has access to some historical vehicle attributes data we use to train and evaluate our models.

2. Understand the Data
The actual data is in the zip file in this project. Due to GitHub file size limitation, the flat csv file is zipped. Please unzip before you can access the csv file. With the unzipped csv file, you'll be able to run the python notebook. Please be sure to install required libraries in the requirements.txt file.

As you will find the code and comment, there are some issues with this data quality. 

3. Preprea the Data
A. Vehicle price has outliers - some are 0, and some are very large numbers beyond typical vehicle prices. I only use price range between $500 and $65,000. In fact most of the vehicles this dealer had in the past are under $30,000 as shown in the price vs. vehicle count plot. Also note price data is skewed, to reduce bigger numbers' impacts, I'll use the log value of price for training and validation, this means when I evaluate models I need to convert the prediction back to dollar value first. 

B. Vehicle year and odometer data missing. Plots show these numbers are skewed, I decided to use median values to fill in missing data. 

C. Other categorical data missing data. Many other categorical data has missing data. I tried to filled in some, i.e.: condition - missing data is filled in with "fair", and size - missing data is filled in with "full-size": these are the dominant categories in their respective groups. Others don't have obvious doninant categories, I will mark missing data as unknown. 

4 Build the Model
I built 3 different models: linear regression, Lasso, and Ridge. Lasso and Ridge have Grid search enabled so I can run cross validation with different Alphas. 

In each model, 2 preprocess tasks are included, one for numerical data and one for categorical data. As discussed earlier, numerical data uses median values to fill in missing data, and categorical data will ignore missing data marked as unknown.

All 3 models are trained with identical training data. 

5. Evaluate the Model
I used the testing data to evaluate all 3 models. I found Ridge model performed the best, it has a very close prediction to vehicle's true price, and it's also more resistant to prediction swing introduced by big price numbers. Linear regression performed OK, it has the best median absolute error, which means its prediction is the closest to the vehicle true price, but the root mean squred error and mean absolute error are high, which indicates this model's result could easily be influenced by bigger vehicle prices (known the dealer's vehicles are mostly under $30,000, making this model less effective.). Lasso model performed the worst. 


 










