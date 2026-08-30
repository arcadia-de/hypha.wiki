# Developer Guide

You will need the following things:

- A C compiler
  - [gcc](https://gcc.gnu.org/) --- `v16.1.1 20260625+`
  - [clang](https://clang.llvm.org/) --- `v22.1.6+`
- [git](https://git-scm.com/) --- `v2.55.0+`
- [ninja](https://ninja-build.org/) --- `v1.13.2+`
- [go](https://go.dev/) --- `v1.26.4+`
- [meson](https://mesonbuild.com/) --- `v1.11.1+`
- [pkg-config](https://www.freedesktop.org/wiki/Software/pkg-config/) --- `v2.5.1+`
- An npm package manager, if you plan to build the dashboard
  - [npm](https://www.npmjs.com/package/npm) --- `v12.0.2+`
  - [pnpm](https://pnpm.io/) --- `v10.28.1+`
- A docker build environment, if you plan to build any of the containers
  - [docker](https://www.docker.com/) --- `v29.6.1+`
  - [docker buildx](https://github.com/docker/buildx) --- `v0.35.0+`

The following libraries installed:

> You can consult w/ the Dockerfile on how to install these manually, or use your preferred package manager

- [libuv](https://github.com/libuv/libuv) --- `v1.52.1+`
- [lua54](https://www.lua.org/) --- `v5.4.8+`
- [jansson](https://github.com/akheron/jansson) --- `v2.15.0+`
- [libsodium](https://github.com/jedisct1/libsodium) --- `v1.0.22+`
- [uuid](https://linux.die.net/man/3/libuuid) --- `v2.42.2+`
- [libxxhash](https://github.com/cyan4973/xxhash) --- `v0.8.3+`
- [libarchive](https://github.com/libarchive/libarchive) --- `v3.8.8+`
- [libgit2](https://github.com/libgit2/libgit2) --- `v1.9.4+`
- [graphviz](https://gitlab.com/graphviz/graphviz/) --- `v15.1.0+`
- [libiwasm](https://github.com/wasm-micro-runtime/wasm-micro-runtime) --- `v2.2.0+`
- [tracy](https://github.com/wolfpld/tracy)* --- `any`
- [gtest](https://github.com/google/googletest)* --- `v1.17.0+`

## 0. Cloning The Project

> We don't rely on any git submodules, so you can just do a simple clone

```sh
git clone https://github.com/arcadia-de/hypha
```

## 1. Setting Up The Engine Workspace

First, we need to setup the engine build workspace using meson:

```sh
# from the root of the project:
meson setup build
```

## 2. Setting Up The Dashboard Workspace

> This step is optional - for now

Second, we need to setup the dashboard workspace using your preferred [npm](https://www.npmjs.com/) flavoured package manager

> We recommend [pnpm](https://pnpm.io/) instead of npm

```sh
# in the <root>/dashboard/ folder:
npm install
# or, preferably:
pnpm install
```

## 3. Building From Source

> Consult w/ the [build docs](https://github.com/arcadia-de/hypha/wiki/Building) for more information.

Essentially:

```sh
# ideally you want to run meson `setup build --reconfigure` before
ninja -C build
```

## 4. Running the Engine Tests

The core engine code (in C) has their own tests using GoogleTest (GTest) and Meson, you can run them by doing:

```sh
meson test -C build
```

## 5. Building the CLI

> Consult w/ the [build docs](https://github.com/arcadia-de/hypha/wiki/Building) for more information.

The CLI is built in Go (using CGo) and layered on top of the engine, you can build it by doing:

> Setting PKG_CONFIG_PATH *is important*, the Go sources link against the Engine library (built in C)
> Meson provides a .pc file for pkg-config to find the library

```sh
CGO_ENABLED=1                                                                              \
PKG_CONFIG_PATH="$(pwd)/build/meson-uninstalled:$PKG_CONFIG_PATH"                          \
go build -ldflags="-X main.Version=0.0.0 -linkmode=external -extldflags=-Wl,--gc-sections" \
  -o hypha                                                                                 \
  cmd/hypha/main.go
```

## 6. Running the CLI Tests

The CLI comes with its own suite of tests, you can run them by doing:

> Setting PKG_CONFIG_PATH *is important*, the Go sources link against the Engine library (built in C)
> Meson provides a .pc file for pkg-config to find the library

```sh
PKG_CONFIG_PATH="$(pwd)/build/meson-uninstalled:$PKG_CONFIG_PATH" \
go test ./internal/hypha/ && \
go test ./internal/cli/
```

## 7. Building the Sandbox Container

We provide a sandbox container for testing, you can build it by doing:

```sh
docker buildx build . \
  -f Dockerfile.dev   \
  -t hypha-sandbox
```

Once you have built the sandbox, you can then run Hypha in an isolated interactive shell by doing:

```sh
docker run             \
  -it                  \
  --rm                 \
  --name hypha-sandbox \
  -v $(pwd):/workspace \
  hypha-sandbox
```

## Troubleshooting

### Missing `hypha-uninstalled` pkg-config

As stated above, the Go sources (mostly in `internal/hypha`) are built on top of the C engine sources.

In a lot of `.go` files you will see:

```go
/*
#cgo pkg-config: hypha-uninstalled
...
*/
import "C"
```

If `go build` or `go test` (or other Go related command) fails talking about `pkg-config`
not being able to find `hypha-uninstalled`.

You must set the `$PKG_CONFIG_PATH` environment variable:

```sh
export PKG_CONFIG_PATH="$(pwd)/build/meson-uninstalled:$PKG_CONFIG_PATH" \
```
