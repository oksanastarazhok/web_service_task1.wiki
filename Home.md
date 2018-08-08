Welcome to the web_service_task1 wiki!
TASK_1:

1. Install POSTMAN
2. Create 1 positive test for countryCode=USA and any valid stateCode with POSTMAN (just send valid request to server and review response)
3. Create 1 negative test for countryCode=USA any nonexistent stateCode with POSTMAN.

Please use the skeleton of request - http://services.groupkt.com/state/get/{countryCode}/{stateCode} The list of stateCode you can get form response http://services.groupkt.com/state/get/USA/all. Documentation/example - http://www.groupkt.com/post/5c85b92f/restful-rest-webservice-to-get-and-search-states-and-territories-of-a-country.htm.

Definition of done: create 2 screenshots (positive case, negative case).

TASK_2:

1. Create new package in test project
2. Add two separate tests (the same as previous one) with using Apache http client:
2.1. Positive:
2.1.1. Status code should be 200.
2.1.2. Body should contain correct capital for chosen state
2.2. Negative:
2.2.1. Check status code (for this webservise status code should be positive - 200)
2.2.2. Body should contains correct validation error (for example,
"messages": ["No matching state found for requested code [IND->test].")

## ****P.S. Please use pattern and split http client implementation and test logic.****

Definition of done: link to GIT project + jenkins job.