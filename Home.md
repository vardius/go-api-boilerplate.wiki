# Prerequisites
In order to run this project you need to have Docker > 1.17.05 for building the production image and Kubernetes cluster > 1.11 for running pods installed.

# Instalation
```bash
git clone git@github.com:vardius/go-api-boilerplate.git
```

# Configuration
Remember to change all imports from `github.com/vardius/go-api-boilerplate/*` to `your-repository/*`

# Repository structure
Repository holds three top-level directories, `pkg` and `cmd`.

`pkg` contains common shared code base.

`cmd` contains directories for each of binaries and bounded context.

`helm` contains helm charts for kubernetes deployments.

## [Directory Layout](https://godoc.org/github.com/vardius/go-api-boilerplate#pkg-subdirectories)