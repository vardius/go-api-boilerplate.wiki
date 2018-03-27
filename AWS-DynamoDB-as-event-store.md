To use AWS DynamoDB event store we need to add [localstack container](https://github.com/localstack/localstack). This way we can use a fully functional local AWS cloud stack.

### docker-compose.yml

```diff
version: '3.3'
services:
  proxy:
    image: golang:latest
    container_name: proxy
    environment:
      - BIN=proxy
      - GRPC_TRACE=all
      - GRPC_VERBOSITY=DEBUG
    env_file:
      - cmd/proxy/.env
    expose:
      - "3000"
    ports:
      - "2345:2345"
      - "3000:3000"
    volumes:
      - ./:/go/src/${PKG}
    networks:
      - proxy_tier
    depends_on:
      - user
+      - localstack
    working_dir: /go/src/${PKG}
    command: go run cmd/proxy/main.go
    # uncomment below to enable debugger
    # command: sh bin/dev.sh
    # privileged: true

  user:
    image: golang:latest
    container_name: user
    environment:
      - BIN=user
      - GRPC_TRACE=all
      - GRPC_VERBOSITY=DEBUG
    env_file:
      - cmd/user/.env
    expose:
      - "3001"
    ports:
      - "3001:3001"
    volumes:
      - ./:/go/src/${PKG}
    networks:
      - proxy_tier
      - back_tier
    healthcheck:
      test: curl -f http://localhost:3001 || exit 1
    working_dir: /go/src/${PKG}
    command: go run cmd/user/main.go

+  localstack:
+    image: localstack/localstack
+    container_name: localstack
+    environment:
+      - SERVICES=dynamodb:4569
+    ports:
+      - "8080:8080"
+      - "4567-4582:4567-4582"
+    networks:
+      - back_tier

networks:
  proxy_tier:
    driver: bridge
  back_tier:
    driver: bridge
```

Next thing we have to set up is env variables.

### cmd/user/dist.env

```
ENV=production
HOST=user
PORT=3001
SECRET=changeme
+AWS_REGION=us-east-1
+AWS_ENDPOINT=http://localhost:4569
```

Finally we can switch memory event store to DynamoDB one as follow:

### cmd/user/main.go
```diff
package main

import (
	"context"
	"fmt"
	"net"
	"time"

+	"github.com/aws/aws-sdk-go/aws"
	"github.com/caarlos0/env"
+	"github.com/vardius/go-api-boilerplate/pkg/common/aws/dynamodb/eventstore"
	"github.com/vardius/go-api-boilerplate/pkg/common/jwt"
	"github.com/vardius/go-api-boilerplate/pkg/common/log"
	"github.com/vardius/go-api-boilerplate/pkg/common/memory/commandbus"
	"github.com/vardius/go-api-boilerplate/pkg/common/memory/eventbus"
-	"github.com/vardius/go-api-boilerplate/pkg/common/memory/eventstore"
	"github.com/vardius/go-api-boilerplate/pkg/common/os/shutdown"
	server "github.com/vardius/go-api-boilerplate/pkg/user/interfaces/grpc"
	"github.com/vardius/go-api-boilerplate/pkg/user/interfaces/proto"
	"google.golang.org/grpc"
)

type config struct {
	Env         string `env:"ENV"          envDefault:"development"`
	Host        string `env:"HOST"         envDefault:"localhost"`
	Port        int    `env:"PORT"         envDefault:"3001"`
	Secret      string `env:"SECRET"       envDefault:"secret"`
+	AwsRegion   string `env:"AWS_REGION"   envDefault:"us-east-1"`
+	AwsEndpoint string `env:"AWS_ENDPOINT" envDefault:"http://localhost:4569"`
}

func main() {
	ctx := context.Background()

	cfg := config{}
	env.Parse(&cfg)

+	awsConfig := &aws.Config{
+		Region:   aws.String(cfg.AwsRegion),
+		Endpoint: aws.String(cfg.AwsEndpoint),
+	}

	logger := log.New(cfg.Env)
	jwtService := jwt.New([]byte(cfg.Secret), time.Hour*24)
-	eventStore := eventstore.New()
+	eventStore := eventstore.New("events", awsConfig)
	eventBus := eventbus.WithLogger("user", eventbus.New(), logger)
	commandBus := commandbus.WithLogger("user", commandbus.New(), logger)

	grpcServer := grpc.NewServer()
	userServer := server.New(
		commandBus,
		eventBus,
		eventStore,
		jwtService,
	)

	proto.RegisterUserServer(grpcServer, userServer)

	lis, err := net.Listen("tcp", fmt.Sprintf("%s:%d", cfg.Host, cfg.Port))
	if err != nil {
		logger.Critical(ctx, "failed to listen: %v\n", err)
	} else {
		logger.Info(ctx, "[user] running at %s:%d\n", cfg.Host, cfg.Port)
	}

	go func() {
		logger.Critical(ctx, "failed to serve: %v\n", grpcServer.Serve(lis))
	}()

	shutdown.GracefulStop(func() {
		logger.Info(ctx, "[user] shutting down...\n")

		grpcServer.GracefulStop()

		logger.Info(ctx, "[user] gracefully stopped\n")
	})
}
```