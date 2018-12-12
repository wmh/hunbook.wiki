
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
gvm install go1.9.7
gvm use go1.9.7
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
