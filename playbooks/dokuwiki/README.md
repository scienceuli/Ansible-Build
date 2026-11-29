# DokuWiki on lovelace

[DokuWiki](https://www.dokuwiki.org) from the official image
[`dokuwiki/dokuwiki`](https://github.com/dokuwiki/docker) (php:8.4-apache),
at `https://wiki.sam-projekte.net`. A single-container compose stack on the
docker host `lovelace` behind the nginx container (`nginx` + `certbot` roles,
`nginx_proxies` in `inventories/host_vars/lovelace/vars.yml`).

| | |
|---|---|
| inventory host | `lovelace_dokuwiki` (groups `dokuwiki`, `dokuwiki_docker_hosts`: `lovelace`) |
| `dokuwiki_name` = container = nginx `dest_hostname` | `dokuwiki` (port 8080, no host port) |
| directory | `/opt/docker/dokuwiki` (`docker-compose.yml`, `storage/`) |

No database: pages, media, users (`conf/users.auth.php`), ACLs, config and
installed plugins/templates all live in `storage/` (mounted at `/storage`).
The DokuWiki core is in the image, so an update is just a new image.

## Deploy

    uv run ansible-galaxy collection install -r playbooks/dokuwiki/requirements.yml
    uv run ansible-playbook -i inventories playbooks/dokuwiki/playbook.yml -l lovelace,lovelace_dokuwiki

## First run: web installer

Open **https://wiki.sam-projekte.net/install.php right after the first
deploy**. Until it has run, anyone can claim the wiki. Set the wiki
name, the superuser (admin account) and the ACL policy, e.g. "Closed wiki"
or "Public wiki" (read for all, edit for registered users), and turn self
registration on or off.

Afterwards, uncomment the `= /install.php` location of `wiki.sam-projekte.net`
in `host_vars/lovelace/vars.yml` and re-run with `-t nginx`. It returns
404 for the installer (DokuWiki recommends deleting it, but it is part of
the image).

## Update

`dokuwiki_image_tag: stable` is a moving tag. To pull the current release:

    uv run ansible-playbook -i inventories playbooks/dokuwiki/playbook.yml \
      -l lovelace,lovelace_dokuwiki -e dokuwiki_update=true

Or pin a dated tag (e.g. `2025-05-14b`) in `host_vars/lovelace_dokuwiki/vars.yml`.
Don't use DokuWiki's built-in upgrade plugin for the core; update plugins and
templates in the admin UI as usual (they live in `storage/`).

## Mail

The image has no mail server. For password resets and notifications, install
the [smtp plugin](https://www.dokuwiki.org/plugin:smtp) in the admin UI and
enter the SMTP account there (stored in `storage/conf/local.php`).

## Configuration

- `inventories/host_vars/lovelace_dokuwiki/vars.yml`: domain, network, image
  tag, PHP limits. No secrets, so there is no `vault.yml` (the admin
  account is created in the installer).
- `inventories/host_vars/lovelace/vars.yml`: nginx (`nginx_proxies`) and
  restic (`restic_backup_set`).

All role variables with defaults: `roles/dokuwiki/defaults/main.yml`.

## Backup & restore

restic, configured in `inventories/host_vars/lovelace/vars.yml`, applied with
`playbooks/setup.yml -t restic -l lovelace`. Nightly at 03:xx:
`/opt/docker/dokuwiki/storage` (tags `dokuwiki,files`).

    sudo restic-main snapshots --tag dokuwiki
    sudo restic-main restore latest --tag dokuwiki --target /tmp/restore
