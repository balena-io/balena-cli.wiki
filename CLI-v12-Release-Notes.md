# balena CLI v12.0.0 Release Notes

## Breaking changes

* The `--nogitignore` option of the `push`/`build`/`deploy` commands (introduced in CLI v11.34.0) is now the default behavior (even if the option is not specified). If your project relied on `.gitignore` files to prevent the balena CLI from sending listed files to the balenaCloud builder or local Docker/balenaEngine daemon, please move the patterns/rules to the applicable `.dockerignore` file(s):
  * CLI v12.2.0 adds a `--multi-dockerignore` (`-m`) option that allows a `.dockerignore` file to be defined in each service subdirectory of a microservices / multicontainer application. See `balena help push` for more details. See also issue [#1870 Consider a .dockerignore file per service for docker-compose compatibility](https://github.com/balena-io/balena-cli/issues/1870).
  * With CLI releases v12.0.0 to v12.1.16, only one `.dockerignore` file is taken into account at the project root: at the same level as the `docker-compose.yml` file. See `balena help push` for more details.
  * CLI v12.1.0 adds a `--gitignore` (`-g`) option for v11 compatibility, if you need it until your project can be adapted. It will be removed in CLI v13.

* Relevant to the [npm installation method](https://github.com/balena-io/balena-cli/blob/master/INSTALL.md#npm-installation): Node.js v8 is no longer supported ([its end-of-life was a while ago](https://nodejs.org/en/about/releases/)). Node.js v10 and v12 are fully supported. Node.js v14 is partially supported. Full support for Node.js v14 is expected in a later minor balena CLI release.

* Relevant on Windows: The `--convert-eol` option of the `push`/`build`/`deploy` commands is now the default behavior, automatically converting end-of-line characters (CRLF → LF) rather than simply warning about it. A `--noconvert-eol` option was added to disable the feature if required.

* `push`/`build`/`deploy` commands: A project validation check was promoted from warning to error. The error is issued if a `docker-compose.yml` file exists in the parent folder to the project source folder, but not in the source folder itself. It can be disabled with the `--noparent-check` option. This check was introduced thanks to feedback on the common mistake of running the `push`/`build`/`deploy` commands on a project's service subdirectory (where dev activity is concentrated).

## Output breaking changes

These are changes to the printed CLI output that may break scripts that parse it (often in CI automation): for example, added or removed columns to tabular output. By the way, if you find yourself having to update scripts for this reason, check if the command has a `--json` option to produce JSON output instead of tabular output. The JSON output is more stable in relation to such output changes.

* The `--all` option of the `balena envs` command is now the default behavior even if the option is not specified. Additional columns are printed by default. There is a `--json` option which is preferable for scripting.

* The `devices supported` command now displays the ARCH and ALIASES columns by default (previously, these columns were only available when `--verbose` was specified). There is a `--json` option which is preferable for scripting.

* The `apps` command now displays the SLUG column by default. There is a `--json` option which is preferable for scripting.

* The `tags` command no longer displays the ID column. This is part of an effort towards moving away from database IDs in favor of UUIDs or other unique identifiers. The tags can be identified by a combination of tag key and application / device / release identifier.

* The common error message of several CLI commands when the user is not logged in, but needs to be, was reworded to a more succinct single-line message: `Login required: use the "balena login" command to log in`

## Other changes

* The `--logs` option of the `build` and `deploy` commands is now the default behavior, revealing build logs by default (for example, the output of RUN commands in a Dockerfile). Many users would not realise the option existed and, without specifying it, would struggle to debug or fix issues in their projects, and would eventually contact balena's support team. A `--nologs` option was added in case it is desirable to reduce build output verbosity.

* This one was released shortly before v12 (v11.35.17), but worth mentioning here: the 4 `public-url` commands (`device public-url enable`, `device public-url disable`, `device public-url status` and `device public-url`) were consolidated in one: `device public-url`, with corresponding command-line options. It is not a breaking change because the old syntax is still supported, although `balena help device public-url` documents the new syntax only. (This change was made mainly to accommodate the CLI's under-the-hood migration to the `oclif` framework.)

## ChangeLog

The full ChangeLog with commit messages is at: https://github.com/balena-io/balena-cli/blob/master/CHANGELOG.md

Note that we were using "feature switches" to incrementally merge several of the v12 changes listed above, and for this reason several of them are listed under late v11 versions in the ChangeLog. (The code was merged but the features were dormant and "turned on" by the v12.0.0 release.) Look for commit messages including the "v12 preparations" prefix.