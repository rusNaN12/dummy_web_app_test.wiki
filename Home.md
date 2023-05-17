# Cypress Testing App

This repository contains an example Cypress testing application that demonstrates how to write automated tests using Cypress.

## This project needs to achieve following objectives:

-[] Provide the manual test case(s) covering the flow.

-[] Automate the prepared manual test case(s)

-[] Enable the testing of the provided functionality as part of a CI/CD pipeline

-[] Provide execution instructions and enough information explaining the final solution

-[] Describe the chosen testing approach and anything you could improve about the technical task



## Prerequisites

Before running the tests, ensure you have the following installed on your machine:

- Node.js (v12 or higher)
- Yarn (or npm)

## Getting Started

1. Clone this repository to your local machine: 
```
git clone https://github.com/your-username/cypress-testing-app.git
```

2. Navigate to the project's directory:
```
cd cypress-testing-app
```

3. Install the dependencies:
```
yarn install
```

## Running Tests
To run the tests using Cypress, use the following command:
```
yarn cypress:run
```
To lunch cypress interactive mode use following command:
```
yarn cypress:open
```

The project's folder structure is as follows:

├── cypress

| |── pages # page objects 

│ ├── fixtures # Test data files

│ ├── e2e # Test files

│ ├── plugins # Custom plugins

│ └── support # Test configuration and helper files

└── package.json # Project dependencies and scripts


- The `cypress/fixtures` directory contains test data files, such as JSON or CSV files, used in the tests.
- The `cypress/integration` directory holds the test files written in Cypress.
- The `cypress/plugins` directory can include any custom plugins you may need for your tests.
- The `cypress/support` directory contains configuration files, helper functions, and any additional support files.

## Contributing

Contributions are welcome! If you find any issues or have suggestions for improvement, please open an issue or submit a pull request.

## License

This project is licensed under the [MIT License](LICENSE).

***
