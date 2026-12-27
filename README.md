# NIL SDK Installer

This Matrix project defines a proposed workload-based installer for NIL
Framework. It models component selection, dependency resolution, file
placement and shell configuration. To build and install the current SDK,
follow the [framework guide](https://github.com/exec-software/exec-nil-framework/blob/master/docs/getting-started/index.md).

**Implementation status.** The current Matrix compiler rejects expressions
in the installer, including the symbolic addition operator in
[the argument parser](src/main.matrix). The workload catalog, command
examples and file layout below describe the intended interface. They have
not been qualified for installing or updating an SDK.

## Inspect the project

Run from this repository's root, mounted at `sdkinstaller/` in a recursive
NIL Framework checkout. With a current SDK on `PATH`, use the project
checker to reproduce the outstanding diagnostics.

```sh
nilbuild check
```

The [project manifest](nil.project.nildata) selects `src/main.matrix`,
adds `src` to the import path and targets `build/`. The implementation
uses the NIL standard library and
[NILData](https://github.com/exec-software/exec-nilf-std/blob/main/docs/standard-library/nildata.md)
for structured configuration and installation state.

## Proposed workloads

| Workload | Selection |
| --- | --- |
| `core` | Compiler, interpreter, `nilbuild`, standard-library sources and binaries, and environment settings |
| `ui-dev` | Core tools plus the GTK 4 runtime, UI examples and UI documentation |
| `security-research` | Core tools plus testing, static analysis and auditing resources |
| `full` | All registered components, including documentation, editor support, debugging and CMake helpers |

Each component has a stable ID, display name, description, estimated size
in bytes, dependencies, a source path and optional environment settings.
The resolver expands the selected workloads and their dependencies, applies
exclusions and builds a file plan. The design calls for conflict detection
and deduplication before copying files. Catalog entries describe intended
inputs and do not guarantee those files are in a particular SDK release.

## Planned command line

The default interaction is a console wizard. The parser also recognizes
`--help`, `--list-workloads`, `--workload`, `--location`, `--without`
and `--dry-run`. Repeat a selection flag for multiple values. The proposed
dry run prints the selection and file plan before installation.

```sh
sdkinstaller --list-workloads
sdkinstaller --workload core --location "$HOME/nil-sdk" --dry-run
sdkinstaller --workload ui-dev --without ui.ui-examples --dry-run
sdkinstaller --workload security-research --dry-run
```

Workload definitions are currently embedded in the source. An external
`install-config.nildata` and a graphical wizard remain design goals.

## Source and proposed outputs

| Source | Responsibility |
| --- | --- |
| [Configuration](src/config/installer-config.matrix) | Component, workload, location, selection and installation-state records |
| [Registry](src/installer/workload.matrix) | Built-in workloads and component dependencies |
| [File plan](src/installer/file-plan.matrix) | Source-to-destination mappings and size estimates |
| [Console wizard](src/installer/console-wizard.matrix) | Interactive selection |
| [Environment](src/installer/env-setup.matrix) | Shell exports and persistent state |
| [Entry point](src/main.matrix) | Arguments, selection, dry run and installation sequence |

The proposed installation directory contains `nil.env` with POSIX shell
exports for `NIL_SDK_PATH` and `PATH`, including the installed `bin/`
directory. The proposed `sdkinstaller-state.nildata` manifest records the
SDK path, version, selected component IDs and installation time.

## Source package

[NIL Framework](https://github.com/exec-software/exec-nil-framework) mounts this
unit at `sdkinstaller`. The [Execute project](djinn.nilf-sdk-installer.nildata) and
[version](version) identify the source archive independently of SDK releases.

With the [Execute starter kit](https://github.com/exec-software/exec) CMake
driver installed, set `DJINN` to its `.execute/djinn.an` launcher. Run these
commands from this repository to inspect the unit and package its sources.

```sh
"$DJINN" inspect --project .
"$DJINN" package --project .
```

Find the archive in `.execute/djinn-void/packages/`. For integration testing,
use a framework checkout that pins this revision. The framework build supplies the shared toolchain. This component has no dedicated CMake target.
Run the following from the framework root with its build prerequisites installed.

```sh
python3 scripts/nilf_units.py verify
cmake -S . -B build -DBUILD_TESTING=ON
cmake --build build
ctest --test-dir build --output-on-failure --no-tests=error
```

See the [source packaging decision](docs/design/NIL-0181-version-framework-source-units.md)
for provenance and compatibility checks. Submit source changes here and
update the framework pin in a separate review.

[Contributors](contributors.md) · [MIT license](LICENSE) · [Security](SECURITY.md) · [Support Execute Software on Ko-fi](https://ko-fi.com/execsoftware)
