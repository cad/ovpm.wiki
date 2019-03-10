# Building

After you did some changes to the source code, you can build the ovpm (client) and ovpmd (server) binaries by applying the following.

```
$ export GOPATH=/root/gocode

$ cd /root/gocode
 
$ go get -u github.com/cad/ovpm/...
$ go get -u github.com/jteeuwen/go-bindata/...

$ cd ~/gocode/src/github.com/cad/ovpm

$ go generate (this will run go-bindata to collect and embed templates and webui files)

$ GOOS=linux  go build  -o /root/gocode/bin/ovpmd ./cmd/ovpmd
$ GOOS=linux go build -o /root/gocode/bin/ovpm ./cmd/ovpm 
```
Thanks [robshep](https://github.com/robshep) for putting this together.