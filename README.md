# cni-config

Watches this node's own `Node.spec.podCIDRs` and writes a `bridge`/`host-local`/`loopback` CNI
conflist for it (`/etc/cni/net.d/10-bridge.conflist`): a bridge per node, addresses from that
node's own podCIDR, and no overlay. The plugins are already in `/opt/cni/bin` on every Talos node.

## Pod MTU

The bridge and every pod's interface take the MTU in the Node's `slipmesh.net/mesh_mtu`
annotation. A value that is not an integer from 1280 to 65535 is logged as an error and treated as
no annotation.

A Node without the annotation is waited on for 10 s after start. After that the conflist goes out
without `mtu`, which leaves the kernel's default, and is rewritten as soon as the annotation
appears. A change reaches new pods only: a running pod keeps its MTU until it is restarted.

## What it does not do

It writes one file and never touches routing. Something else must carry each node's podCIDR to the
other nodes; in slipmesh that is the `router` extension of
[talos-extensions](https://github.com/slipmesh/talos-extensions), which announces any kernel route
inside the configured pod subnet. A replacement CNI works with it as long as it leaves a route to
the node's podCIDR in the kernel table. Without some CNI, pods have no network.

## Deploy

Through Talos's `cluster.network.cni` machine config:

```yaml
cluster:
  network:
    cni:
      name: custom
      urls:
        - https://github.com/slipmesh/cni-config/releases/download/vX.Y.Z/daemonset.yaml
```

Talos applies it only at bootstrap and never removes it. On an existing cluster,
`kubectl apply -f <same URL>` does the same, or a GitOps tool can own the manifest. Each release's
`daemonset.yaml` pins the image to that release's tag.

## Memory report

At start and every ten minutes, the binary logs a `memory` line at debug level: the live heap,
`RssAnon` and `RssFile`, and the Node watch events and errors since start. To turn it on alone, set
the container's `RUST_LOG` to `info,cni_config::memstats=debug`.

## Release

Run the Release PR workflow (Actions, then Release PR). It opens `chore: release vX.Y.Z`, which
sets `version` in `Cargo.toml` and the image tag in `deploy/daemonset.yaml`, and regenerates
`CHANGELOG.md`. Merging it builds `ghcr.io/slipmesh/cni-config:sha-<commit>`, tags the image and
the commit `vX.Y.Z`, and creates a GitHub Release with `daemonset.yaml` attached, its image pinned
to the tag. Every other push and pull request only checks.

## Local development

Code style: [`docs/CODESTYLE.md`](docs/CODESTYLE.md).

```sh
cargo test
cargo clippy --all-targets --all-features -- -D warnings
cargo fmt --all -- --check
cargo deny --locked check licenses bans sources
```

CI runs clippy and the tests against the musl target the image ships;
`cargo test --target <arch>-unknown-linux-musl` locally needs `musl-gcc` (Debian/Ubuntu
`musl-tools`). Running the binary needs a cluster: the in-cluster config, or `KUBECONFIG`.

## License

MIT or Apache-2.0, at your option - see [`LICENSE-MIT`](./LICENSE-MIT) and
[`LICENSE-APACHE`](./LICENSE-APACHE). The image carries the licenses and notices of what is linked
into the binary in `/usr/share/licenses/cni-config/`, rendered with
[cargo-about](https://embarkstudios.github.io/cargo-about/) from [`about.toml`](about.toml) and
[`about.hbs`](about.hbs).
