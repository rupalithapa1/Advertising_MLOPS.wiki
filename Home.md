Welcome to the Advertising_MLOPS wiki!

Home
Welcome to the Advertising_MLOPS Project Wiki!
This Wiki provides detailed documentation for the Advertising_MLOPS project. Here, you will find information about the dataset, project workflow, technologies used, and instructions on how to replicate and extend the project.

Contents<br>
[Project Overview]([Project Overview](https://github.com/rupalithapa1/Advertising_MLOPS/wiki/_new#project-overview))<br>
[Dataset Description][Dataset Description](https://github.com/rupalithapa1/Advertising_MLOPS/wiki/_new#dataset-description)(https://github.com/rupalithapa1/Advertising_MLOPS/wiki/_new#dataset-description)tps://github.com/rupalithapa1/Advertising_MLOPS/wiki/_new#dataset-description)<br>
[Workflow](https://github.com/rupalithapa1/Advertising_MLOPS/wiki/_new#wo[Workflow](https://github.com/rupalithapa1/Advertising_MLOPS/wiki/_new#workflow)rkflow)<br>
[Technologies Used](https://github.com/rupalithapa1/Advertising_MLOPS/wiki/_new#technologies-used)<br>
[How to Use](https://github.com/rupalithapa1/Advertising_MLOPS/wiki/_new#how-to-use)<br>
[API Endpoints](https://github.com/rupalithapa1/Advertising_MLOPS/wiki/_new#api-endpoints)<br>
[Future Work](https://github.com/rupalithapa1/Advertising_MLOPS/wiki/_new#future-work)<br>

Project Overview <br>
The Advertising_MLOPS project aims to predict product sales based on advertising budgets for TV, radio, and newspaper. This project not only includes data analysis and machine learning but also integrates MLOps practices for deployment and scalability.

Key highlights:<br>

End-to-end implementation of a machine learning pipeline.
Deployment of the model via REST APIs using Flask/FastAPI.
Insights into the impact of advertising on sales.



Dataset Description<br>
The dataset contains 200 observations and 4 key columns:

TV: Advertising budget for TV (in $1000).
radio: Advertising budget for radio (in $1000).
newspaper: Advertising budget for newspapers (in $1000).
sales: Sales generated (in millions of dollars).
Missing Data:
Columns like TV, radio, and newspaper contain missing values, which were addressed using imputation techniques.



Workflow<br>
Step 1: Exploratory Data Analysis (EDA)
Visualized relationships between advertising budgets and sales.
Observed high correlation between sales and TV/radio budgets, but weak correlation with newspaper.
Identified missing values and addressed them during preprocessing.
Step 2: Data Preprocessing
Handled missing values using SimpleImputer.
Standardized features using StandardScaler.
Split the dataset into training and testing sets.
Step 3: Model Development
Chose Linear Regression as the predictive model.
Used KFold Cross-Validation to ensure robust evaluation.
Tuned hyperparameters using GridSearchCV for optimal performance.
Step 4: Deployment
Created a REST API using Flask/FastAPI for serving predictions.
Dockerized the application to ensure scalability and portability.
API endpoints allow users to input advertising budgets and receive sales predictions.

Technologies Used<br>
Programming Languages: Python
Libraries:
pandas, numpy for data preprocessing.
matplotlib, seaborn for visualizations.
scikit-learn for model development and evaluation.
Deployment Tools: Flask/FastAPI, Docker

How to Use<br>
1. Clone the Repository
bash
Copy code
git clone https://github.com/rupalithapa1/Advertising_MLOPS.git
cd Advertising_MLOPS
2. Install Dependencies
bash
Copy code
pip install -r requirements.txt
3. Run the Application
bash
Copy code
python app.py
4. Access the API
Visit http://localhost:5000/ in your browser or use tools like Postman to interact with the API.


API Endpoints<br>

1. /predict
Method: POST
Description: Predict sales based on advertising budgets.
Input Format:
json
Copy code
{
  "TV": 230.1,
  "radio": 37.8,
  "newspaper": 69.2
}
Output Format:
json
Copy code
{
  "predicted_sales": 22.1
}


Future Work<br>
Add support for advanced machine learning models (e.g., Ridge Regression, Random Forest).
Implement a CI/CD pipeline for automated testing and deployment.
Enhance the API with user authentication.
Build a frontend application for easier interaction with the model.
