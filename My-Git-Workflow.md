While not a carving in the stone, I am going to follow a git workflow,  which I am going to discuss below. Seemingly, its a hybrid of both **[Fork and Pull] (https://git-scm.com/book/en/v1/Distributed-Git-Distributed-Workflows#Integration-Manager-Workflow)** and **GitFlow**.

1. [This repository] (https://github.com/yams-mqtt/yams_mqtt_lib) is supposed to be the _upstream_ of all the repository to be _forked_ from. I intend it to be exclusively used for the administrative purpose. No code should be directly committed in this repository. Only way to incorporate code in this repository is via approved pull requests with a green continuous integration build. All the pull requests are configured to fire a CI build on Travis CI.
2. I have already forked this repository, to form my _origin_. It can be found [here] (https://github.com/KuldeepSinh/yams_mqtt_lib). Once forked, I have setup my git repository on my local machine as follows.

```bash
# Shell
# Clone forked repository.
# Note: This forked registry becomes _origin_ of the local repository after cloning. 
$ git clone https://github.com/KuldeepSinh/yams_mqtt_lib

# Add base repository as remote
$ git remote add upstream https://github.com/yams-mqtt/yams_mqtt_lib.git

# Ensure if remote repositories are set as expected
$ git remote -v
origin  https://github.com/KuldeepSinh/yams_mqtt_lib.git (fetch)
origin  https://github.com/KuldeepSinh/yams_mqtt_lib.git (push)
upstream        https://github.com/yams-mqtt/yams_mqtt_lib.git (fetch)
upstream        https://github.com/yams-mqtt/yams_mqtt_lib.git (push)

# Make sure to switch over to 'master' branch. 
# To note further...
# No coding would be done directly on the 'master' branch. 
# No changes will be committed to 'master' branch from local branches.
$ git checkout master

# Create a new branch named 'develop', this will be a permanent branch.
# To note further...
# Only 'develop' branch will be used to
# 'push' changes from the local machine to 'origin/develop' branch.
# Direct coding on the 'develop' branch would be avoided, unless it necessitates. 
$ git checkout -b develop

# Now on wards, to work upon any feature, bug-fix, etc. work as follows.
# Make sure 'develop' is the current branch, if not...
$ git checkout develop
$ Checkout a new feature branch, it will be a temporary branch.
$ git checkout -b feature/foo
# Add and commit your changes
$ git add .
$ git commit -m "Foo feature added."

# Once all changes are made, its time to merge related changes to 'develop' branch.
## Make sure master has the latest from upstream.
### Checkout 'master'
$ git checkout master
### Fetch the latest from 'upstream'.
$ git fetch upstream master
### Merge the latest got from the 'upstream'.
$ git merge upstream/master
## Merge changes to 'develop', first from 'master' followed by 'feature/foo' .
### Checkout 'develop' branch
$ git checkout develop
### Merge changes from the 'master'.
$ git merge master
### Merge changes from 'feature/foo' branch
$ git merge feature/foo

# Push changes to 'origin/develop' branch
# Note : Make sure that NO changes are pushed to the 'origin/master'
$ git push origin develop
# Review changes and check if related Travis CI build is successful.

# When changes are reviewed and CI build is green,
# form github, create a pull request to _upstream_
# When pull request is approved...
# Checkout local 'master' branch
$ git checkout master
# Fetch changes from 'upstream'
$ git fetch upstream master
# Merge changes retrieved from 'upstream'
$ git merge upstream/master
# Sync changes to _origin_
$ git push origin master

# Once changes are incorporated in 'origin/master',
# delete the feature branch
$ git checkout develop
$ git merge master
$ git branch -d feature/foo
```