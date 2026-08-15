Chisel DevOps Quickstart (Beginner)

Prerequisites
- Go 1.20+ installed (https://go.dev/doc/install)
- Docker (optional, to build/run container)
- Git and a GitHub account with push access for PRs

Basic commands (run from repository root)

1. Run unit tests locally

```bash
cd go/chisel
make test
# or
go test ./... -v
```

2. Build binary locally

```bash
cd go/chisel
make linux
# or for a simple local build
go build -o chisel .
```

3. Build Docker image (multi-stage Dockerfile already present)

```bash
cd go/chisel
make docker-build
# or
docker build -t chisel:local .
```

4. Run Docker image

```bash
make docker-run
# or
docker run --rm -it -p 9312:9312 chisel:local --help
```

5. Useful Makefile targets
- make lint — runs go fmt and go vet
- make test — runs unit tests with coverage
- make docker — builds a Docker image (legacy target)
- make docker-build, make docker-run — convenience targets added for beginners

6. Creating a PR
- Fork the repo, create a branch, commit changes, push branch, open a Pull Request. Follow CONTRIBUTING.md and use the provided PR template.
- Ensure CI (the new CI job runs fmt/vet/tests for go/chisel) passes on your PR.

Notes for beginners
- Start with small, focused changes. Run `make lint` and `make test` before committing.
- Use the PR checklist in .github/PULL_REQUEST_TEMPLATE.md; add tests if you change behavior.
