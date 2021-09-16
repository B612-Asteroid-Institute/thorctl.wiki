Welcome to the thorctl wiki!

**To update the version of THOR:**  
Create a new branch. Edit [requirements.in](https://github.com/B612-Asteroid-Institute/thorctl/blob/main/requirements.in) and pin THOR to the desired version. Once edited, then run `pip-compile requirements.in > requirements.txt`. Commit the changes and submit a PR or deploy the branch directly to the desired queue. You may also need to update the development dependencies if versions for packages common to both `requirements.txt` and `dev-requirements.txt` differ. This can be done by additionally running `pip-compile dev-requirements.in > dev-requirements.txt`.

Once the PR is submitted, it can be deployed to either the production or staging deployments. This can be done by deploying the branch directly or by merging the branch into main and deploying from there. 
