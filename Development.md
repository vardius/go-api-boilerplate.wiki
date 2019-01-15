# Makefile

```bash
➜  go-api-boilerplate git:(master) ✗ make help
version                        Show version
key                            [HTTP] Generate key
cert                           [HTTP] Generate self signed certificate
docker-build                   [DOCKER] Build given container. Example: `make docker-build BIN=user`
docker-run                     [DOCKER] Run container on given port. Example: `make docker-run BIN=user PORT=3000`
docker-stop                    [DOCKER] Stop docker container. Example: `make docker-stop BIN=user`
docker-rm                      [DOCKER] Stop and then remove docker container. Example: `make docker-rm BIN=user`
docker-publish                 [DOCKER] Docker publish. Example: `make docker-publish BIN=user REGISTRY=https://your-registry.com`
docker-tag                     [DOCKER] Tag current container. Example: `make docker-tag BIN=user REGISTRY=https://your-registry.com`
docker-release                 [DOCKER] Docker release - build, tag and push the container. Example: `make docker-release BIN=user REGISTRY=https://your-registry.com`
helm-install                   [HELM] Deploy the Helm chart for service. Example: `make helm-install BIN=user`
helm-upgrade                   [HELM] Update the Helm chart for service. Example: `make helm-upgrade BIN=user`
helm-history                   [HELM] See what revisions have been made to the service's helm chart. Example: `make helm-history BIN=user`
helm-dependencies              [HELM] Update helm chart's dependencies for service. Example: `make helm-dependencies BIN=user`
helm-delete                    [HELM] Delete helm chart for service. Example: `make helm-delete BIN=user`
helm-install-app               [HELM] Deploy the Helm chart for application. Example: `make helm-install-app`
helm-upgrade-app               [HELM] Update the Helm chart for application. Example: `make helm-upgrade-app`
helm-history-app               [HELM] See what revisions have been made to the application's helm chart. Example: `make helm-history-app`
helm-dependencies-app          [HELM] Update helm chart's dependencies for application. Example: `make helm-dependencies-app`
helm-delete-app                [HELM] Delete helm chart for application. Example: `make helm-delete-app`
telepresence-swap-local        [TELEPRESENCE] Replace the existing deployment with the Telepresence proxy for local process. Example: `make telepresence-swap-local BIN=user PORT=3000 DEPLOYMENT=go-api-boilerplate-user`
telepresence-swap-docker       [TELEPRESENCE] Replace the existing deployment with the Telepresence proxy for local docker image. Example: `make telepresence-swap-docker BIN=user PORT=3000 DEPLOYMENT=go-api-boilerplate-user`
aws-repo-login                 [HELPER] login to AWS-ECR
```