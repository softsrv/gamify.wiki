
## Feature development


1. clone the `gamify` repo
2. assign yourself to an issue. move the tile to the "In progress" section in the projects tab. Make sure the issue is part of the current milestone
3. create a new branch. it should be called `feature/<number>` where the number is the number of the issue being worked on.
4. do your dev. 
5. When the feature is ready, open a PR from your feature branch to the `develop` branch. This should trigger CI if it has been set up. You should see the status on the PR itself.
6. make sure to rebase your branch on latest develop before opening a pr: `git pull --rebase origin develop`.  Resolve conflicts if necessary, then open PR.
7. If your pr cannot be merged due to failing CI status, try to figure out why it's failing.
8. The person merging the PR should also delete the feature branch. This option is offered directly in the UI on github.
9. repeat from step 2

## Release workflow

1. once all changes for a milestone are merged and tested in `develop` branch. create a new `release` branch from `develop`.
2. open a PR from release branch to master.  In the meantime, development can continue on the develop branch.
3. If tests pass, merge code into master. 
4. let master run its final testing and packaging. If it is successful, master should be tagged with a new version. Follow www.semver.org rules. our first usable 'release' should be `v0.1.0`


## Testing
1. every go package should have its own set of unit tests. developers are responsible for keeping this up to date. Ideally each PR should contain at least one unit test that tests the changes made.  This can be bypassed early on while we get some basic project structure set up.
1. vue probably has some ways to test as well. need to investigate this.
1. when a PR is opened, only the modified packages/services should have their unit tests run. This can be detected via git in the CI script
3. when a PR is merged into `develop`, all unit and integration testing should be run. 
3. when a `release` branch PR is opened against `master`, all unit tests, integration tests, and function tests should be run. This could/should include deployment to a temporary environment, interacting with the site itself, and then destroying everything.
3. when release is merged into master, final production-level images should be built, pushed, tested yet again, and finally deployed to production environment. ideally should all be automated off the `merge` action.


