# How do I update a dependency?

Istio uses Go modules to manage its dependencies. After enabling modules, use the standard go tooling to import or update a dependency (e.g. `go get dependency@version`).

Before you commit, make sure to update the vendor directory:

```sh
go mod tidy
go mod vendor
```

The CI system is configured to only rely on vendor directory currently.

## Historical FAQ

We tried vendor as a submodule and while it has a lot of benefits it also proved too much complexity ([#4746](https://github.com/istio/istio/issues/4746)) so we switched to fully checked-in vendor.

Please ask/see @nmittler @rshriram @geeknoid for any question or issue with vendor

[Historical vendor experiment FAQ](https://github.com/istio/vendor-istio/blob/master/README.md)