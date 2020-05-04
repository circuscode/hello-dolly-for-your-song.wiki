_Unterstanding the Deployment_

## Continuous Deployment

All commits into the deployment branches will be deployed on the corresponding environment for testing automaticly. This is triggered by an Action on GitHub.

## Release Deployment

If the master is ready for release, the version-to-ship will be created manually on GitHub. The release deployment will be made with SVN in the WordPress Plugin Directory.