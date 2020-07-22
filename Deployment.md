Who Owns What currently has two deployments:

* The **development** deployment is synced to the [`master`](https://github.com/JustFixNYC/who-owns-what/tree/master) branch and hosted at [demo-whoownswhat.justfix.nyc](https://demo-whoownswhat.justfix.nyc/).

* The **production** deployment is synced to the [`production`](https://github.com/JustFixNYC/who-owns-what/tree/production) branch and hosted at [whoownswhat.justfix.nyc](https://whoownswhat.justfix.nyc/).

Each deployment actually consists of two components: the **API server** and the **static front-end**.

## The API server

The API server is deployed to Heroku when a deployment's respective branch is pushed to and its test pass on CircleCI.  This behavior is defined in [`.circleci/config.yml`](https://github.com/JustFixNYC/who-owns-what/blob/master/.circleci/config.yml), and its status can be observed at [Jobs » JustFixNYC » who-owns-what](https://circleci.com/gh/JustFixNYC/who-owns-what) on CircleCI.

## The static front-end

The static front-end is deployed by Netlify when a deployment's respective branch is pushed to. Most of the common configuration information is stored in [`netlify.toml`](https://github.com/JustFixNYC/who-owns-what/blob/master/netlify.toml). Note that at present, this is *not* contingent on tests passing. It also happens in parallel with the server deployment; this means that if a PR contains dependent changes to both the back-end and the front-end, some work may need to be done to account for the possibility of newer front-ends communicating with older back-ends.

The following pages show the status of these deploys:

* [Netlify development deploy status](https://app.netlify.com/sites/wow-django-dev/deploys)
* [Netlify production deploy status](https://app.netlify.com/sites/wow-django/deploys)

## Deploying to development

Just issue a PR against the default `master` branch.  Once the PR is merged, the development instance will be updated.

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

### Fallback method: deploying directly from the command-line

If CircleCI or GitHub is down, a deployment can be made by using the Heroku and Netlify CLIs directly from the command-line.  This requires setting up the Heroku and Netlify CLIs and is generally discouraged.

## Updating WoW's data

We actually update WoW's data via a separate mechanism: the [nycdb-k8s-loader](https://github.com/JustFixNYC/nycdb-k8s-loader) project.  It updates WoW's data on a daily basis.  Its [`Dockerfile`](https://github.com/JustFixNYC/nycdb-k8s-loader/blob/master/Dockerfile) contains a reference to NYCDB and Who Owns What revisions that need to be kept in-sync with both our production and development deployments (currently both deployments use the same Postgres database for accessing city data).  If the SQL scripts in WoW are ever changed, be sure to update the WoW revision used by that project--see [#49](https://github.com/JustFixNYC/nycdb-k8s-loader/pull/49) for an example of this in practice.

This setup is far from ideal but it's what we've got at the moment.
