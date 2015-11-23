* Install go [here](https://golang.org/doc/install)
* Clone this repo to `$GOPATH/src/github.com/apigee`
  * `$GOPATH` should be the go project folder.  It should contain `bin, pkg, src`
* If you have not done so, set `export $PATH=$PATH:$GOPATH/bin`
* `cd $GOPATH/src/github.com/apigee/henchman`
* `go get github.com/tools/godep`
* `godep restore`
* `go build -o bin/henchman`