# Development

## Dependencies

Following sections describe how to obtain dependencies for building OVPM.

### Golang 

You should set up _Golang_ `>=v1.16` on your system.

### Protobuf & GRPC

You should have the latest _protobuf_ compiler together with **Google development headers and types** present on your system.

```bash
# on Fedora 33
$ dnf install -y protobuf-compiler protobuf-static
```

Also you should have the latest _go_, _grpc_, _grpc-gateway_ and _openapiv2_ proto compiler plugins on your system.

```bash
# on Go 1.16
$ go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
$ go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest
$ go install github.com/grpc-ecosystem/grpc-gateway/v2/protoc-gen-grpc-gateway@latest
$ go install github.com/grpc-ecosystem/grpc-gateway/v2/protoc-gen-openapiv2@latest
```

### Yarn

You should have the latest _Yarn_ package manager on your system for building the WebUI.

```bash
# on Fedora 33
$ dnf -y yarnpkg nodejs
```


### Bindata

You should have _go-bindata_ on your system in order to be able to bundle assets and static files into the ovpmd server binary.

```bash
$ go install github.com/kevinburke/go-bindata/go-bindata@latest
```

### NFPM 

You should have the latest nfpm on your system in order to be able to create OS distributions.

```bash
$ go install github.com/goreleaser/nfpm/cmd/nfpm@latest
```

## Bundling

In order to bundle all assets and statics into a go package you can invoke `$ make bundle`.

## Building

In order to build and output binaries to the `./bin/` directory you can invoke `$ make build`.

## Distribution

In order to create _DEB_ and _RPM_ distributions to `./dist/` directory you can invoke `$ make dist`.