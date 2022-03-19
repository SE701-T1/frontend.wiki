Testing is a significant part of assuring the quality and reliability of the software product delivered. For this project, there are two formal testing methods used for front-end development: The Snapshot testing(Jest) and the React testing library. Both libraries are lightweight and make react testing easier.

### Snapshot Testing
The snapshot testing will take a snapshot and perform output comparisons on the rendered UI components in future executions. This will verify if the React components are rendered correctly, making sure the UI doesn’t change unexpectedly. For this project, Jest is used for snapshot testing.

[jest-snapshot-testing](https://jestjs.io/docs/snapshot-testing)

### React Testing Library
The react testing library is used for unit testing and integration testing. Incorporating this type of testing avoids the implementation details in tests, focuses on testing the user’s interactions and what the user sees with query functions. These tests are easy to be maintained, tests will not break after making UI changes/refactoring. 

[react-testing-library](https://testing-library.com/docs/)