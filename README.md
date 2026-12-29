# Drift

A container runtime written in Rust. Drift implements the [OCI runtime spec](https://github.com/opencontainers/runtime-spec),
like runc, so Docker, Podman and containerd can start containers with it. It is based on
[youki](https://github.com/youki-dev/youki) and follows youki's development.

Drift is maintained by [Kitebind](https://github.com/Kitebind).

## Why Drift

- **Faster starts, less memory.** youki's own benchmark, one container from creation to deletion, measured about half
  of runc's time. Through Docker, whose own work takes most of the time, the gain is smaller: on one test server a
  `docker run --rm` took about 210 ms on Drift and 230 ms on runc.
- **Memory-safe and self-contained.** Written in Rust, and the musl builds are a single static binary.
- **Fixes sooner.** Drift releases come from youki's `main` branch, so fixes don't wait for a youki release. Each release
  first passes youki's unit tests and the OCI runtime integration tests.
- **Next to runc, not instead of it.** Docker keeps its default runtime; you choose Drift per container.

## Install

Each [release](https://github.com/Kitebind/drift/releases) has `drift-<version>-<arch>-<libc>.tar.gz` for x86_64 and
aarch64, with glibc (`gnu`) and static (`musl`) builds, and `SHA256SUMS`.

```bash
VERSION=0.1.0 ARCH=$(uname -m)
curl -fsSLO https://github.com/Kitebind/drift/releases/download/v$VERSION/drift-$VERSION-$ARCH-musl.tar.gz
curl -fsSLO https://github.com/Kitebind/drift/releases/download/v$VERSION/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing
tar -xzf drift-$VERSION-$ARCH-musl.tar.gz drift
sudo install -m 755 drift /usr/local/bin/drift
drift --version
```

Drift needs Linux 5.3 or newer, with cgroup v1 or v2.

## Use it with Docker

Add Drift to Docker's runtimes in `/etc/docker/daemon.json`, keeping anything else the file holds:

```json
{
  "runtimes": {
    "drift": { "path": "/usr/local/bin/drift" }
  }
}
```

Then reload Docker. Running containers keep running:

```bash
sudo systemctl reload docker
docker run --rm --runtime drift hello-world
```

In Compose, set it per service:

```yaml
services:
  web:
    image: nginx
    runtime: drift
```

Docker's default stays runc. Most images work on Drift; if one doesn't, run it on runc and open an issue.

## Use it with Podman

```bash
sudo podman run --rm --runtime /usr/local/bin/drift busybox echo hello
```

## Kubernetes and containerd

youki's [Kubernetes guide](https://youki-dev.github.io/youki/user/kubernetes.html) applies to Drift: use
`/usr/local/bin/drift` as the runtime binary and `drift` as the handler and RuntimeClass name.

## How Drift differs from youki

Drift is youki's code with its own name. What changes:

| | youki | Drift |
| --- | --- | --- |
| Binary | `youki` | `drift` |
| `--version` | `youki version: 0.9.0` | `drift version: 0.1.0`, then `based on: youki 0.9.0` |
| State folder | `/run/youki` | `/run/drift` (rootless: `$XDG_RUNTIME_DIR/drift`, `/run/user/<uid>/drift`, `~/.drift/run` or `/tmp/drift-<uid>`) |
| Journal identifier | `youki` | `drift` |
| Releases | youki's versions | Drift's own versions, built from youki's `main` |

The Rust crates (`libcontainer`, `libcgroups`, `liboci-cli`) and the `YOUKI_*` environment variables keep youki's names.
[NOTICE](NOTICE) lists every changed file.

## Build from source

You need Rust (the version in `rust-toolchain.toml`) and [just](https://github.com/casey/just#installation).

Debian, Ubuntu and related distributions:

```bash
sudo apt-get install pkg-config libsystemd-dev build-essential libelf-dev libseccomp-dev libclang-dev libssl-dev
```

Fedora, CentOS, RHEL and related distributions:

```bash
sudo dnf install pkg-config systemd-devel elfutils-libelf-devel libseccomp-devel clang-devel openssl-devel
```

Then:

```bash
git clone https://github.com/Kitebind/drift.git
cd drift
just build            # release build: ./drift
./drift --help
just test-basic       # unit and doc tests
just test-oci         # OCI runtime integration tests (needs Go and node-tap; see opencontainers/runtime-tools)
```

The build also makes a `./youki` link to `./drift`, because youki's test scripts run that name.

## Documentation

youki's [user and developer documentation](https://youki-dev.github.io/youki/) covers Drift too: read `youki` as
`drift` in the commands.

## Contributing

Pull requests are welcome. If a bug is in youki's code as well, please also report it to
[youki](https://github.com/youki-dev/youki/issues), so every user of that code gets the fix.

## License and credit

Drift is licensed under the [Apache License 2.0](LICENSE), like youki. It is a modified version of youki, Copyright
Contributors to youki, established as youki a Series of LF Projects, LLC. See [NOTICE](NOTICE).

Drift is not affiliated with or endorsed by the youki project, the Cloud Native Computing Foundation or the Linux
Foundation. The name youki is used here only to say where Drift comes from.
