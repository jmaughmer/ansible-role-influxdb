# Changelog

## Unreleased

### Added

- First release: install and configure InfluxDB 2.x on RHEL-compatible systems 9 and 10.
  - `influxdb2` server and `influxdb2-cli` from InfluxData's repository (GPG key,
    optional exact-version pin checked against the repository before anything
    changes, optional repo management off for mirrors and Satellite content views).
  - Configuration rendered from the package's own conventions:
    `/etc/influxdb/config.toml` (TOML, with an `influxdb_config_extra` merge dict)
    and `/etc/default/influxdb2` (the unit's EnvironmentFile, with an
    `influxdb_environment_extra` override dict, values quoted and escaped per
    the EnvironmentFile syntax). The package's `%post` script
    points `influxd` at the config file through `INFLUXD_CONFIG_PATH`; the role
    owns both files.
  - TLS from three sources — `selfsigned` (private CA plus a server certificate
    with SANs covering the FQDN, short hostname, localhost, loopback and the
    host's own address, reissued in the renewal window or on a missing SAN),
    `provided` (vault-friendly `ssl_certificates`, validated before anything is
    written: PEM, key/cert pairing, passphrase-free, unexpired), and
    `letsencrypt` (certbot standalone challenge from EPEL — the role installs
    the signed `epel-release` package for it — self-signed bootstrap,
    `certbot-renew.timer`, deploy hook re-copies and restarts). The key is
    always `0640 root:influxdb`: the unit runs as the `influxdb` user, and the
    packaged start script waits forever on a key it cannot read.
  - First-run onboarding (`influx setup`: org, bucket, admin user, token) gated
    by the server's own `GET /api/v2/setup` endpoint, so re-runs, the
    idempotence step, a stopped service and `--check` runs all skip it; the
    token rides in `INFLUX_TOKEN` rather than argv, `no_log` on the password.
  - firewalld rules for the bind port (plus 80 for the Let's Encrypt standalone
    challenge) while firewalld runs; optional SELinux file contexts for
    relocated directories (influxd itself runs unconfined).
  - `meta/argument_specs.yml` documents the role's interface for
    `ansible-doc -t role ansible-role-influxdb`; malformed input fails with an
    early type error before any task runs. `tasks/assert.yml` keeps the
    semantic checks argument specs can't express.
  - Molecule scenarios on the Proxmox test lab: `default` (self-signed TLS,
    VMID band 9313–9314) and `provided` (supplied-certificate fixture, band
    9315–9316), each on EL9 and EL10 with SELinux enforcing, running a
    `check` step after `idempotence`.
