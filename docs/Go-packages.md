
## btcd

* `github.com/btcsuite/btcd/btcec: module github.com/btcsuite/btcd@latest found (v0.23.4), but does not contain package github.com/btcsuite/btcd/btcec`
 * 改:

```go
import "github.com/btcsuite/btcd/btcec/v2"
```
 * or:

```sh
# 原舊版 lib 直接改用新版的 lib
replace github.com/btcsuite/btcd/btcec => github.com/btcsuite/btcd/btcec/v2 v2.3.2
```

* 如果有些 project 用到新版有些用到舊版，那就 GG 惹

