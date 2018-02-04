# Docker
Each binary will have its own docker container.
## Build
Build the container(s)

**Build all binaries**
```sh
$> make all-build
```
**Build single binary**
```sh
$> make build-apiserver
```
## Run
Run container(s) on port configured in `.env`

**Run all binaries**
```sh
$> make all-run
```
**Run single binary**
```sh
$> make run-apiserver
```
## Release
build, tag and push the container(s)

**Release all binaries**
```sh
$> make all-release
```
**Release single binary**
```sh
$> make release-apiserver
```
# Makefile
Available commands:

`build`, `run`, `stop`, `rm`, `release`, `publish`, `publish-latest`, `publish-version`, `tag`, `tag-latest`, `tag-version`

All comands follow the same convention for all binaries add `all-` prefix, for one binary add `-%` sufix where `%` is a directory name underneath `cmd`. For more informations about commands check [Makefile](Makefile).