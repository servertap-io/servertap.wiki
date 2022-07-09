This doc is for maintainers of ServerTap

# Releasing a new version

Releasing is done using the `maven-release-plugin`. As such you need to have Maven (3.0.4+) installed on your machine and available using the command `mvn`. You can check using `mvn -version`.

## Performing the release

The release process is captured in code in the `release.sh` script BUT you must have your SSH key in your SSH Agent (`ssh-add ~/.ssh/yourkey_rsa`).

Once your key is ready, and you want to release what is currently at the HEAD of `master`, you can simply do:

```
./release.sh
```

**NOTE:** ensure you aren't running anything locally on port 4567 - the release process will also build/test the project before committing.

The release plugin will prompt for values for the Version number, but you can leave it all as-is.

The release plugin will automatically update the `version` in `src/main/resources/plugin.yml` during the release, so the commit that ends up being TAGGED contains the right version numbers etc. See https://github.com/phybros/servertap/commit/07e7ee763e9a72a9efed66072c2d8ba8846684cc for an example.

## Automatically created commits

You will get 2 commits automatically pushed to Github under your name as part of this process: 1 will increment the version numbers to the release version (e.g. `v0.0.3`) and the second will then subsequently update them again to the Next version (e.g. `v0.0.4-SNAPSHOT`)

## Automatically released

The release will be published to https://github.com/phybros/servertap/releases/latest automatically, and also automatically include the contents of `CHANGELOG.md` as the body.