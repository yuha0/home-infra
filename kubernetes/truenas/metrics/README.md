# Collect TrueNAS metrics

Based on [Supporterino/truenas-graphite-to-prometheus](https://github.com/Supporterino/truenas-graphite-to-prometheus). Set up by the [truenas-exporter](../../../ansible/roles/truenas-exporter) role:

```
cd ansible
uv run ansible-playbook -i inventory/truenas.ini truenas.yml
```

The role manages, via `midclt`:

1. The `graphite-exporter` app, on TrueNAS itself. Graphite plaintext over long-lived TCP breaks behind Cilium BGP LB (netdata: `failed to write data ... Will re-connect. (errno 11, Resource temporarily unavailable)`). The in-cluster manifest is in commit dfd61569857cb746f76250c629704c1410fec4bc.
2. The `netdata` reporting exporter sending to it.
3. Upstream `netdata.conf`. Middleware regenerates `/etc/netdata/netdata.conf` on every boot and on every netdata restart it triggers. A POSTINIT init script installs a `/run` systemd drop-in whose `ExecStartPre` copies the upstream file over it.
