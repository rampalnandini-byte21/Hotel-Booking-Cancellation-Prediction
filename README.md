# Hotel Booking Cancellation Analysis and Prediction

## Project Overview 

- In this project, data mining was used to explore features that indicate probability of a hotel booking cancellation.

- The results of this project can help hotels minimize financial loss resulting from booking cancellations.

## Dataset 

The Hotel Booking Demand dataset has 119,390 original booking records with 32 attributes, representing city and resort hotels. 119,204 records remained after preprocessing.

## Methodology

- Data collection and understanding
- Data cleaning and preparation 
- Exploratory data analysis 
- Feature construction and selection 
- 80:20 stratified split on training and test sets 
- Encoding of categorical features 
- Normalization using Z-score 
- Supervised classification 
- Model evaluation and comparison 

## Models Used 
- Logistic Regression 
- Decision Tree 

## Model Performance
| Metric | Logistic Regression | Decision Tree | 
|---|---:|---:| 
| Accuracy | 0.7859 | 0.7987 | 
| Precision | 0.8028 | 0.8085 | 
| Recall | 0.5600 | 0.5988 | 
| F1 Score | 0.6598 | 0.6880 | 
| ROC-AUC | 0.8609 | 0.8879 | 

Decision tree model performance was superior on all metrics evaluated, on the test set, compared to the logistic regression model.

## Installation and Execution

Run the following command to install the required libraries: 

```bash pip install -r requirements.txt ``` 

Move the dataset to the data directory, and name it hotel_bookings.csv.

Open hotel_booking.ipynb using VS Code and run all cells.

## Limitations 

Models’ performance may have been positively impacted by identical rows in the training and testing datasets. Also, some features may not be available when a customer makes a booking.

## Tools and Technologies
 - Python 3.14.4 
 - Pandas 
 - NumPy 
 - Matplotlib 
 - Scikit-learn 
 - Jupyter Notebook 
 - Visual Studio Code

## Dataset Setup

Download the Hotel Booking Demand dataset from:

https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand

Create a folder named "data" in the project directory and place the downloaded "hotel_bookings.csv" file inside it before running the Jupyter notebook.
Expected file path: "data/hotel_bookings.csv"
