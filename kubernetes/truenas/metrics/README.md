# Collect TrueNAS metrics

Follow the guide in [Supporterino/truenas-graphite-to-prometheus](https://github.com/Supporterino/truenas-graphite-to-prometheus):

## Steps:

Run ansible playbook role [truenas-exporter](../../../ansible/roles/truenas-exporter):

```
cd ansible
uv run ansible-playbook -i inventory/truenas.ini truenas.yml
```

It manages everything on TrueNAS through `midclt`, bumping `truenas_exporter_version` in the inventory upgrades both the image and `netdata.conf`:

1. `graphite_exporter` app on TrueNAS ([upstream guide](https://github.com/Supporterino/truenas-graphite-to-prometheus/blob/v2.2.1/TRUENAS.md)).

   Graphite plaintext protocol doesn't work very well over long-lived TCP connections behind
   Cilium BGP LB, likely ECMP causing partial writes and reconnects and netdata complains `netdata ERROR : MAIN : EXPORTING: failed to write data to '10.200.0.5:9109'. Willing to write 34496 bytes, wrote 8286 bytes. Will re-connect. (errno 11, Resource temporarily unavailable)`.
   So the exporter runs on TrueNAS itself. If this is fixed, the example manifest can be retrived from commit dfd61569857cb746f76250c629704c1410fec4bc.

2. The `netdata` reporting exporter pointing to it ([upstream guide](https://github.com/Supporterino/truenas-graphite-to-prometheus/tree/v2.2.1?tab=readme-ov-file#getting-started)).

3. Upstream `netdata.conf`. TrueNAS middleware regenerates `/etc/netdata/netdata.conf` on every boot, every netdata restart it triggers (e.g. editing a reporting exporter) and every upgrade. The role keeps the upstream copy on a pool dataset and a POSTINIT init script installs a systemd drop-in in `/run` whose `ExecStartPre` copies it over the generated file before every netdata start.
