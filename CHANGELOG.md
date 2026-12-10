# Changelog

## [Unreleased][]

[Unreleased]: https://github.com/chaostoolkit/chaostoolkit/compare/1.21.4...HEAD

### Added

* Python 3.15 support: it is tested in CI and listed in the package
  classifiers. The agent output tests no longer call `os.path.basename`
  with a keyword argument, which Python 3.15 made positional-only.

## [1.21.4][] - 2026-10-05

[1.21.4]: https://github.com/chaostoolkit/chaostoolkit/compare/1.21.3...1.21.4

### Changed

* The `chaostoolkit-experiment` skill states that agents may read from
  production (telemetry, logs, configuration, light read-only requests) but
  never change or stress it without the user naming production explicitly
  and approving the plan.
* Container images build one release at a time, so an older release
  finishing late cannot move the `latest`, `basic` and `full` tags back.

## [1.21.3][] - 2026-10-05

[1.21.3]: https://github.com/chaostoolkit/chaostoolkit/compare/1.21.2...1.21.3

### Changed

* The `chaostoolkit-experiment` skill tells agents to show the user a short
  plan before every real run, in plain terms: what is tested, where, the
  traffic sent, the fault, every change to the environment and how it is
  restored, what healthy means, when the run stops early, and how long it
  takes. The `chaostoolkit-network-faults` skill lists the routing change to
  the proxy in that plan.
* The `chaostoolkit-experiment` skill forbids agents from treating production
  as an implicit target: access to it does not put it in scope. Faults, load,
  probes and changes need the user to name production explicitly and approve
  the plan; an environment that may be production is treated as one.
* The `chaostoolkit-experiment` skill tells agents to stop and ask when the
  blast radius looks wider than the question needs, even for a target in
  scope: shared dependencies, impact on other services or users, faults that
  cannot be limited to a fraction, load near capacity, or changes that are
  hard to undo. The agent explains what else could be affected and offers a
  narrower alternative.

## [1.21.2][] - 2026-10-05

[1.21.2]: https://github.com/chaostoolkit/chaostoolkit/compare/1.21.1...1.21.2

### Changed

* The container images workflow can be run manually to package the latest
  chaostoolkit installable from PyPI, or a given version. It waits up to 20
  minutes for a release to be installable, since PyPI's index can lag behind
  a publish.

### Fixed

* The `chaostoolkit-experiment` skill's load control asks oha for JSON with
  `--output-format json`, since recent oha releases removed `-j`. The load
  reference documents it and warns that oha no longer follows redirects by
  default since 1.15.

## [1.21.1][] - 2026-09-28

[1.21.1]: https://github.com/chaostoolkit/chaostoolkit/compare/1.21.0...1.21.1

### Changed

* When a run is interrupted by SIGTERM or SIGINT, the journal records it under
  `interruption`, and the agent report gives it as `interrupted_by`
  (`{"kind": "signal", "name": "SIGTERM", ...}`)
* The `chaostoolkit-experiment` skill tells agents to stop background runs
  with SIGTERM: shells start background jobs with SIGINT ignored
* The skill's load control stops generators reliably even when `chaos` runs
  with SIGINT ignored
* Releases publish container images through the container images workflow
  only, multi-arch, once the version is installable from PyPI, instead of a
  second amd64-only build that could overwrite `latest`. Both use the Docker
  Hub access token.

## [1.21.0][] - 2026-09-27

[1.21.0]: https://github.com/chaostoolkit/chaostoolkit/compare/1.20.0...1.21.0

### Added

* Experiments can declare Python dependencies under
  `runtime.python.dependencies`. The `run` and `validate` commands use `uv` to
  prepare those dependencies without modifying the current installation. An
  optional `runtime.python.version` selects an isolated Python runtime.
  SIGINT and SIGTERM received by `chaos` are relayed once to that runtime,
  which runs in its own session, so the experiment is interrupted gracefully,
  rollbacks are played and the run still reports.
* Official container images now include `uv` for experiment dependencies, and
  the basic/full builds now honor their `CTK_VERSION` build argument.
* `chaos run --output agent` writes a single JSON report on stdout once the
  run is over (schema `chaostoolkit/agent/run/v1`). It derives a
  deterministic `outcome` from the journal (`passed`, `deviated`,
  `baseline-not-met`, `probe-error`, `aborted`, `interrupted` or `error`),
  whether that outcome is `conclusive`, a short `verdict`, stable `warnings`
  codes (dry run, no steady-state hypothesis, failed method activities,
  rollbacks not played or failed), the safeguard that interrupted the run
  when `chaosaddons.controls.safeguards` recorded it, and a summary of the
  steady states, method and rollbacks. The exit code is unchanged by this
  mode.
* In agent mode, stdout carries the report only: whatever activities or
  controls print goes to stderr. When the uv runtime cannot be prepared, an
  `error` report is still written. An interruption that older
  chaostoolkit-lib versions recorded as a failed activity is reported as
  `interrupted`, never as a pass.
* `chaos validate --output agent` writes a single JSON report (schema
  `chaostoolkit/agent/validate/v1`) stating whether the experiment is valid
  and, if not, the first error found and at which stage.
* `chaos skills list|show|install` installs skills guiding coding agents
  (Claude, Codex, OpenCode) to design and run experiments with the Chaos
  Toolkit engine, in the workspace or the home directory.
  `chaostoolkit-experiment` covers experiment design (steady states from
  real data, error budget burn rate projection, load generation) and the
  engine contract; `chaostoolkit-network-faults` lets the method set and
  clear network faults through fault's engine (`faultlib`). When fault 1.0+
  is on `PATH`, its own skill is installed alongside with
  `fault skill install`.
* `chaos run --events-file PATH` streams the run's progress as
  newline-delimited JSON events to a file, for instance to follow a long run.

### Changed

* Moved the built-in Click group to `chaostoolkit.commands.root` while keeping
  all commands, plugin loading, and existing public CLI imports compatible.
* Requires `chaostoolkit-lib` 1.45.1+, so an interruption raised while a
  Python activity runs, for instance on SIGTERM, interrupts the run instead
  of being recorded as a failed activity.

## [1.20.0][] - 2026-08-08

[1.20.0]: https://github.com/chaostoolkit/chaostoolkit/compare/1.19.0...1.20.0

### Changed

* Requires Python 3.12+
* Bumped Github actions to build and publish container images
* Building container images for amd64 and arm64 architectures
* Make the entrypoint of the default container image to NOT be an absolute path
  to be more adaptable from the Kubernetes operator

## [1.19.0][] - 2024-02-20

[1.19.0]: https://github.com/chaostoolkit/chaostoolkit/compare/1.18.0...1.19.0

### Changed

* [POTENTIALLY BREAKING] Removed the `logzero` dependency as the package is now
  not maintained any longer. As all the Chaos Toolkit extensions directly
  import their loggers as `from logzero import loggger` the chaos toolkit now
  manages that logger and inject a fake `logzero` module into `sys.path`
  to replace the logger with the chaostoolkit one. Its behavior is the same
  with the same color scheme and file support. But at least we won't have to
  import that package any longer.

  Gradually, I will remove the dependency from all extensions. Meanwhile, you
  can now directly access the Chaos Toolkit logger as:

  ```python
  import logging

  logger = logging.getLogger("chaostoolkit")
  ```

* Refactored the cli module into sub-packages to help readability of each
  command. This will be the basis for future work on making some of the
  commands cleaner and more modern, it will also help when adding new
  commands

* Bumped `chaostoolkit-lib` to 1.42.0

* Moved the logging configuration function to `chaostoolkit-lib` (requires
  chaostoolkit-lib 1.42.0)

* Upgraded various GH actions so that we upgrade to nodejs 20

## [1.18.0][] - 2024-01-14

[1.18.0]: https://github.com/chaostoolkit/chaostoolkit/compare/1.17.1...1.18.0

### Fixed

* Script path name

### Changed

* Don't upload assets to GH release, leave them on Pypi only
* Bump dependencies
* Upgrade container images to latest baseline version
* Switched to pdm to build containers to better pin dependencies

## [1.17.1][] - 2024-01-14

[1.17.1]: https://github.com/chaostoolkit/chaostoolkit/compare/1.17.0...1.17.1

### Fixed

* Ensure Pypy package uses the tag version

## [1.17.0][] - 2024-01-11

[1.17.0]: https://github.com/chaostoolkit/chaostoolkit/compare/1.16.0...1.17.0

### Changed

* Switched to [pdm](https://pdm-project.org/) to manage the package
* Dropped support for Python 3.7 as it has been EOL for a while now. We will
  also drop support for Python 3.8 in 2024.

## [1.16.0][] - 2023-09-12

[1.16.0]: https://github.com/chaostoolkit/chaostoolkit/compare/1.15.1...1.16.0

### Fixed

* Always send deviated notication when status is indeed deviated

### Changed

* Switched to ruff to lint code
* Switched to direct Slack invite link
* Make sure to use latest importlib-metadata package even on Python 3.7

## [1.15.1][] - 2023-04-03

[1.15.1]: https://github.com/chaostoolkit/chaostoolkit/compare/1.15.0...1.15.1

### Fixed

- As we now depend on recent versions of `importlib_metadata` we need to 
  abide by its breaking compability changes. Specially at the bottom of the
  section [here](https://docs.python.org/3/library/importlib.metadata.html#entry-points).
  Fixes [#279][279]

[279]: https://github.com/chaostoolkit/chaostoolkit/issues/279

## [1.15.0][] - 2023-01-29

[1.15.0]: https://github.com/chaostoolkit/chaostoolkit/compare/1.14.0...1.15.0

### Added

- Support to define the runtime strategies for hypothesis and rollbacks from
  within the experiment itself. Usng the following block:

  ```json
  {
    "runtime": {
        "hypoethesis": {
            "strategy": "after-method-only"
        },
        "rollbacks": {
            "strategy": "always"
        }
    }
  }
  ```

  Only one of the two may be set. In all cases, these can be overriden by
  the CLI corresponding flags.

## [1.14.0][] - 2023-01-27

[1.14.0]: https://github.com/chaostoolkit/chaostoolkit/compare/1.13.0...1.14.0

- Addressed issue# 272 - removed vulnerabilities on container image built using Dockerfile-full
- Addressed issue# 272 - removed vulnerabilities on container image built using Dockerfile-basic
- Add support for control-file arguments to the the `chaos run` command

## [1.13.0][] - 2022-09-29

[1.13.0]: https://github.com/chaostoolkit/chaostoolkit/compare/1.12.0...1.13.0

### Changed

- Updated dependencies
- Upgraded GitHub actions

## [1.12.0][] - 2022-02-05

[1.12.0]: https://github.com/chaostoolkit/chaostoolkit/compare/1.11.0...1.12.0

### Added

* Full and basic container images abased of Debians bullseye
* `--log-file-level`: a new root level flag to set the log level of the
  `chaostoolkit.log` file

## [1.11.0][] - 2022-01-05

[1.11.0]: https://github.com/chaostoolkit/chaostoolkit/compare/1.10.1...1.11.0

### Changed

* Bump to Python 3.7 as a baseline since Python 3.6 is EOL

### Added

* Add Python 3.10 support

## [1.10.1][] - 2021-10-27

[1.10.1]: https://github.com/chaostoolkit/chaostoolkit/compare/1.10.0...1.10.1

### Changed

* Upgraded to python-json-logger 2.0+
* Fixed json logger format as per [#251][251]

[251]: https://github.com/chaostoolkit/chaostoolkit/issues/251

## [1.10.0][] - 2021-10-04

[1.10.0]: https://github.com/chaostoolkit/chaostoolkit/compare/1.9.6...1.10.0

### Changed

* Updated to chaostoolkit-lib 1.22+ to support new `dry` flag
* Updated release workflow to remove duplicate `needs` properties

### Added

* Added `.github/workflows/check_pr.yaml` which checks if a PR has modified the
CHANGELOG.md and if it changed/added tests
* Moved `pip install --upgrade pip setuptools wheel` step from `install-dev` to
`install` in the Makefile
* Updated `.github/workflows/check_pr.yaml` to check that both `CHANGELOG.md`
and `chaostoolkit/__init__.py` get updated in line with a new version
* Updated `Makefile` to specify `python3` instead of `python`

* Added dry run options:
  * `--dry=activities` runs all activities as dry run. (same as the old flag)
  * `--dry=actions` runs all actions as dry run.
  * `--dry=probes` runs all probes as dry run.
  * `--dry=pause` runs all activities with no pausing.

## [1.9.6][] - 2021-08-26

[1.9.6]: https://github.com/chaostoolkit/chaostoolkit/compare/1.9.5...1.9.6

### Fixed

* Actually update the version of the lib on release

## [1.9.5][] - 2021-08-26

[1.9.5]: https://github.com/chaostoolkit/chaostoolkit/compare/1.9.4...1.9.5

### Fixed

* Fixed version extracting in `setup.py`

## [1.9.4][] - 2021-08-26

[1.9.4]: https://github.com/chaostoolkit/chaostoolkit/compare/1.9.3...1.9.4

### Changed

* Bump version of `chaostoolkit-lib` to `~=1.21`
* Switched from pycodestyle/pylama to `black`, `flake8`, `isort`
* Update CI builds to build, lint, and test
* Applied `black`, `flake8`, and `isort` across the codebase
* Ran `pyupgrade --py36-plus`

## [1.9.3][] - 2021-08-24

[1.9.3]: https://github.com/chaostoolkit/chaostoolkit/compare/1.9.2...1.9.3

### Changed

* Fixed typo in `chaos init` prompt from `reognised` to `recognised`
* Changed `--hypothesis-strategy` method `continously` to `continuously`
* Changed `Schedule` parameter from `continous_hypothesis_frequency` to
  `continuous_hypothesis_frequency`
* Changed other minor typos

## [1.9.2][] - 2021-08-16

[1.9.2]: https://github.com/chaostoolkit/chaostoolkit/compare/1.9.1...1.9.2

### Added

* Add `.github/workflows/close_stale_issues.yaml` to mark Issues stale after `365` days
  Also closes them after `7` days of being `Stale`

### Changed

* Dockerfile now requires `--build-arg ctkversion=<version>` when building
* `.github/workflows/release.yaml` now uses a retry step for Docker builds to ensure we don't
  lose a race condition between PyPi and our build step

## [1.9.1][] - 2021-05-31

[1.9.1]: https://github.com/chaostoolkit/chaostoolkit/compare/1.9.0...1.9.1

### Changed

- Fixed `--var` and `--var-file` arguments parsing by addition of missing
  return into `validate_vars` function

## [1.9.0][] - 2021-02-18

[1.9.0]: https://github.com/chaostoolkit/chaostoolkit/compare/1.8.1...1.9.0

### Changed

- Remove Python 3.5 support. [Requires 3.6][208] at least now until end of 2021
  when [Python 3.6 reaches EOL][pyeol].

[pyeol]: https://devguide.python.org/#status-of-python-branches
[208]: https://github.com/chaostoolkit/chaostoolkit/issues/208

## [1.8.1][] - 2021-02-17

[1.8.1]: https://github.com/chaostoolkit/chaostoolkit/compare/1.8.0...1.8.1

**LAST VERSION SUPPORTING PYTHON 3.5**

### Changed

- Updated build scripts to support latest setuptools to build package properly

## [1.8.0][] - 2021-02-17

[1.8.0]: https://github.com/chaostoolkit/chaostoolkit/compare/1.7.1...1.8.0

### Changed

- Updated pyyaml to due to CVE-2020-14343 [#206][206]
- Pinning Chaos Toolkit lib to strictly less than 1.19.0 as it'll be the last
  one supporting Python 3.5 [#194][194]
- Moved to setup.cfg to manage build 

[206]: https://github.com/chaostoolkit/chaostoolkit/issues/206
[194]: https://github.com/chaostoolkit/chaostoolkit/issues/194

## [1.7.1][] - 2020-11-03

[1.7.1]: https://github.com/chaostoolkit/chaostoolkit/compare/1.7.0...1.7.1

### Changed

- Pass extra variables down to the runner for substitution
  [chaostoolkit-lib#192][ctklib192]

[ctklib192]: https://github.com/chaostoolkit/chaostoolkit-lib/issues/192

## [1.7.0][] - 2020-09-07

[1.7.0]: https://github.com/chaostoolkit/chaostoolkit/compare/1.6.0...1.7.0

### Added

* Add the `--hypothesis-strategy` flag to the `run` command. It defines how the
  steady-state hypothesis is applied. One of:
  * `default` is the classic mode where the hypothesis is run before and after
    the method
  * `before-method-only` runs the hypothesis once only before the method
  * `after-method-only` runs the hypothesis once only after the method. This is
    useful when you know your environment is not in the appropriate state
    before the conditions are applied
  * `during-method-only` runs the hypothesis repeatedly during the method but
    not before nor after
  * `continously` runs the hypothesis repeatedly during the method as well as
    before and after as usual
* Add the `--hypothesis-frequency` flag to the `run` command. This flag is
  only meaningful with `--hypothesis-strategy=during-method-only|continously`.
  It takes a floating number indicating how many seconds to wait between two
  executions of the hypothesis
* Add the `--fail-fast` flag to the `run` command. This flag is
  only meaningful with `--hypothesis-strategy=during-method-only|continously`.
  If set, this indicates the experiment should be marked as deviating
  immediately. When not provided, the hypothesis runs until the end of the
  method without terminating the experiment

### Changed

- Bump dependency on chaostoolkit-lib to 1.13.0 to support the steady state
  strategy

## [1.6.0][] - 2020-08-17

[1.6.0]: https://github.com/chaostoolkit/chaostoolkit/compare/1.5.0...1.6.0

## Added

- The `--var` and `--var-file` flags to override values in the configuration,
  and secrets for var files, blocks of the experiments. They take precedence
  for inlined values and allow to have data files managed externally to the
  experiment itself when environment variables are not an option for example.
  [#175][175]

[175]: https://github.com/chaostoolkit/chaostoolkit-lib/issues/175

## [1.5.0][] - 2020-07-06

[1.5.0]: https://github.com/chaostoolkit/chaostoolkit/compare/1.4.2...1.5.0

### Added

- Commands to get/set/remove an entry from the settings as well as show
  the settings file entirely [#65][65]
- Rollbacs runtime strategy flag [#176][176]
  
  Backwars compatible default strategy to run the rollbacks. This will run
  unless of a failed probe in the hypothesis or when a control interrupted
  the experiment (not passing the flag is equivalent to this):
  ```
  $ chaos run --rollback-strategy=default experiment.json
  ```

  Always run the rollbacks:
  ```
  $ chaos run --rollback-strategy=always experiment.json
  ```

  Never run the rollbacks:
  ```
  $ chaos run --rollback-strategy=never experiment.json
  ```

  Run the rollbacks only when deviated:
  ```
  $ chaos run --rollback-strategy=deviated experiment.json
  ```

[65]: https://github.com/chaostoolkit/chaostoolkit-lib/issues/65
[176]: https://github.com/chaostoolkit/chaostoolkit-lib/issues/176

## [1.4.2][] - 2020-04-29

[1.4.2]: https://github.com/chaostoolkit/chaostoolkit/compare/1.4.1...1.4.2

### Added
* New flag `--no-verify-tls` to `chaos run` and `chaos validate`commands;
  it disables TLS certificate verification when source is downloaded
  over a self-signed certificate endpoint.

### Changed

* Migrates CI/CD from TravisCI to Github Actions
* [Potentially breaking] Build the Docker image with a non-root user by default (rootless container).
  This is a potentially breaking change if you created your own docker image
  using the chaostoolkit/chaostoolkit as a base image.
* Allow validating experiments downloaded from URL: `chaos validate http://...`


## [1.4.1][] - 2020-02-20

[1.4.1]: https://github.com/chaostoolkit/chaostoolkit/compare/1.4.0...1.4.1

### Added

* Added build for Python 3.8

### Changed

* Fixed `importlib_metadata` different naming between Python 3.8 and
  earlier [#162][162]

[162]: https://github.com/chaostoolkit/chaostoolkit-lib/issues/162


## [1.4.0][] - 2020-02-20

[1.4.0]: https://github.com/chaostoolkit/chaostoolkit/compare/1.3.0...1.4.0

### Added

- Add critical level color to the logger
- Add chaos init exports experiment also in yaml format

  ```
  chaos init --experiment-path prod-experiment.yaml
  ```

### Changed

* Fixed Dockerfile so the right dependencies are installed at build time
* Replaced pkg_resource usage with python 3.8 backport importlib_metadata
* Bump chaostoolkit-lib dependency to 1.8.0

## [1.3.0][] - 2019-09-03

[1.3.0]: https://github.com/chaostoolkit/chaostoolkit/compare/1.2.0...1.3.0

### Added

- Load global controls before we even read the experiments so we can apply
  them before and after loading the experiment.

## [1.2.0][] - 2018-04-17

[1.2.0]: https://github.com/chaostoolkit/chaostoolkit/compare/1.1.0...1.2.0

### Added

- Support for structured logging [#122][122]

[122]: https://github.com/chaostoolkit/chaostoolkit/issues/122

### Changed

- Moved loading global controls back into `run_experiment` itself
  [chaostoolkit-lib#116][116]

[116]: https://github.com/chaostoolkit/chaostoolkit-lib/issues/116

## [1.1.0][] - 2018-04-17

[1.1.0]: https://github.com/chaostoolkit/chaostoolkit/compare/1.0.0...1.1.0

## Added

- Bump to Chaos Toolkit library 1.2.0
- Allow to declare and load controls from settings so they are globally
  applied to all your runs [chaostoolkit-lib#99][99]

  In your settings file, at `~/.chaostoolkit-lib/settings.yaml` add, for
  instance:

  ```yaml
  controls:
  my-own-control:
    provider:
      module: mypackage.mycontrole_module
      type: python
  ```

  This will load `mypackage/mycontrole_module.py` from your `PYTHONPATH`
  and use it as a [control][].
- Remove MacOSX build. Way too long for any benefits.
- Build against stable Python 3.7
- Ensure exit code is set in all cases

[control]: https://docs.chaostoolkit.org/reference/extending/create-control-extension/
[99]: https://github.com/chaostoolkit/chaostoolkit-lib/issues/99

## [1.0.0][] - 2018-02-21

[1.0.0]: https://github.com/chaostoolkit/chaostoolkit/compare/1.0.0rc4...1.0.0

## Changed

- Cleaned up package metadata

## [1.0.0rc4][] - 2018-02-21

[1.0.0rc4]: https://github.com/chaostoolkit/chaostoolkit/compare/1.0.0rc3...1.0.0rc4

## Added

- Ensure requirements-dev.txt is bundled with the package
- Bumped chaostoolkit-lib to 1.0.0
- Ensure we don't create installation problem by forcing a specific version

## [1.0.0rc3][] - 2018-01-29

[1.0.0rc3]: https://github.com/chaostoolkit/chaostoolkit/compare/1.0.0rc2...1.0.0rc3

## Changed

- Bump to chaostoolkit-lib 1.0.0rc3

## [1.0.0rc2][] - 2018-01-28

[1.0.0rc2]: https://github.com/chaostoolkit/chaostoolkit/compare/1.0.0rc1...1.0.0rc2

## Changed

- Bump to chaostoolkit-lib 1.0.0rc2
- Enable MacOSX travis build to ensure Chaos Toolkit does build there

## [1.0.0rc1][] - 2018-11-30

[1.0.0rc1]: https://github.com/chaostoolkit/chaostoolkit/compare/0.17.1...1.0.0rc1

## Changed

- Handle RC versioning when building release
- Pin dependency versions

## [0.17.1][] - 2018-11-30

[0.17.1]: https://github.com/chaostoolkit/chaostoolkit/compare/0.17.0...0.17.1

### Changed

* Remove `NoReturn` import as it is not available prior Python 3.6.5 [#90][90]

[90]: https://github.com/chaostoolkit/chaostoolkit/issues/90

## [0.17.0][] - 2018-11-29

[0.17.0]: https://github.com/chaostoolkit/chaostoolkit/compare/0.16.0...0.17.0

### Added

- add `info` command to display basic information such as version of the
  toolkit core library or installed extensions. Display also the current
  settings [#64][64]

[64]: https://github.com/chaostoolkit/chaostoolkit/issues/64

### Changed

- strip command name before sending it to check newer version as sometimes
  we get a tabulation character in there
- swap `logger.warn` for `logger.warning` as the former is obsolete

## [0.16.0][] - 2018-09-19

[0.16.0]: https://github.com/chaostoolkit/chaostoolkit/compare/0.15.0...0.16.0

### Added

- send a `RunFlowEvent.RunDeviated` event in addition to other events when the
  steady state deviated after the experimental method [#56][56]

[56]: https://github.com/chaostoolkit/chaostoolkit/issues/56

## [0.15.0][] - 2018-08-09

[0.15.0]: https://github.com/chaostoolkit/chaostoolkit/compare/0.14.0...0.15.0

## Added

- a new global flag `chaos --settings <path>` to explicitely specify the
  location of the Chaos Toolkit settings file
- experiments can now also be loaded from a HTTP(s) resource (with or without
  auth) as per [#53][53]

[53]: https://github.com/chaostoolkit/chaostoolkit/issues/53

## Changed

- by default, the run command will now set the exit code to 1 when the
  experiment is not successful (interrupted, aborted or failed). This can be
  bypassed by plugins so they have the opportunity to process the journal as
  well. In that case, they must set the exit code themselves to play nicely.

## [0.14.0][] - 2018-04-27

[0.14.0]: https://github.com/chaostoolkit/chaostoolkit/compare/0.13.0...0.14.0

### Changed

- Do not notify of experiment validation when running it (too noisy)
- Encode date, datetime, decimal and UUID to JSON explicitely

## [0.13.0][] - 2018-02-20

[0.13.0]: https://github.com/chaostoolkit/chaostoolkit/compare/0.12.0...0.13.0

### Changed

- Publish events for each step of the flow

## [0.12.0][] - 2018-02-09

[0.12.0]: https://github.com/chaostoolkit/chaostoolkit/compare/0.11.0...0.12.0

### Changed

- New `chaos init` wizard instructions

## [0.11.0][] - 2018-02-08

[0.11.0]: https://github.com/chaostoolkit/chaostoolkit/compare/0.10.0...0.11.0

### Changed

- Returning journal and experiment from run and validate commands for
  downstream applications
- Better guidance on init

## [0.10.0][] - 2018-02-06

[0.10.0]: https://github.com/chaostoolkit/chaostoolkit/compare/0.9.0...0.10.0

### Changed

- Create an empty experiment when no discovery was run beforehand [#27][27]
- Returns the generated experiment to external callers
- Name of the journal output from the run command is now `journal.json` rather
  than `chaos-report.json` [#31][31]
- Renamed the debug log from `experiment.log` to `chaostoolkit.log` because
  it is used for any commands, even when the experiment is not required
- The debug log is now appending
- The command being run is logged into the debug log
- You can bypass argument in the init command via empty string [#29][29]
- Allow to create steady-state hypothesis from init command [#28][28]
- Allow to set rollbacks from init command [#30][30]
- Pass command executed to checker for compatability [#36][36]
- Better logging of failed discovery [chaostoolkit-lib#29][29lib]
- Depending now on chaostoolkit-lib 0.14.0

[27]: https://github.com/chaostoolkit/chaostoolkit/issues/27
[28]: https://github.com/chaostoolkit/chaostoolkit/issues/28
[29]: https://github.com/chaostoolkit/chaostoolkit/issues/29
[30]: https://github.com/chaostoolkit/chaostoolkit/issues/30
[31]: https://github.com/chaostoolkit/chaostoolkit/issues/31
[36]: https://github.com/chaostoolkit/chaostoolkit/issues/36
[29lib]: https://github.com/chaostoolkit/chaostoolkit-lib/issues/29

## [0.9.0][] - 2018-01-17

[0.9.0]: https://github.com/chaostoolkit/chaostoolkit/compare/0.8.0...0.9.0

### Added

- Steady state hypothesis is not mandatory when exploring weaknesses [#18][18]

[18]: https://github.com/chaostoolkit/chaostoolkit/issues/18

## [0.8.0][] - 2018-01-16

[0.8.0]: https://github.com/chaostoolkit/chaostoolkit/compare/0.7.0...0.8.0

### Added

- New init feature [#23][23]

[23]: https://github.com/chaostoolkit/chaostoolkit/issues/23

## [0.7.0][] - 2018-01-16

[0.7.0]: https://github.com/chaostoolkit/chaostoolkit/compare/0.6.0...0.7.0

### Added

- New discovery feature

## [0.6.0][] - 2017-12-19

[0.6.0]: https://github.com/chaostoolkit/chaostoolkit/compare/0.5.0...0.6.0

### Changed

- Version check is now done server-side to remove semver dependency

## [0.5.0][] - 2017-12-17

[0.5.0]: https://github.com/chaostoolkit/chaostoolkit/compare/0.4.0...0.5.0

### Changed

- Log to file by default and added a flag to disable it
- Updated to chaostoolkit-lib 0.8.0

## [0.4.0][] - 2017-12-12

[0.4.0]: https://github.com/chaostoolkit/chaostoolkit/compare/0.3.0...0.4.0

### Added

- Added log-file flag to log the run (at DEBUG level) to a file

### Changed

- Bumped to chaostoolkit-lib 0.7.0

## [0.3.0][] - 2017-12-06

[0.3.0]: https://github.com/chaostoolkit/chaostoolkit/compare/0.2.8...0.3.0

### Changed

- Proper contact email address
- Ensuring latest spec version support from chaostoolkit-lib 0.6.0

## [0.2.8][] - 2017-11-30

[0.2.8]: https://github.com/chaostoolkit/chaostoolkit/compare/0.2.5...0.2.8

### Changed

-   Minor improvements of the version check
-   Triggering the documentation build on new releases so the doc is updated
    with the latest tag information


## [0.2.5][] - 2017-11-23

[0.2.5]: https://github.com/chaostoolkit/chaostoolkit/compare/0.2.4...0.2.5

### Added

-   Checking for newer release of the toolkit at runtime

## [0.2.4][] - 2017-10-12

[0.2.4]: https://github.com/chaostoolkit/chaostoolkit/compare/0.2.3...0.2.4

### Added

-   Enable CLI extensions
-   Provide a change directory argument when using the CLI

### Changed

-   Proper verbose log level

## [0.2.3][] - 2017-10-07

[0.2.3]: https://github.com/chaostoolkit/chaostoolkit/compare/0.2.2...0.2.3

### Changed

-   Not a universal wheel distribution

## [0.2.2][] - 2017-10-06

[0.2.2]: https://github.com/chaostoolkit/chaostoolkit/compare/0.2.1...0.2.2

### Changed

-   Removed old dependencies

## [0.2.1][] - 2017-10-06

[0.2.1]: https://github.com/chaostoolkit/chaostoolkit/compare/0.2.0...0.2.1

### Changed

-   Package up extra files when installed from source

## [0.2.0][] - 2017-10-06

[0.2.0]: https://github.com/chaostoolkit/chaostoolkit/compare/0.1.12...0.2.0

### Changed

-   Core code now lives in a dedicated project [chaoslib][chaoslib].
    chaostoolkit is now just the CLI of running experiments [#3][3]

[chaoslib]: https://github.com/chaostoolkit/chaostoolkit-lib
[3]: https://github.com/chaostoolkit/chaostoolkit/issues/3

## [0.1.12][] - 2017-10-03

[0.1.12]: https://github.com/chaostoolkit/chaostoolkit/compare/0.1.11...0.1.12

### Removed

-   Documentation has moved to its own project

## [0.1.11][] - 2017-10-02

[0.1.11]: https://github.com/chaostoolkit/chaostoolkit/compare/0.1.10...0.1.11

### Added

-   Ensure CNAME is set for the docs to be resolved via chaostoolkit.org

## [0.1.10][] - 2017-10-02

[0.1.9]: https://github.com/chaostoolkit/chaostoolkit/compare/0.1.9...0.1.10

### Added

-   Installing dependencies along with the command
-   Using a regular user to run from a Docker container

## [0.1.9][] - 2017-10-01

[0.1.9]: https://github.com/chaostoolkit/chaostoolkit/compare/0.1.8...0.1.9

### Changed

-   Switched to an alpine based Docker image for smaller footprint

## [0.1.8][] - 2017-10-01

[0.1.8]: https://github.com/chaostoolkit/chaostoolkit/compare/0.1.7...0.1.8

### Changed

-   Better installation docs

## [0.1.0][] - 2017-10-01

[0.1.0]: https://github.com/chaostoolkit/chaostoolkit/tree/0.1.0

### Added

-   Initial release
