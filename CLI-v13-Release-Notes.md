# balena CLI v13.0.0 Release Notes

balena CLI v13.0.0 is a maintenance release that focuses on removing several deprecated commands
and flags, and completing the [Renaming of Applications to Fleets](Renaming-of-Applications-to-Fleets).
Support for Node.js v10 is also removed, in line with balena SDK v16.

## Breaking changes

* Node.js v10 is no longer supported. This is only relevant for users who choose to install the balena CLI through the [advanced npm installation method](https://github.com/balena-io/balena-cli/blob/master/INSTALL.md) (not recommended). Users who install the balena CLI through the graphical installers for Windows and macOS, or the standalone zip package for Linux, are not affected as those installers bundle in their own copy of Node.js.

* The `-a`, `--app` or `--application` options of many commands have been replaced with `-f` or `--fleet`. Already for several months, CLI v12 had been printing a warning message if the former options were used instead of the latter. This is related to the platform-wide renaming of "applications" to "fleets". Check the full list of affected CLI commands and more details at [Renaming of Applications to Fleets](Renaming-of-Applications-to-Fleets).

* `balena build / deploy / push`:
  * The deprecated `--gitignore` and `--nogitignore` options were removed. See `balena help build / deploy / push` for more details.
  * The deprecated `--convert-eol` option was removed.

* `balena devices supported`: The deprecated `--verbose` and `--discontinued` options were removed.

* `balena envs`: The deprecated `--all` and `--verbose` options were removed.

* `balena fleets`: The deprecated `--verbose` option was removed.

* `balena os configure`: The deprecated `--device-api-key` option was removed.

* `balena devices`: the JSON property `'application_name'` (or `'fleet_name'` in some v12 versions) was renamed to `'fleet'` AND its value is now the fleet slug in the format `'organization/fleetName'` (rather than just the fleet name without the organization).

* `balena envs`: the JSON property `'appName'` (or `'fleetName'` in some v12 versions) was renamed to `'fleet'` AND its value is now the fleet slug in the format `'organization/fleetName'` (rather than just the fleet name without the organization).

* `balena fleet create`: the fleet's numeric database ID is no longer printed in the confirmation message, only the fleet's slug and default device type.

* `balena os download`, `balena os versions`: the word "recommended" is no longer printed next to the latest (topmost) OS versions.

* The word 'App' or 'Application' (and case variations) was renamed 'Fleet' in the column headers of commands that produce tabular output. Check the full list of affected CLI commands and more details at [Renaming of Applications to Fleets](Renaming-of-Applications-to-Fleets).

## ChangeLog

The full ChangeLog with commit messages is at: https://github.com/balena-io/balena-cli/blob/master/CHANGELOG.md

Feature switches were used to incrementally merge several of the changes listed above, and for this reason the Changelog may list them as v12 versions (typically commit messages starting with "v13 preparations").