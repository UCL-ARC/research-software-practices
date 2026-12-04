# Go

Golang code should use the language's built-in formatting and auditing tools:

- [`go fmt`](https://pkg.go.dev/cmd/gofmt)
- [`go vet`](https://pkg.go.dev/cmd/vet)
- [`go fix`](https://pkg.go.dev/cmd/fix)

and follow the [Google style guide](https://google.github.io/styleguide/go/) which builds on [Effective Go](https://go.dev/doc/effective_go).
In addition to the built-in tools, we also recommend [`golangci-lint`](https://golangci-lint.run/docs):

```
go install github.com/golangci/golangci-lint/v2/cmd/golangci-lint@latest
golangci-lint run
```

We usually adhere to the [golang-standards/project-layout](https://github.com/golang-standards/project-layout) to help readers navigate the project codebase.
