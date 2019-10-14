### Steps to deploy your local changes to another environment(staing, uat, prod)
1. Install and run UI Designer locally. 
2. Create and Edit forms and other entities like encounter types, programs etc...
3. When you want to deploy your local changes to another environment then
   1. Download the implementation bundle from 'Bundle' page and unzip it
   2. Copy the files from the unzipped bundle to your repository.
   3. Run `deploy-{env}-all` make task to deploy to your environment i.e. `make deploy-staging-all`.

