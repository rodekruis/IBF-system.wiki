DTAP [Development, Testing, Acceptance and Production](https://en.wikipedia.org/wiki/Development,_testing,_acceptance_and_production) is where all software/app developments including data pipelines go through. This approach enables transparent and quality of any development/improvement in the production environment.

## Resources 

1. Pipeline code are open source in a public repository in GitHub 

2. The repository should have at least 2 branches, main and dev correspondingly to production and to development/testing. 

3. 2 CICD workflows should be included in the GitHub repository and it should be set up to automize the update to a designated container registry in Azure. One for dev one for main 

4. The branch main is strictly for production and main is protected from unauthorized merge. All the tests happens in the branch dev.  

5. Logic apps should have at least 2 copies, prod and dev correspondingly to production and to development/testing. 