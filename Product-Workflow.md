# Official Gamify Dev Workflow:

## Feature development

1. Fork the repo
2. clone your fork
3. add softsrv/gamify as a remote
    - `git remote add upstream git@github.com:SoftSrv/gamify.git`
4. assign yourself to an issue. move the tile to the "In progress" section in the projects tab
5. do dev on your fork. you can create branches if you want. 
6. If the feature is a one-off, then open a PR from your fork directly to the gamify "develop" branch.  In early development, most PRs will follow this path.
7. if your PR is one small part of a larger feature, the feature should have its own branch, and you should open a PR against that branch.
8. if your PR cannot be merged due to conflicts, then issue `git pull --rebase upstream develop` (or whatever branch you opened the PR against).  Then resolve the conflicts and push.
9. once your PR is merged, you can delete your branch. (github should offer this option directly in the UI)
10. repeat from step 4

## Testing
1. every package should have its own set of unit tests. developers are responsible for keeping this up to date. Ideally each PR should contain at least one unit test that tests the changes made.
1. when a PR is opened, only the modified packages/services should have their unit tests run
3. when a PR is merged, changed packages should have their unit tests run, and then all integration testing should be run.
3. when develop PR is opened against master, all unit tests, integration tests, and function tests should be run. This could/should include deployment to a temporary environment, interacting with the site itself, and then destroying everything.

## Release workflow

1. once all changes are merged and tested in develop branch. create a new 'release' branch.
2. open a PR from release branch to master.  In the meantime, development can continue on the develop branch.
3. If initial tests pass, merge code into master. 
4. let master run its final testing and packaging. If it is successful, master should be tagged with a new version. Follow www.semver.org rules. 

