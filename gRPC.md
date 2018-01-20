# Generating client and server code
Next we need to generate the gRPC client and server interfaces from our .proto service definition. We do this using the protocol buffer compiler protoc with a special gRPC Go plugin. For more info [read](https://grpc.io/docs/quickstart/go.html)

From the `rpc` directory run:
```bash
$ protoc -I domain domain/service.proto --go_out=plugins=grpc:domain
```
Running this command generates the following file in the `rpc/domain` directory:

* service.pb.go

This contains:

All the protocol buffer code to populate, serialize, and retrieve our request and response message types
An interface type (or stub) for clients to call with the methods defined in the Domain service.
An interface type for servers to implement, also with the methods defined in the Domain service.