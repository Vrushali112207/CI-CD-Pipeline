# Postman API Automation 

This project automates API testing for the Employee Management collections using Postman CLI and Github actions.

## Pre-requisites
- A postman account with collection id.
  
## Setup Instructions
- Create a workflow profile in .github/workflows/postman-test.yaml
- Ensure to copy the Postman API key & save it as a secret in a repository setting.
- Click on Actions
- Click on 'Update postma-test.yaml' file
- Click Re-run all jobs
- Observe the tests running in background.
- If all the steps runs properly, a status is displayed as 'Success'

## Project Execution Results
  ![API Test Result](images/APITestResult.png)

