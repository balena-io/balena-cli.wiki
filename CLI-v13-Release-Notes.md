# balena CLI v13.0.0 Release Notes

# DRAFT DOCUMENT - CLI v13 HAS NOT BEEN RELEASED YET! :-)

## Breaking changes

* Node.js v10 is no longer supported. This is only relevant for users who choose to install the balena CLI through the [advanced npm installation method](https://github.com/balena-io/balena-cli/blob/master/INSTALL.md) (not recommended). Users who install the balena CLI through the graphical installers for Windows and macOS, or the standalone zip package for Linux, are not affected as those installers bundle in their own copy of Node.js.

* The `--gitignore` and `--nogitignore` options of the `push`/`build`/`deploy` commands have been removed. Their use was already deprecated for more than a year in balena CLI v12. The balena CLI disregards `.gitgnore` files, but takes into account `.dockerignore` files. See `balena help push` for more details.

* The `-a`, `--app` or `--application` options of several commands have been replaced with `-f` or `--fleet`. Already for several months, CLI v12 had been printing a warning message if the former options were used instead of the latter. This is related to the platform-wide renaming of "applications" to "fleets". Check the full list of affected CLI commands and more details at [Renaming of Applications to Fleets](Renaming-of-Applications-to-Fleets).

* `balena envs`: The deprecated `--all` and `--verbose` options were removed.
* `balena fleets`: The deprecated `--verbose` option was removed.

## Output format changes

* The JSON properties 'appName' or 'application_name' were renamed respectively 'fleetName' or 'fleet_name' when the `--json` option is used for some commands. Check the full list of affected CLI commands and more details at [Renaming of Applications to Fleets](Renaming-of-Applications-to-Fleets).

* The word 'App' or 'Application' (and case variations) was renamed 'Fleet' in the column headers of commands that produce tabular output. Check the full list of affected CLI commands and more details at [Renaming of Applications to Fleets](Renaming-of-Applications-to-Fleets).

* The `balena envs` command now prints fleet slugs in the format `'org/name'` rather than just the fleet name, to reduce ambiguity.

## ChangeLog

The full ChangeLog with commit messages is at: https://github.com/balena-io/balena-cli/blob/master/CHANGELOG.md

"Feature switches" were used to incrementally merge several of the changes listed above, and for this reason the Changelog may list them as v12 versions. The code was present in v12 but dormant and activated by the v13.0.0 release. Look for commit messages starting with "v13 preparations".