# Building SpiderMonkey with SmooshMonkey enabled

```
cd $MOZROOT/js/src

mkdir OBJ
cd OBJ
/bin/sh ../configure --enable-smoosh
make
```

# Running SpiderMonkey JS shell with SmooshMonkey turned on

```
$MOZROOT/js/src/OBJ/dist/bin/js --smoosh
```

# Running SpiderMonkey with SmooshMonkey enabled and turned on

```
cd $MOZROOT/js/src/tests
./jstests.py --args="--smoosh" $MOZROOT/js/src/OBJ/dist/bin/js
```

```
cd $MOZROOT/js/src/jit-test
./jit_test.py --args="--smoosh" $MOZROOT/js/src/OBJ/dist/bin/js
```

# Bumping the version of Jsparagus in SpiderMonkey

* Open the `js/src/frontend/smoosh/Cargo.toml` file in your local Gecko clone,
  and locate 2 lines with `jsparagus = { git = "...", rev = "..." }`
* Update the commit hash (`rev = ...`) to the desired Jsparagus git hash
  in [`ci_generated` branch](https://github.com/mozilla-spidermonkey/jsparagus/wiki/Branch-for-generated-files)
* Run `./mach vendor rust`.
  This will create changes to the global `Cargo.lock` file,
  which should be committed separately (later).
* Compile SpiderMonkey with SmooshMonkey enabled, update to latest Jsparagus API changes, if any.
* Once you're done, create two Gecko commits:
  * once for the `js/src/frontend/smoosh/Cargo.toml` changes
    as well as API changes.
  * once for the result of the `./mach vendor rust` command.
* Ideally, run the test suite with Jsparagus (`SM(smoosh)` jobs in try run).

# Using a different repository or branch

Almost the same steps as above: instead of replacing the rev field by another
hash commit in `js/src/frontend/smoosh/Cargo.toml` file, you need to:

* replace the repository username, if needed.
* then point to a specific commit with `rev = COMMIT_HASH`,
  or a specific branch with `branch = BRANCH_NAME`.
* and then, re-run `./mach vendor rust` as usual.

:warning:
The revision should contain generated files (see `ci_generated` branch)

# Using a local Jsparagus fork in SpiderMonkey

:warning:
Do not put your external Jsparagus tree anywhere inside your Gecko tree,
unless you have the entry inside `exclude` in top-level `Cargo.toml`.

* Open the `js/src/frontend/smoosh/Cargo.toml` file in your local Gecko clone,
  and locate 2 lines with `jsparagus = { git = "...", rev = "..." }`
* Replace those 2 lines with `jsparagus = { path = "path to local clone" }`
* Run `make check` in your local jsparagus directory, to make/update generated files
* Compile SpiderMonkey with SmooshMonkey enabled
