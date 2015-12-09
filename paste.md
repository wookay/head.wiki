rm -rf golang/go-darwin-amd64-bootstrap 
export GOROOT_BOOTSTRAP="$(CURDIR)/golang/go1.4" && cd golang/go/src && GOOS=darwin GOARCH=amd64 ./bootstrap.bash