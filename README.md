# ansible-role-influxdb

An Ansible role that installs and configures InfluxDB 2.x on RHEL, AlmaLinux and Rocky Linux 9 and 10.

What it does:

- Installs the `influxdb2` server from InfluxData's own repository — InfluxDB 2.x is not in the base Enterprise Linux repositories — with GPG-checked metadata, and an optional exact-version pin that is checked against the repository before anything changes.
- Renders the server configuration: `/etc/influxdb/config.toml`, the package's own config file (its `%post` script points `influxd` at it through `INFLUXD_CONFIG_PATH` in `/etc/default/influxdb2`, the unit's EnvironmentFile), plus an `influxdb_config_extra` merge dict for the keys the role doesn't surface.
- TLS from one of three sources: a self-signed CA and server certificate the role creates, certificates you supply with their keys in Ansible Vault, or Let's Encrypt through certbot's standalone challenge. The key is always readable by the `influxdb` user the unit runs as.
- Runs the first-run onboarding once — organization, bucket, admin user and token via `influx setup` — gated by the server's own `/api/v2/setup` endpoint, so clients (e.g. [ansible-role-telegraf](https://github.com/jmaughmer/ansible-role-telegraf)) can connect immediately.
- Opens the bind port in firewalld (plus 80 for the Let's Encrypt standalone challenge), with optional SELinux file contexts for relocated directories.
- Molecule tests on the Proxmox test lab's VMs: EL9 and EL10, SELinux enforcing.

## Requirements

- **Control node:** ansible-core 2.15 or later. Collections from `requirements.yml`: `ansible.posix`, `community.general` and `community.crypto`.
- **Target hosts:** RHEL, AlmaLinux or Rocky Linux 9 or 10, reachable over SSH, with access to `repos.influxdata.com` (or a mirror of it).
- **Targets:** the `influxdb2` package's own dependencies. The role installs `python3-cryptography` (for `community.crypto`), the `influxdb2-cli` package (the `influx` CLI, when `influxdb_setup` is true — it is not a dependency of the server package) and, for the Let's Encrypt source, `certbot` from EPEL (the signed `epel-release` package; set `influxdb_epel_manage: false` if you already have EPEL or a mirror of it).

## Supported platforms

| Distribution | Versions | Tested |
|---|---|---|
| RHEL | 9, 10 | via the AlmaLinux builds below |
| AlmaLinux | 9, 10 | yes — the [molecule scenario](#testing) |
| Rocky Linux | 9, 10 | not tested |
| Other EL rebuilds | — | add to `influxdb_supported_distributions`; untested |
| EL8 | — | the InfluxData repository has no rhel/8 tree; the role asserts 9 or 10 |

The preflight asserts the `RedHat` os family, a distribution in `influxdb_supported_distributions`, and a major version in 9 or 10.

## Quick start

```yaml
- hosts: influxdb_servers
  become: true
  roles:
    - role: ansible-role-influxdb
      vars:
        influxdb_setup_org: corp
        influxdb_setup_bucket: metrics
        influxdb_setup_password: !vault |
          $ANSIBLE_VAULT;1.1;AES256
          ...
```

That installs the server and CLI, renders the configuration with TLS (self-signed by default), starts the service, and runs the onboarding once. Point clients at `https://<host>:8086` with the token from the CLI profile.

## Package source

InfluxDB comes from InfluxData's repository. The role manages it unless told otherwise:

- `influxdb_manage_repo: true` (default) imports the GPG key (`influxdb_repo_gpgkey`) and writes `/etc/yum.repos.d/influxdata.repo` with `influxdb_repo_baseurl` — the InfluxData repository for the host's release and architecture. Set it false when the repository is managed elsewhere (a mirror, a Satellite content view); the packages then come from whatever repositories are enabled on the host. Note that ansible-role-telegraf writes the same repository file with the `-compat` key: on a host running both roles, whichever ran last owns the file, but both keys stay in the RPM keyring, so verification works either way.
- `influxdb_repo_gpgkey` defaults to the **full** archive key (`influxdata-archive.key`): current influxdb2 releases are signed with a signing subkey only that key carries, so the `-compat` key (which ansible-role-telegraf uses) stops verifying once InfluxData rotates the archive signing keys. The `influxdata-archive-keyring` package is an alternative to importing the key.
- `influxdb_repo_enabled: true` (default) keeps the repository available to routine `dnf update`. Set it false and pin `influxdb_version` when only this role should change the package: the pinned install still finds the version, because the role enables its repository for its own dnf tasks.
- `influxdb_version: ""` (default) installs the newest version the package source offers. Set it to an exact release (e.g. `2.7.12`) to pin: the role checks the version exists in the package source before changing anything, and fails with the available versions if it does not. The pin applies to the server only — `influxdb2-cli` versions independently of the server.
- `influxdb_extra_packages: []` installs additional OS packages from the host's enabled repositories.

## Configuration

The role renders two files:

- **`/etc/influxdb/config.toml`** — the server configuration, in the package's own format and location. Its `%post` script seeds the file with the bolt/engine paths on first install — or writes `config.toml.defaults` beside it when the file already exists, a vendor reference the role leaves alone — and points `influxd` at it through `INFLUXD_CONFIG_PATH`; the role takes ownership and renders the keys from `influxdb_http_bind_address`, `influxdb_log_level`, the TLS settings, `influxdb_bolt_path` and `influxdb_engine_path`, plus whatever `influxdb_config_extra` adds. Every key and its default: `influxd print-config` (deprecated — the vendor's replacement, `influx server-config`, reads a running server's values). Extra keys override the role's own.
- **`/etc/default/influxdb2`** — the unit's EnvironmentFile. The role owns it: `INFLUXD_CONFIG_PATH` plus any `influxdb_environment_extra` entries. `INFLUXD_*` variables take precedence over the config file.

The service runs as the `influxdb` user (the package's own unit, `influxdb.service`), with data in `/var/lib/influxdb` (the unit's StateDirectory) and logs in `/var/log/influxdb`. One failure mode to know: the packaged start script waits forever (`TimeoutStartSec=0`) on the server's `/ready` endpoint, so a TLS key the `influxdb` user cannot read leaves the unit stuck "activating" instead of failing. Every certificate source below writes the key `0640 root:influxdb` for that reason.

`influxdb_config_extra` is for the keys the role doesn't surface — flat scalars as `influxd print-config` shows them:

```yaml
influxdb_config_extra:
  query-concurrency: 2048
  ui-disabled: true
  storage-wal-fsync-delay: 5s   # durations are quoted strings in TOML
```

## TLS

`influxdb_tls_source` picks where certificates come from: `selfsigned` (the default), `provided` or `letsencrypt`.

Whichever you pick, the server uses `influxdb_tls_cert_path` and `influxdb_tls_key_path` (`/etc/pki/influxdb/server.crt` and `server.key`), so clients can rely on those paths. The key is `0640 root:influxdb` — the unit runs as the `influxdb` user.

Tasks that shell out to `influxd` are skipped in `--check` mode until the packages exist. The `community.crypto` certificate generation and validation cannot run in `--check` mode on a host that has never been provisioned either: `python3-cryptography` is only installed by the install step, so a first run there must run without `--check` once before a dry run covers the TLS paths.

### Self-signed

```yaml
# A private CA plus a server certificate, RSA 3072 / SHA-256. SANs cover the
# FQDN, the short hostname, localhost, 127.0.0.1 and the host's own address —
# clients dial the server by address.
influxdb_tls_source: selfsigned
```

Files go to `/etc/pki/influxdb` (`server.crt`, `ca.crt` mode 0644, `server.key` and `ca.key` mode 0600). Clients need to trust `ca.crt`. The server certificate is reissued inside its renewal window (`influxdb_tls_selfsigned_renew_days`) or when a desired SAN is missing — a changed address, for instance.

### Supplied certificates

```yaml
influxdb_tls_source: provided
ssl_certificates:
  - name: "{{ ansible_facts['fqdn'] }}"
    certificate:
      content: |
        -----BEGIN CERTIFICATE-----
        ...
        -----END CERTIFICATE-----
    key:
      content: !vault |
        $ANSIBLE_VAULT;1.1;AES256
        ...
```

`name` is also the file name: each entry becomes `/etc/pki/influxdb/<name>.crt` (mode 0644) and `<name>.key` (mode 0640 root:influxdb). Put any intermediate certificates in `certificate.content`, after the server certificate. The server uses `influxdb_tls_default_certificate`, then the entry named after the host's FQDN, then the first entry; the stable `influxdb_tls_*_path` names are links to that entry.

Encrypt each key with Ansible Vault. This prints the `content: !vault |` block to paste under `key:`:

```bash
ansible-vault encrypt_string --vault-password-file ~/.vault-pass --stdin-name content < server.key
```

A vault-encrypted vars file works too, with `content: "{{ vault_influxdb_key }}"`. Either way, the role keeps keys out of its output, including with `-vvv` and `--diff`.

Before it writes anything, the role checks every entry: the certificate and key are valid PEM, the key has no passphrase (influxd can't prompt for one), the key belongs to the certificate, and the certificate hasn't expired. If an entry fails, the run stops with the existing files and the running server untouched.

Removing an entry doesn't delete its files.

### Let's Encrypt

```yaml
influxdb_tls_source: letsencrypt
influxdb_letsencrypt_terms_agreed: true   # accepts the CA's subscriber agreement
influxdb_letsencrypt_email: netops@example.com
```

certbot gets the certificate with the **standalone** challenge — InfluxDB serves no webroot, so certbot binds port 80 itself on the running host (the role opens it in firewalld). `certbot-renew.timer` renews it, and a deploy hook re-copies the renewed files into the role's TLS directory with the right permissions and restarts the server. RSA 3072 is the default; for ECDSA, set `influxdb_letsencrypt_key_type: ecdsa`.

- **Every name needs public DNS, and port 80 must be reachable from the internet.** Internal-only hosts can't pass the challenge, so use `provided` for those. Wildcards aren't possible with this challenge.
- **The first run starts on a self-signed certificate.** The server needs a certificate to start and has to be running to get one. Once it is up, the role requests the real certificate and switches to it. If the request fails, the run fails and the server stays up on the self-signed certificate.
- **Try it on staging first.** Let's Encrypt has rate limits, so set `influxdb_letsencrypt_server: https://acme-staging-v02.api.letsencrypt.org/directory` while testing. Staging certificates aren't trusted by clients.
- **The deploy hook pins the paths from the run that issued it.** Certbot saves the hook with the certificate, baking in the current `influxdb_tls_cert_path` and `influxdb_tls_key_path`. Change those and let a renewal fire before the next role run, and the renewed certificate lands on the old paths; the next role run re-saves the hook with the current ones.

Extra arguments for `certbot certonly` go in `influxdb_letsencrypt_extra_args`.

### Changing source

Change `influxdb_tls_source` and re-run. The files at `influxdb_tls_cert_path` and `influxdb_tls_key_path` are replaced (links for `provided`, copies for `letsencrypt`, real files for `selfsigned`). Supplied files and Let's Encrypt files stay on disk, so you can switch back, and so does the self-signed `ca.key`; delete them yourself if you no longer want them on the host.

## First-run setup

`influxdb_setup: true` (the default) runs `influx setup` once, when the database is empty — the server's own `GET /api/v2/setup` endpoint answers `{"allowed": true}` until onboarding happens, so re-runs skip it. It creates the organization (`influxdb_setup_org`), bucket (`influxdb_setup_bucket`), the admin user (`influxdb_setup_username` / `influxdb_setup_password`) and an auth token (`influxdb_setup_token`; generated and stored in the CLI profile when empty). The CLI profile lands where `influxdb_setup_configs_path` says — the CLI default (`~/.influxdbv2/configs` for root under become) otherwise — and `influxdb_setup_config_name` names the profile entry when other profiles exist.

The setup call needs the `influx` CLI, so the role installs the `influxdb2-cli` package while `influxdb_setup` is true (it is not a dependency of the server package). TLS verification is skipped for the call (`influxdb_setup_skip_verify: true`): the self-signed and provided CAs are not in the system trust.

The token reaches the CLI through `INFLUX_TOKEN` in the task environment. The password has no environment variable, so it rides on the command line and is briefly visible in `/proc/<pid>/cmdline` to every user on the host while setup runs — `no_log` keeps it out of Ansible's output, not out of `ps`. On a multi-user host you care about, run `influx setup` by hand once and the role skips it (the endpoint then answers `{"allowed": false}`).

## SELinux

influxd ships no SELinux policy and runs unconfined, so the default paths need no labeling. The role still relabels `/etc/pki/influxdb` (and `/etc/letsencrypt` after certbot runs, whose directories land under `etc_t`), and adds file contexts from `influxdb_selinux_fcontexts` for relocated directories:

```yaml
influxdb_selinux_fcontexts:
  - target: /srv/influxdb(/.*)?
    setype: var_lib_t
```

fapolicyd needs no attention: influxd is an RPM binary, and its configuration and data reads pass the default rules.

## Variables

See [`defaults/main.yml`](defaults/main.yml) for every variable with comments. The same interface is machine-readable and type-checked at run time: `ansible-doc -t role ansible-role-influxdb` renders it, and a malformed value fails with an early type error before any task runs.

Tags: `influxdb`, `influxdb_assert`, `influxdb_repo`, `influxdb_install`, `influxdb_tls`, `influxdb_letsencrypt`, `influxdb_config`, `influxdb_setup`, `influxdb_selinux`, `influxdb_firewall`, `influxdb_service`.

## Testing

Tests run on the Proxmox test lab: two real KVM VMs cloned from the lab fleet onto its
isolated labnet network, `influxdb-default-el9` and `influxdb-default-el10` — the role's EL
matrix, with SELinux enforcing, the paths containers never could.
[`prepare.yml`](molecule/default/prepare.yml) gets the VMs onto the labnet resolver (and
installs Python 3.11 if a box runs EL8). The sequence is destroy → syntax → create → prepare →
converge → idempotence → check → verify → destroy. Converge installs the server with
self-signed TLS and first-run onboarding; `verify.yml` asserts the rendered configuration
(including the `influxdb_config_extra` merge and the environment file), the certificate
files and their ownership, `/health` verified against the role's CA by hostname and by
address, the TLS 1.2 floor, the onboarding artifacts (organization, bucket, CLI profile,
`/api/v2/setup` closed), firewalld's rules, and SELinux enforcing.

```bash
molecule test                                   # EL9 + EL10
LAB_TEMPLATE_EL9=template-alma8 molecule test   # fail fast on the platform assert
```

The `provided` scenario runs the same pair with `influxdb_tls_source: provided` and a
throwaway certificate fixture: `molecule test -s provided`. The fixture's CA signs
nothing real, so its keys — and that CA — are committed in plain text on purpose and
the scenario needs no vault password; that covers `tasks/tls_provided.yml` (key pairing,
0640 key files, default-certificate links), the served certificate's fingerprint, and
the role's refusals: a path-traversal certificate name and a mismatched key/certificate pair.

Tests run on the lab's molecule control machine: `molecule`, `molecule-proxmox` and the
role's collections are preinstalled there, and the driver's connection secrets and SSH key
live only in its own config files. Nothing lab-specific is in this repo beyond the fleet
template names, the inline `${LAB_NODE:-galactica}` and `${LAB_STORAGE:-galactica-fast}`
fallback defaults, and the default VMID bands (9313–9314 for `default`, 9315–9316 for
`provided`); hosts, tokens and subnets never leave the control machine. The Test Lab
project's `molecule-labnet/` directory documents
the lab itself. For several runs of this repo at once, use the lab's `mlab` wrapper, which
claims a free VMID band per run:

```bash
/root/labnet/mlab test -s default               # parallel-safe run on the control machine
/root/labnet/mlab test -s provided
```

Lint with `yamllint .` and `ansible-lint` (configured by [`.yamllint`](.yamllint) and
[`.ansible-lint`](.ansible-lint)). There is no CI; run the lint and Molecule from the
control machine.

Not covered by the scenarios: the Let's Encrypt path (the standalone challenge needs
public DNS and inbound port 80, which the lab VLAN has neither — exercise it manually
with `influxdb_letsencrypt_server` pointed at the staging directory), EL8 (the
InfluxData repository has no rhel/8 tree; the platform assert rejects it), and the
`influxdb_version` pin against a mirrored repository.

## License

MIT
