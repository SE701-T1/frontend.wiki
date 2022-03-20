# Frontend
The frontend DevOps used Github Actions to provide continuous testing. When a pull request is made onto the ```main``` branch, the ```react_testing.yml``` file found in ``` .github/workflows/ ``` runs several jobs. A custom workflow was made to run the react tests. 

## React Testing

![image](https://user-images.githubusercontent.com/69571529/159143495-b401149e-cbc7-44f6-80fe-656764735475.png)


This includes 
- setting up NodeJS with the required version 16 
- caching all node modules for efficiency 
- checking out the repository to the current working directory 
- installing all npm dependencies 
- running the tests.  

Jest was used for the majority of the tests, and there are tests for each react component. 

A GitHub branch rule is set up which makes it so all tests must pass before a PR can be merged into the ```main``` branch. This makes it easy to identify and fix unwanted changes or bugs in the code before merging.

# Backend
For the backend DevOps, we also used Github Actions (a Continuous Integration/Continuous Delivery tool) for automating the build and testing process for all pull requests that are made. What this simple setup allows is for us to see if there are any introduced changes that break the build or any of the tests by the pull request. Fixes can then be made which helps save time for both the reviewers and the contributor and the process is a helpful guarantee at limiting some of the types of bugs that break any tests or the build. 

This process is not perfect as if there is a runtime issue that is not picked up in the test suite then these issues can still break the system while running, but it's a process that helps for continual development and contribution from different collaborators to the same repository.

## Java CI with Maven

![image](https://user-images.githubusercontent.com/66896513/159117512-49f67c0b-c602-4be9-918e-65fc6f7ef202.png)

This is the current `maven.yml` workflow that is used on `SE701-T1/backend`.

The workflow is triggered on `pull_request` for the `main` branch only.
The build gets done on the standard linux `ubuntu-latest` image.

The main steps that occur are:
- The timezone is changed to NZST, since that is the time zone we are using, and what the devices we use to test will have the time as,
- It then setups the java 17 jdk, using the `temurin` distribution,
- All the maven depdencies that are able to be cached are. This can save time in repeated triggers of the workflow,
- Finally the maven package is built. This also runs through all the tests that are included in the project, and if any test fails or step in the build/compilation this step will fail and the check will not pass


