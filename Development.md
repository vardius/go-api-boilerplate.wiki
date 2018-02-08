To setup development environment simply run [docker-compose](https://docs.docker.com/compose/gettingstarted/) command. The containers will be set up for each binaries and other services required for application to run.

You can debug your program with [Delve](https://github.com/derekparker/delve) which is a debugger for the Go programming language running on port **2345**. Repository includes [VS Code](https://code.visualstudio.com/) settings to enable [remote dubbuging](https://github.com/Microsoft/vscode-go/wiki/Debugging-Go-code-using-VS-Code) within docker containers.

By default `apiserver` binary is set up for debugging.
```yaml
version: '3.3'
services:
  apiserver:
    image: golang:latest
    container_name: apiserver
    expose:
      - "${SERVER_PORT}"
    ports:
      - "2345:2345"
    command: sh dev.sh
    privileged: true
```

If you want to debug other binary just edit the [docker-compose.yml](https://github.com/vardius/go-api-boilerplate/blob/master/docker-compose.yml) file and expose other service on the debugger port. **Remember only one service can be exposed on that port at the same time**. Then update [debugger config](https://github.com/vardius/go-api-boilerplate/blob/master/.vscode/launch.json) and let the VS Code know which service to debug. **Remember** to move `privileged: true` to given service as well, otherwise *docker-compose* will not be able to run `sh dev.sh` command.