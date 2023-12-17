
## vscode conf


```json
{
    "files.trimTrailingWhitespace": true,
    "go.testFlags": [
        "-v"
    ],
    "go.testEnvVars": {
        "GOFLAGS": "-count=1"
    },
    "[go]": {
        "editor.defaultFormatter": "golang.go"
    },
}
```

## mac

```sh
-tag=dynamic
```


## docker build-env

```sh
FROM golang:alpine AS myapp-build-env
WORKDIR /go
ADD . /go/src/example.com/myapp
ENV GOPATH=/go
RUN go version
RUN apk add git && \
    cd /go/src/example.com/myapp && \
    GO111MODULE=on CGO_ENABLED=0 GOOS=linux GOARCH=amd64  go build -o myapp
```

## Godep

```shell
go get github.com/tools/godep
```

```shell
godep save
```

## Go1.5+ by gcm

```shell
gvm install go1.4.3 -B
gvm use go1.4.3
export GOROOT_BOOTSTRAP=$GOROOT
gvm install go1.14.4
gvm use go1.14.4
```

## Gin

* Disable routing log

```go
gin.DefaultWriter = ioutil.Discard // (1) it works perfect!
```

```go
r := gin.New()						// (2) this works the same way!!
r.Use(gin.Recovery())
```
