The `/ci` comment command runs the Test Installer workflow on a pull request, over the whole default test matrix or a part of it that you choose.

Only users with write access to openssl/installer can use `/ci`.

## When you need it

Test Installer runs automatically on a pull request only when its branch is in openssl/installer itself. A pull request from a fork is built and tested only through a `/ci`. Read the fork's changes before you comment: the run builds them with the repository's Advanced Installer licence.

For any pull request, `/ci` also lets you run a narrower or wider part of the matrix than the automatic run, or run it again.

## Usage

Comment on the pull request, with `/ci` at the start of the first line:

- `/ci` runs the default matrix.
- `/ci <key>=<value>[,<value>...] ...` runs the part of the matrix you select.

A comma means "any of these values" for one key. A space separates keys, and the matrix runs every combination of them. A key you leave out takes its default values.

| Key | Values | Default |
| --- | --- | --- |
| `arch` | `x64`, `x86`, `arm64` | all |
| `flavor` | `vs`, `hybrid` | all |
| `openssl-ref` | `openssl-4.1`, `openssl-4.0`, `openssl-3.5` | `openssl-4.1` |
| `format` | `exe`, `msi` | all |
| `os` | `windows-2022`, `windows-2025`, `windows-11-arm` | all |
| `tests` | `none` | install tests run |

- `arch`, `flavor` and `openssl-ref` choose which installers are built. `arm64` is built only as `hybrid`.
- `format` and `os` choose the install tests. `arm64` installers are tested on `windows-11-arm`; `x64` and `x86` on `windows-2022` and `windows-2025`.
- `tests=none` builds the installers and runs no install tests. It can't be combined with `format` or `os`.
- An install test brings in the build it installs, and each build brings in its FIPS provider build.

The keys, their values and their defaults come from `.github/ci-matrix.json` on `main`, not from the pull request. If the table here and the file ever differ, the file is right.

## Examples

    /ci
    /ci arch=x64
    /ci arch=x86 os=windows-2025
    /ci arch=x64,arm64 format=msi
    /ci openssl-ref=openssl-3.5 tests=none

## Good to know

- Each `/ci` creates one check run, named after the selection, for example `Test Installer (arch=x86 os=windows-2025)` or `Test Installer (default)`. It appears in the pull request's Checks tab and links to the Actions run.
- The run tests the pull request's head commit at the moment of the comment. Commits pushed later aren't included; comment `/ci` again to test them.
- Repeating a selection cancels that selection's run if it's still in progress and starts a new one. Different selections run side by side.
- An axis given exactly its default values counts as left out, so `/ci` and `/ci format=exe,msi` are the same selection.
- Edited comments, and comments on closed or merged pull requests, are ignored.
- Check runs from `/ci` are informational and don't block merging.
- If the dispatch fails, the bot replies with the exact `/ci` command to retry.
