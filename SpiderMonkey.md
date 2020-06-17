# Building SpiderMonkey with SmooshMonkey enabled, with local jsparagus clone

## Prerequisites

 * Clone `jsparagus` (referred as `$JSPARAGUS` below)
 * [Setup development environment for Firefox](https://firefox-source-docs.mozilla.org/setup/index.html).
    * NOTE: While running `bootstrap.py`, clone `mozilla-central` or `mozilla-unified` (referred as `$MOZROOT` below) next to `jsparagus`

## Build

```
cd $JSPARAGUS
make all
cargo run build
```

`cargo run build` does the following internally:
  * Modify `$MOZROOT/js/src/frontend/smoosh/Cargo.toml` to point local jsparagus clone
  * Run `./mach build` using `$JSPARAGUS/mozconfigs/smoosh-debug`

# Running SpiderMonkey JS shell

```
cd $JSPARAGUS
cargo run shell
```

or, directly run the binary by:

```
$MOZROOT/obj-smoosh-debug/dist/bin/js --smoosh
```

# Running tests

```
cd $JSPARAGUS
cargo run test
```

`cargo run test` does the following internally:
  * Run `./mach jstest` using `$JSPARAGUS/mozconfigs/smoosh-debug`
  * Run `./mach jit-test` using `$JSPARAGUS/mozconfigs/smoosh-debug`

# Bumping jsparagus revision in mozilla-central

```
cd $JSPARAGUS
cargo run bump
```

And then add the updated files and commit it.

`cargo run bump` does the following internally:
  * Modify `$MOZROOT/js/src/frontend/smoosh/Cargo.toml` to latest [`ci_generated` branch](https://github.com/mozilla-spidermonkey/jsparagus/wiki/Branch-for-generated-files) HEAD
  * Run `./mach vendor rust` to re-vendor jsparagus
