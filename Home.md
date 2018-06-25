Building

1. checkout coredns
1. add `_ "github.com/goodes/dnsplugin"` to imports or `coredns.go`
1. add `dnsplugin:github.com/goodes/dnsplugin` to `plugins.cfg`
1. run `dep ensure`
1. `make clean; make`
1. `./coredns -plugins`