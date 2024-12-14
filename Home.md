Welcome to the Advertising_MLOPS wiki!

Home
Welcome to the Advertising_MLOPS Project Wiki!
This Wiki provides detailed documentation for the Advertising_MLOPS project. Here, you will find information about the dataset, project workflow, technologies used, and instructions on how to replicate and extend the project.

Contents<br>
[Project Overview](https://github.com/rupalithapa1/Advertising_MLOPS/wiki/Project-Overview)<br>
[Dataset Description](https://github.com/rupalithapa1/Advertising_MLOPS/wiki/Home/_edit#dataset-description)<br>
[Workflow](https://github.com/rupalithapa1/Advertising_MLOPS/wiki/Home/_edit#workflow)<br>
[Technologies Used](https://github.com/rupalithapa1/Advertising_MLOPS/wiki/Home/_edit#technologies-used)<br>
[How to Use](https://github.com/rupalithapa1/Advertising_MLOPS/wiki/Home/_edit#how-to-use)<br>
[API Endpoints](https://github.com/rupalithapa1/Advertising_MLOPS/wiki/Home/_edit#api-endpoints)<br>
[Future Work](https://github.com/rupalithapa1/Advertising_MLOPS/wiki/Home/_edit#future-work)<br>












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
