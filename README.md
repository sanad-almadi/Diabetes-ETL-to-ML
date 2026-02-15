# Diabetes ETL to ML Project

## Project Overview
This project implements an **ETL pipeline** for diabetes datasets and integrates a **machine learning model** for classification.

### Dataset
The dataset is based on health and lifestyle factors potentially linked to diabetes. 
- Access URL: [http://87.236.232.200:5000/data](http://87.236.232.200:5000/data)
- Format: JSON (`diabetes.json`)
- Each request returns 1,000 records.

### Project Structure

### ETL Process
1. **Extract:** Python script (`etl_diabetes.py`) fetches data from the server.
2. **Transform:** Bash script (`DataTrans.sh`) performs cleaning:
   - Handle missing values
   - Remove duplicates
   - Filter outliers
3. **Load:** Python script (`load_mysql.py`) inserts transformed data into a MySQL database on localhost.

### Machine Learning
- `ml_model.py` builds and applies a classification model on the preprocessed data.
- Model performance metrics are reported.
- The model can be applied to unseen datasets loaded into MySQL.


