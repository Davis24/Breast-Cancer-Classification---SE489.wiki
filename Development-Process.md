# Development Process

The application is developed using modified Feature model. Developers cannot commit to **main** branch.  All features are developed in feature branches. A feature can then be merged into master using Pull/merge request.

All branches must be named using the following conventions :
 - `feature/issue-{number}` : use for application new features 
 - `bugfix/issue-{number}` : use for fixing application bugs / issues 
 - `research-{description}`: use for research attempts

 examples :
 - feature/issue-15469
 - bugfix/issue-15469

 Developers should adhere to the following steps:
  - Update the `main` branch: `git pull origin main`
  - Create feature branch : `git checkout -b feature/issue-15469`
  - Commit and Push the code frequently
  - Create a Pull request that utilizes the **[Pull Request Template](Pull-Request-Template#pull-request-template)**
  - Wait for the pull request to be reviewed
  - Address the required review comments
  - After the review squash-merge the PR

