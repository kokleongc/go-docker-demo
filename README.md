# go-docker-demo

A dummy Go project for the sharing of containerisation on 30 April 2026.

## Building

```sh
# Build for Windows
MSYS_NO_PATHCONV=1 podman run --rm -v "$PWD":/usr/src/myapp -w /usr/src/myapp -e GOOS=windows -e GOARCH=amd64 golang:1.26 go build -buildvcs=false -v

# Run on the host (Windows)
./go-docker-demo.exe

# Build for Linux
MSYS_NO_PATHCONV=1 podman run --rm -v "$PWD":/usr/src/myapp -w /usr/src/myapp golang:1.26 go build -buildvcs=false -v

# Run on Linux (container)
MSYS_NO_PATHCONV=1 podman run --rm -v "$PWD":/usr/src/myapp -w /usr/src/myapp golang:1.26 ./go-docker-demo
```

Notes:

- `MSYS_NO_PATHCONV=1` inhibits Git Bash's behaviour of converting Unix-style paths into Windows-style paths.
- `--rm` tells Podman to remove the container after the build (we only care about the final built binary).
- `-v "$PWD":/usr/src/myapp` tells Podman to bind mount the current directory into _/usr/src/myapp_ in the container. This allows the Go compiler to read the source files and write the binary in the current directory.
- `-w /usr/src/myapp` tells Podman to set the current working directory of the container to _/usr/src/myapp_.
- `-e GOOS=windows` tells the Go compiler to build for Windows by setting the environment variable `GOOS`.
- `-e GOARCH=amd64` tells the Go compiler to build 64-bit binaries by setting the environment variable `GOARCH`.
- `golang:1.26` tells Podman which version (tag) of the `golang` image to use (effectively pinning the version of the Go toolchain).
- `go build -buildvcs=false -v` runs the Go compiler to build the project.
    - Run `podman run --rm golang:1.26 go help build` to see what these flags mean.
