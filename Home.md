Welcome to the go-api-boilerplate wiki!

The main purpose of this project is to provide boilerplate project setup using using best practices, DDD, CQRS, ES, gRPC. Featuring kubernetes for both development and production environments. Allowing to work with environment reflecting production one, allowing to reduce any misconfigurations.

This is mono-repository of many services such as authentication or user domain. Each service has it own code base with exception of shared packages to simplify things for this boilerplate. Services communicate witch each other using gRPC. Each service might expose HTTP API for external communication or/and gRPC.

This project setup should reduce the time spent on environment configuration for the whole kubernetes cluster and/or each of micro-service. Extracting each of services to own repository or keeping it as mono-repo should be a matter of preference.

- [1. Getting Started](https://github.com/vardius/go-api-boilerplate/wiki/1.-Getting-Started)
  - [1.1. Prerequisites](https://github.com/vardius/go-api-boilerplate/wiki/1.1.-Prerequisites)
  - [1.2. Makefile](https://github.com/vardius/go-api-boilerplate/wiki/1.2.-Makefile)
- [2. Installing and Setting up](https://github.com/vardius/go-api-boilerplate/wiki/2.-Installing-and-Setting-up)
  - [2.1. Dashboard](https://github.com/vardius/go-api-boilerplate/wiki/2.1.-Dashboard)
  - [2.2. Running](https://github.com/vardius/go-api-boilerplate/wiki/2.2.-Running)
  - [2.3. Debugging](https://github.com/vardius/go-api-boilerplate/wiki/2.3.-Debugging)
  - [2.4. gRPC](https://github.com/vardius/go-api-boilerplate/wiki/2.4.-gRPC)
- [3. Configuration](https://github.com/vardius/go-api-boilerplate/wiki/3.-Configuration)
  - [3.1. Configuring environment](https://github.com/vardius/go-api-boilerplate/wiki/3.1.-Configuring-environment)
  - [3.2. Configuring Values](https://github.com/vardius/go-api-boilerplate/wiki/3.2.-Configuring-Values)
  - [3.3. Cert manager](https://github.com/vardius/go-api-boilerplate/wiki/3.3.-Cert-manager)
- [4. Guides](https://github.com/vardius/go-api-boilerplate/wiki/4.-Guides)
  - [4.1. Authentication](https://github.com/vardius/go-api-boilerplate/wiki/4.1.-Authentication)
  - [4.2. Changing Event Store](https://github.com/vardius/go-api-boilerplate/wiki/4.2.-Changing-Event-Store)
  - [4.3. Migrations](https://github.com/vardius/go-api-boilerplate/wiki/4.3.-Migrations)