# Cloud Lab 7 Submission — REST API with API Gateway and DynamoDB

- **Student name:** Kuoch Chyhang
- **Student ID:** e20220574
- **Learner Lab user name:** voclabs/user5623073=KUOCH_CHYHANG
- **Date completed:** 2026-12-22

---

## Screenshots

### DynamoDB table

![Fruits table](images/01-dynamodb-table.png)

### DynamoDB items

![Table items](images/02-dynamodb-items.png)

### API resources

![API Gateway resources](images/03-api-resources.png)

### GET mapping template

![GET integration request](images/04-get-mapping-template.png)

### POST request

![POST /fruit response](images/05-post-request.png)

### GET request

![GET /fruit/{name} response](images/06-get-request.png)

### Stage

![Stage v1 and Invoke URL](images/07-stage.png)

---

## Questions

1. The GET method is defined in API Gateway, but the HTTP method sent to DynamoDB is POST. Why?

   DynamoDB's API uses POST for all its actions regardless of the operation type. GetItem, PutItem and all other DynamoDB actions are called via HTTP POST to the DynamoDB endpoint. API Gateway translates the client's GET into a POST when it forwards the request to DynamoDB.

2. What does the mapping template do, and why is it needed?

   The mapping template converts the API Gateway request into the JSON format that DynamoDB expects. The client sends a simple GET with path and query parameters, but DynamoDB's GetItem requires a specific JSON body with TableName and Key. Without the template, the request would reach DynamoDB in the wrong format and fail.

3. Why is there no Lambda function in this lab, and what is the trade-off?

   API Gateway integrates directly with DynamoDB using a service integration, so no Lambda is needed to pass data between them. This reduces cost and latency since there is no extra compute step. The trade-off is flexibility — a Lambda function can run custom logic, validate input, or transform data in ways a mapping template cannot.

## Clean up

- [x] REST API (FruitsAPI) deleted.
- [x] DynamoDB table (Fruits) deleted.
