## How to run tests

### Cypress

To run the tests locally, open your terminal and navigate to the root of the project then enter the fullstack directory:

`cd fullstack`

Start the development server:

`npm run dev`

Open a new terminal window or tab, and again navigate to the fullstack directory.

Launch the Cypress Test Runner:

`npx cypress open`

This will open the Cypress GUI, allowing you to select and run the tests.

To execute all test specs in headless mode, use:

`npx cypress run`

This will run all test files located in cypress/e2e/ and display in the terminal.


