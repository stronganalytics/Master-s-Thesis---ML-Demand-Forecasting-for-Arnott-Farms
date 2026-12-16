# Machine Learning Demand Forecasting for Arnott Farms

Tools: Python, pandas, scikit-learn, seaborn, Google Colaboratory, Random Forest, XGBoost, LightGBM, LSTM

Project Type: Master's thesis / applied machine learning research

Data: Ten years of real point-of-sale transaction data

Objective: Evaluate whether historical retail sales data for a small farm grocery store could be used to forecast future product demand with machine learning models.

-----------------------------------------

In 2026, I carried out research for my master's thesis from January to November.

The final paper is published at the following link: https://scholarworks.lib.csusb.edu/etd/2553/.  The abstract and introduction chapter provide a summary of my 120 page publication.

## Project Overview

 - By reaching out to business owners in my network, I was able to secure access to the point-of-sale system for a small farm's adjoining grocery store.  
 - I extracted ten years of point-of-sale transactions, and then appended and transformed the transaction data using pandas.
 - I then used scikit-learn to develop and run machine learning regression models, including Random Forest, XGBoost, LightGBM, and LSTM.
 - I was able to predict the sale of 25 lb. bags of oranges with a moderate level of accuracy.
 - Limitations that I discovered which weakened the models' abilities to achieve strong forecasting power:
   - Intermittent sales patterns
   - Somewhat inconsistent product availability
