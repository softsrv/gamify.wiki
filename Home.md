
# product workflow
for the most part, we'll follow [git flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow).

## Feature development
1. clone the `gamify` repo to your localhost
2. assign yourself to an issue. move the tile to the "In progress" section in the projects tab. Make sure the issue is part of the current milestone.
3. create a new branch. it should be called `feature/<number>` where the number is the number of the issue being worked on. For now, feature branches will not be shared
4. do your dev. run unit tests locally with `go test`
5. When the feature is ready, before opening a PR, rebase your branch on the latest `develop` code: `git pull --rebase origin develop`.  Resolve conflicts if necessary, then push the branch.
6. Open a PR from your feature branch to the `develop` branch. This should trigger CI. You should see the status on the PR itself. feature branches should *only* be merged into develop.
7. CI must pass to allow the PR to be merged.
8. The person merging the PR should also delete the feature branch. This option is offered directly in the UI on github.
9. repeat from step 2

## Release workflow

1. once all changes for a milestone are merged and tested in `develop` branch. create a new `release` branch from `develop`. The branch should be called `release/<milestone name>`. one milestone = one minor release.
2. open a PR from release branch to master, as well as release to develop.  In the meantime, development can continue on the develop branch.
3. if there are bugs in the release, they should be fixed on the release branch.
3. If tests pass, merge code into master and back into develop
4. let master run its final testing and packaging after merge. If it is successful, master should be tagged with a new version. Follow www.semver.org rules. our first usable 'release' should be `v0.1.0`
5. if bugs are found in release testing, 

## Hotfix workflow
If a bug is found in master, and we decide it needs to be fixed outside of the normal release scope, we should follow the hotfix workflow.
1. create a new hotfix branch from master: `hotfix/<issue number>`. Ideally the branch should be named after an open issue on the repository.
2. fix the bug
3. open a PR back to master
4. open a PR back to develop
5. update the master release tag. increment the 'patch' version number.

## Testing
1. every go package should have its own set of unit tests. developers are responsible for keeping this up to date. Ideally each PR should contain at least one unit test that tests the changes made.  This can be bypassed early on while we get some basic project structure set up.
1. vue probably has some ways to test as well. need to investigate this.
1. when a PR is opened, only the modified packages/services should have their unit tests run. This can be detected via git in the CI script
3. when a PR is merged into `develop`, all unit and integration testing should be run. 
3. when a `release` branch PR is opened against `master`, all unit tests, integration tests, and function tests should be run. This could/should include deployment to a temporary environment, interacting with the site itself, and then destroying everything.
3. when release is merged into master, final production-level images should be built, pushed, tested yet again, and finally deployed to production environment. ideally should all be automated off the `merge` action.


