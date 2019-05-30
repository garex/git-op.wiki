## Internal

Build:

```bash
gox -ldflags '-X main.version='$(git describe --tags)
go install -ldflags '-X main.version='$(git describe --tags)
go build -ldflags '-X main.version='$(git describe --tags)
`