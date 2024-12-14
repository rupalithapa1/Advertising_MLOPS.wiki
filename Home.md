Welcome to the Advertising_MLOPS wiki!

Home
Welcome to the Advertising_MLOPS Project Wiki!
This Wiki provides detailed documentation for the Advertising_MLOPS project. Here, you will find information about the dataset, project workflow, technologies used, and instructions on how to replicate and extend the project.

Contents<br>
[Project Overview](https://github.com/rupalithapa1/Advertising_MLOPS/wiki/Project-Overview)<br>
[Dataset Description](https://github.com/rupalithapa1/Advertising_MLOPS/wiki/Home/_edit#dataset-description)<br>
[Workflow](https://github.com/rupalithapa1/Advertising_MLOPS/wiki/Workflow)<br>
[Technologies Used](https://github.com/rupalithapa1/Advertising_MLOPS/wiki/Technologies-Used)<br>
[How to Use](https://github.com/rupalithapa1/Advertising_MLOPS/wiki/Home/_edit#how-to-use)<br>
[API Endpoints](https://github.com/rupalithapa1/Advertising_MLOPS/wiki/Home/_edit#api-endpoints)<br>
[Future Work](https://github.com/rupalithapa1/Advertising_MLOPS/wiki/Home/_edit#future-work)<br>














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
