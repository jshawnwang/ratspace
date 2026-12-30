# Ratspace on RHEL 8 (fork build)

This fork adds one thing: a plain RHEL 8 x86_64 binary (glibc 2.28),
built in GitHub Actions inside a Rocky Linux 8 container.
Everything else is upstream Ratspace, unchanged.

## Own vs upstream

| Feature | Upstream | This fork |
| --- | --- | --- |
| Release binary | Ubuntu build, TTY + P2P (default features) | RHEL 8 container build, slim: `--no-default-features --features p2p` |
| TTY desktop (libseat/libinput/libudev) | Yes, via `tty` feature | No — dropped on purpose for RHEL 8 |
| Headless session host | Yes | Yes |
| TUI viewer (`attach --tui`) | Yes | Yes |
| P2P remotes | Yes | Yes (`p2p` feature kept) |
| Version stamp | Crate version | `RATSPACE_BUILD_VERSION` env at build time, e.g. `0.5.0-pr1-12301741`; falls back to crate version |

Upstream claims above are from upstream `Cargo.toml` features and
`.github/workflows/release.yml` at the fork point. The slim build still
links the unconditional smithay backends (drm/gbm/winit/pixman/wayland),
so the runtime libraries below are still needed. CI verifies the exact
`DT_NEEDED` list and the glibc ceiling on every build; if this page and
CI disagree, CI is right and this page is a bug.

## Runtime packages (RHEL 8 / Rocky 8 / Alma 8)

Expected from the linked libraries — confirm against the CI `ldd` output
for your exact build:

```sh
sudo dnf install libdrm mesa-libgbm mesa-libEGL mesa-libGL libglvnd \
  pixman wayland libxkbcommon fontconfig libxcb libX11 libXcursor \
  systemd-libs
```

No direct link to libseat, libinput or libudev (CI checks `DT_NEEDED`).
`libudev.so.1` still arrives transitively via mesa/libgbm (see CI `ldd`);
on RHEL 8 it is provided by `systemd-libs`, part of a base install.

## Run

```sh
tar -xzf ratspace-*-rhel8-x86_64.tar.gz
./ratspace --version
./ratspace --json session create work   # headless host, background
./ratspace attach --tui work            # viewer inside this terminal
./ratspace session stop work
```

## Unverified

- Real RHEL 8 machine run (CI container is Rocky 8, not a desktop install)
- Graphical app rendering quality in the TUI viewer (colored blocks vs
  sharp Kitty placeholders in your terminal)
- X-only apps / XWayland, input methods, TTY desktop (not in this build)
- CPU-only rendering performance with no GPU
