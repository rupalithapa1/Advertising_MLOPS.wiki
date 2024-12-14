**Workflow**<br>

**Step 1: Exploratory Data Analysis (EDA)**<br>
Visualized relationships between advertising budgets and sales.
Observed high correlation between sales and TV/radio budgets, but weak correlation with newspaper.
Identified missing values and addressed them during preprocessing.<br>

**Step 2: Data Preprocessing**<br>
Handled missing values using SimpleImputer.
Standardized features using StandardScaler.
Split the dataset into training and testing sets.<br>

**Step 3: Model Development**<br>
Chose Linear Regression as the predictive model.
Used KFold Cross-Validation to ensure robust evaluation.
Tuned hyperparameters using GridSearchCV for optimal performance.<br>

**Step 4: Deployment**<br>
Created a REST API using Flask/FastAPI for serving predictions.
Dockerized the application to ensure scalability and portability.
API endpoints allow users to input advertising budgets and receive sales predictions.
