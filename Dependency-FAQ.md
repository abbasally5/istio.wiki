# How do I update a dependency?

Istio uses Go modules to manage its dependencies. After enabling modules, use the standard go tooling to import or update a dependency (e.g. `go get dependency@version`).

Before you commit, make sure to update the module files: `go mod tidy` or `make format`

Here is an example for updating istio.io/api to the latest:

```sh
go get istio.io/api@latest
go mod tidy
```