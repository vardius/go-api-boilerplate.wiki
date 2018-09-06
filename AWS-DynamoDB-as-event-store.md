# TODO: Update for new kubernetes stack

To use [AWS DynamoDB](https://aws.amazon.com/dynamodb/) event store we need to add [localstack container](https://github.com/localstack/localstack). This way we can use a fully functional local AWS cloud stack.

### docker-compose.yml

```diff
version: '3.3'
services:
  proxy:
    depends_on:
+    - localstack

+ localstack:
+   image: localstack/localstack
+   container_name: localstack
+   environment:
+     - SERVICES=dynamodb:4569
+   ports:
+     - "8080:8080"
+     - "4567-4582:4567-4582"
+   networks:
+     - back_tier
```

Next thing we have to do is setup env variables.

### cmd/user/dist.env

```diff
+ AWS_REGION=us-east-1
+ AWS_ENDPOINT=http://localhost:4569
```

Finally we can switch memory event store to [DynamoDB](https://aws.amazon.com/dynamodb/) one as follow:

### cmd/user/main.go
```diff
package main

import (
+	"github.com/aws/aws-sdk-go/aws"
-	"github.com/vardius/go-api-boilerplate/pkg/common/infrastructure/eventstore/memory"
+	"github.com/vardius/go-api-boilerplate/pkg/common/infrastructure/eventstore/dynamodb"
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
```