_Unterstanding the Deployment_

## Continuous Deployment

All commits into the master branch will be deployed to a wordpress instance for testing automaticly. This is triggered by an Action on GitHub.

## Release Deployment

If the master is ready for release, the version-to-ship will be created manually on GitHub. The deployment will be made with SVN in the WordPress Plugin Directory.