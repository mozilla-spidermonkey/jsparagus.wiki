Some crates have generated files, and they're not included in the `master` branch.
We have `refs/ci_generated/master` branch, that has those generated files.

# How it's updated

Done by https://github.com/mozilla-spidermonkey/jsparagus/blob/master/.github/workflows/ci-generated.yml

* Suppose that current `master` HEAD is `A`
* commit generated files as `X`, based on `A`

```
... - A <- refs/heads/master
       \
        +- X <- refs/ci_generated/master
```

* On the next update, suppose that master head is `B`
* Merge `X` and `B` as `MY`, discarding all changed from `X` (so, all generated files are removed in `MY`)
* commit generated files as `Y`, based on `MY`

```
... - A - ... - B <- refs/heads/master
       \         \
        +- X ---- MY - Y <- refs/ci_generated/master
```

* Do the same thing for every update.

```
... - A - ... - B - ... - C - ... - D <- refs/heads/master
       \         \         \         \
        +- X ---- MY - Y -- MZ - Z -- MW - W <- refs/ci_generated/master
```


# How to see the branch

Given it's not normal branch, it's not shown on GitHub UI.
You can see it via GitHub API
https://api.github.com/repos/mozilla-spidermonkey/jsparagus/git/refs/ci_generated/master

# See the branch locally

To see the `HEAD` of the branch without fetching:

```
git ls-remote {remote_name} | grep refs/ci_generated/master
```

where `{remote_name}` is the name of remote for this repostiroy (`origin` or `upstream` or something)

To fetch it to show log:
```
git fetch {remote_name} +refs/ci_generated/master
```

# Checkout the branch locally

You need to map it to an usual branch, and then checkout:

```
git fetch {remote_name} +refs/ci_generated/master:refs/remotes/{remote_name}/ci_generated/master
git checkout {remote_name}/ci_generated/master
```