Who Owns What currently has two deployments:

* The **development** deployment is synced to the [`master`](https://github.com/JustFixNYC/who-owns-what/tree/master) branch and hosted at [demo-whoownswhat.justfix.nyc](https://demo-whoownswhat.justfix.nyc/).

* The **production** deployment is synced to the [`production`](https://github.com/JustFixNYC/who-owns-what/tree/production) branch and hosted at [whoownswhat.justfix.nyc](https://whoownswhat.justfix.nyc/).

Deployments occur when a deployment's respective branch is pushed to and its test pass.  This behavior is defined in [`.circleci/config.yml`](https://github.com/JustFixNYC/who-owns-what/blob/master/.circleci/config.yml), and its status can be observed at [Jobs » JustFixNYC » who-owns-what](https://circleci.com/gh/JustFixNYC/who-owns-what) on CircleCI.

## Deploying to development

Just issue a PR against the default (`master`) branch.  Once the PR is merged, the development instance will be updated.

## Deploying to production

### Preferred method: fast-forward merge from `master` into `production`

The preferred way of deploying to production is to merge `master` into `production` via the command-line, which should result in a fast-forward.  This is preferred to a formal GitHub PR because a PR would create a merge commit, which would then require merging back into `master`, which is a hassle.

This can be done via e.g.:

```
git checkout production
git merge master --ff-only
git push
```

### Alternative method: pull request from `master` into `production`

However, if the person making the deployment doesn't have permission to push directly to `production`, they can do so via a [pull request from `master` into `production`](https://github.com/JustFixNYC/who-owns-what/compare/production...master).  Just make sure to merge the PR using a merge commit (do _not_ squash or rebase, as this will result in very different histories for the two branches, making future merges confusing).

Once the PR is merged, `production` should be merged back into `master` to ensure that both branches are in-sync.


