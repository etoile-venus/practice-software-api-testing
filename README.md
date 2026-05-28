# Practice Software Testing API - Postman/Newman Tests

This folder contains a small Postman/Newman API test project for Practice Software Testing API.

Base API:

```text
https://api.practicesoftwaretesting.com
```

API documentation:

```text
https://api.practicesoftwaretesting.com/api/documentation
```

## Scope

The collection verifies the product creation flow for:

```http
POST /products
```

The flow:

- gets valid brand, category, and product image data
- creates a new product with dynamic test data
- checks the `201 Created` response
- validates the product response schema
- compares key response fields with the request body
- saves the created product ID
- retrieves the created product by ID to confirm it exists

## Project Structure

```text
collection/
  practice-software-testing-api.postman_collection.json
environment/
  practice-software-testing-qa.postman_environment.json
reports/
README.md
```

## Collection Structure

```text
Practice Software Testing API
  00 - Setup
    GET - Get Brands
    GET - Get Categories
    GET - Get Product Image ID

  01 - Products
    POST - Store new product
    GET - Get created product
```

## Requirements

- Node.js
- Newman
- Exported Postman collection
- Exported Postman environment

Install Newman globally:

```bash
npm install -g newman
```

## Run In Postman

1. Import the collection from `collection/practice-software-testing-api.postman_collection.json`.
2. Import the environment from `environment/practice-software-testing-qa.postman_environment.json`.
3. Select the `Practice Software Testing - QA` environment.
4. Run the full collection in the Postman Collection Runner.

The requests must run in order because the product creation request uses data saved by the setup requests.

## Run With Newman

From the project root, run:

```bash
newman run collection/practice-software-testing-api.postman_collection.json -e environment/practice-software-testing-qa.postman_environment.json
```

## Run With JSON Report

```bash
newman run collection/practice-software-testing-api.postman_collection.json -e environment/practice-software-testing-qa.postman_environment.json --reporters json --reporter-json-export reports/newman-report.json
```

To show the CLI run and create the JSON report in one command, use:

```bash
newman run collection/practice-software-testing-api.postman_collection.json -e environment/practice-software-testing-qa.postman_environment.json --reporters cli,json --reporter-json-export reports/newman-report.json
```

## Authentication Note

The verified `POST /products` flow runs without authentication.

The API supports Bearer JWT authentication for protected endpoints, but this collection does not hardcode credentials or secrets. If the API starts returning `401 Unauthorized` for `POST /products`, add a login setup request and pass the token as:

```text
Authorization: Bearer {{authToken}}
```
