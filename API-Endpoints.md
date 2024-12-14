
**API Endpoints**<br>

1. /predict<br>
Method: POST<br>
Description: Predict sales based on advertising budgets.<br>
Input Format:<br>
json
Copy code
{
  "TV": 230.1,
  "radio": 37.8,
  "newspaper": 69.2
}<br>

Output Format:<br>
json
Copy code
{
  "predicted_sales": 22.1
}
