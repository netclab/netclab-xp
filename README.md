# netclab-xp, routers operated from Kubernetes

[![published](https://static.production.devnetcloud.com/codeexchange/assets/images/devnet-published.svg)](https://developer.cisco.com/codeexchange/github/repo/netclab/netclab-xp)

> ***Extend Kubernetes to manage any resource anywhere***
> <br>Powered by [crossplane.io](https://www.crossplane.io)

**Crossplane Configuration packages that operate routers from Kubernetes.** Router settings
become Kubernetes resources: declarative, versioned, reviewable, and reconciled like anything
else in a cluster.

- **[configuration-aws-vpn](https://netclab.dev/netclab-xp/aws-vpn/)**, tags `aws-vpn/v*`:
  one object makes the VPN connection on AWS and both tunnels on a Cisco IOS XE router, and
  rotates their keys one tunnel at a time.
- **[configuration-iosxe](https://netclab.dev/netclab-xp/iosxe/)**, tags `iosxe/v*`: an
  object per section of an IOS XE router's IPsec configuration, over RESTCONF and the CLI by
  RPC; a router configured by hand is adopted one section at a time, and a post-quantum
  preshared key is kept though the YANG lacks it.
- **[configuration-eos](https://netclab.dev/netclab-xp/eos/)**, tags `eos/v*`: Arista EOS,
  one kind with two compositions, RESTCONF or eAPI picked by a label. Until `v0.5.0` it was
  published as `netclab-xp`; those releases stay where they are.

Documentation, with a quick start for each package:
**[netclab.dev/netclab-xp](https://netclab.dev/netclab-xp/)**. The approach behind them:
**[netclab.dev](https://netclab.dev/)**.

## Installation

Needs the [prerequisites of netclab](https://github.com/netclab/netclab-chart#-prerequisites):
Docker, kind, kubectl, Helm, and uv. Every package needs Crossplane v2.1.1 or newer. A kind
cluster with Crossplane and one package:

```bash
CROSSPLANE=<release>          # a Crossplane v2 release
PACKAGE=configuration-iosxe   # or configuration-aws-vpn, configuration-eos
VERSION=<version>             # the package's newest tag, without its prefix

uvx netclab up --cluster xp --crossplane ${CROSSPLANE} \
  --configuration xpkg.upbound.io/netclab/${PACKAGE}:${VERSION}
```

IOS XE routers need RESTCONF and a user it accepts; tested on Catalyst 8000V 17.18.
configuration-aws-vpn also needs the AWS provider and an AWS account. Both are in the
package's quick start.

## Usage

Part 9 of
[Cisco's IPsec series](https://blogs.cisco.com/developer/post-quantum-key-exchange-on-cisco-routers-ipsec-series-part-9)
with configuration-iosxe: Tunnel0 between two routers, with a post-quantum preshared key
(PPK, RFC 8784) mixed into IKEv2, kept on the routers by reconcile.

Set each `Device`'s `address` to its router's RESTCONF address,
`iosxe/examples/device/r1.yaml` and `iosxe/scenarios/part9/r3/device.yaml`, then:

```bash
git clone https://github.com/netclab/netclab-xp
cd netclab-xp
kubectl apply -k iosxe/scenarios/prerequisites
kubectl kustomize --load-restrictor LoadRestrictionsNone iosxe/scenarios/part9 \
  | kubectl apply -f -
kubectl get tunnelinterface -n lab
```

```console
NAME                    DEVICE   INTERFACE   TUNNEL-MODE   ADDRESS            MODE      OPER    IKE-SA   WANTS-NAME   SYNCED   READY   COMPOSITION                          AGE
r1--tunnel0--d311cfe5   r1       Tunnel0     ipsec-ipv4    192.168.100.1/24   Replace   ready   1/1                   True     True    tunnelinterfaces.iosxe.netclab.dev   5m54s
r3--tunnel0--d311cfe5   r3       Tunnel0     ipsec-ipv4    192.168.100.2/24   Replace   ready   1/1                   True     True    tunnelinterfaces.iosxe.netclab.dev   5m54s
```

Teardown, and each package's quick start:
[Site-to-Site VPN to AWS](https://netclab.dev/netclab-xp/aws-vpn/#quick-start),
[IPsec on IOS XE](https://netclab.dev/netclab-xp/iosxe/#quick-start),
[Arista EOS](https://netclab.dev/netclab-xp/eos/).

## Contributing & extending

Contributions are welcome: new vendor-specific resource types, higher-level
abstractions, better compositions, examples, tests, or documentation.

## License

Licensed under the [Apache-2.0 License](LICENSE).
Copyright 2025-present Michal Bakalarski and Netclab Contributors.
