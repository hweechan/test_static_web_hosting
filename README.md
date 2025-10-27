# FibFact Calc App

This is a basic React Single Page Application (SPA) designed to calculate Fibonacci numbers and Factorials by communicating with a separate AWS Lambda backend exposed via API Gateway.

## Setup & Running Locally

1. Install dependencies: `npm ci`
2. Run with backend URL (replace URL with your actual API Gateway endpoint):
   `REACT_APP_BACKEND_URL="[API_ENDPOINT]" npm run start`