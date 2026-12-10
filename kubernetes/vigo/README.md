# vigo

Controls a Samsung The Frame TV and exposes it to Apple Home. Source and sample manifests: https://github.com/yuha0/vigo (`deploy/`).

- Keep a plain copy of `keyring.json` outside the cluster. `sealed-vigo-keyring.yaml` only decrypts on this cluster, and a database backup is useless without the keyring.
- vigo-core: the TV only accepts WebSocket connections from its own subnet. The gateway masquerades lab traffic to it.
- vigo-home: a second interface `net1` on `lab` (Multus `kube-system/lab`, static 10.106.255.103) carries HomeKit mDNS and HAP, instead of `hostNetwork`. The static IP is why it runs one replica.
