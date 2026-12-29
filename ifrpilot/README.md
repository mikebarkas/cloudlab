# ifrpilot Drupal

The private Drupal behind [ifrpilot.net](https://ifrpilot.net), on a homelab Linux server that also runs other services. The public site is static, so this server is only needed for editing content and building the site.

The app and its image are in the [ifrpilot](https://github.com/mikebarkas/ifrpilot) repo. This directory deploys that image with Ansible and rootless Podman.

```mermaid
flowchart LR
    client([Editor or site build]) -->|HTTPS| access["Cloudflare Access"]
    access --> tunnel

    subgraph server["Homelab server · rootless Podman"]
        tunnel["cloudflared"] -->|frontend network| drupal["Drupal :80"]
        drupal -->|backend network, internal| db[("MariaDB 11.8")]
    end
```

- **No published ports.** `cloudflared` connects out to Cloudflare, and Cloudflare Access checks every request before it reaches the tunnel.
- **Rootless.** The containers run as `ifrpilot`, a user without sudo or a password.
- **Quadlet instead of Compose.** Each container is a systemd service, so systemd starts it at boot and restarts it, with no Docker daemon.
- **Podman is checked, not installed.** Other services on the server use it too.
- **Cost:** $0 beyond power.

## Requirements

- Server: Debian 13 with Podman 5, and an SSH user with sudo.
- This computer: Ansible, and `ansible-galaxy collection install -r requirements.yml`.
- The Drupal image on Docker Hub, with its tag in `roles/ifrpilot/vars/ifrpilot.yml`.

## Deploy

```sh
cd ifrpilot/ansible
cp secrets.example.yml secrets.yml    # gitignored; fill it in
ansible-playbook ifrpilot.yml -e @secrets.yml --ask-become-pass
```

This starts MariaDB, Drupal and the backup timer, but not the tunnel. Then:

1. [Import the content](#import-the-content).
2. In Cloudflare, create the Access application for the hostname **first**: an Allow policy for the editor, and a Service Auth policy for the build's service token.
3. Create the tunnel, and route the hostname to `http://drupal:80`. Put its token in `secrets.yml`.
4. Set `tunnel_enabled: true` in `roles/ifrpilot/vars/ifrpilot.yml` and run the playbook again.
5. Check that a request without a login or token gets Access, not Drupal: `curl -I https://<hostname>/`

Setting `tunnel_enabled` back to `false` and running the playbook takes the site offline.

## Commands on the server

The containers belong to `ifrpilot`, so become that user first. The commands below assume this:

```sh
sudo -iu ifrpilot
export XDG_RUNTIME_DIR=/run/user/$(id -u)    # lets systemctl find the user's services
```

```sh
podman ps
systemctl --user status mariadb drupal cloudflared
journalctl --user -u drupal -f
podman exec drupal vendor/bin/dr config:status
```

## Import the content

This replaces the content on the server. On the computer with DDEV, in the ifrpilot repo:

```sh
ddev export-db --file=ifrpilot.sql.gz
COPYFILE_DISABLE=1 tar -C drupal/web/sites/default/files \
  --exclude ./css --exclude ./js --exclude ./php -czf uploads.tar.gz .
scp ifrpilot.sql.gz uploads.tar.gz <server>:
```

On the server, as the sudo user, hand the files over:

```sh
sudo install -o ifrpilot -g ifrpilot -m 600 -t /home/ifrpilot ifrpilot.sql.gz uploads.tar.gz
rm ifrpilot.sql.gz uploads.tar.gz
```

Then as `ifrpilot`, follow [Restore](#restore) with these two files, and finish with:

```sh
podman exec -it drupal vendor/bin/dr user:password <admin user> '<new password>'
rm ~/ifrpilot.sql.gz ~/uploads.tar.gz
```

Start the password command with a space to keep the password out of the shell history.

## Update

Publish a new image tag, change `drupal_image_tag`, and run the playbook. Then, as `ifrpilot`:

```sh
systemctl --user start ifrpilot-backup    # a backup from just before the update
podman exec drupal vendor/bin/dr updatedb
podman exec drupal vendor/bin/dr config:import --yes
podman exec drupal vendor/bin/dr cache:rebuild
```

The playbook also restarts containers when a secret changes. The exceptions are the two database passwords: MariaDB reads them only when its volume is empty, so change them in the database first.

## Back up

A systemd timer runs at 03:15 every night and writes the database and the uploads to `/home/ifrpilot/backups`. Backups older than 14 days are deleted, but only after a new one succeeds.

```sh
systemctl --user start ifrpilot-backup      # run one now
systemctl --user list-timers                # when the next one runs
journalctl --user -u ifrpilot-backup        # results
ls -lh ~/backups
```

**The backups are on the same disk as the data.** They cover a bad edit or update, not a lost disk or server. Copying them off the server is still to do.

## Restore

As `ifrpilot`, with the backup to restore:

```sh
db=~/backups/db-<timestamp>.sql.gz
uploads=~/backups/uploads-<timestamp>.tar.gz
```

To check a backup without touching the site, load it into a scratch database:

```sh
sql() { podman exec -i mariadb sh -c 'MYSQL_PWD="$MARIADB_ROOT_PASSWORD" exec mariadb --user=root "$@"' sh "$@"; }

sql -e 'CREATE DATABASE scratch'
gunzip -c "$db" | sql scratch
sql -e 'SELECT COUNT(*) FROM scratch.node; DROP DATABASE scratch'
```

To restore the site, with the same `sql` function:

```sh
systemctl --user stop drupal
sql -e 'DROP DATABASE ifrpilot; CREATE DATABASE ifrpilot'
gunzip -c "$db" | sql ifrpilot
gunzip -c "$uploads" | podman volume import ifrpilot-uploads -    # keeps files that are not in the backup
systemctl --user start drupal

podman exec drupal chown -R www-data:www-data web/sites/default/files
podman exec drupal vendor/bin/dr updatedb
podman exec drupal vendor/bin/dr config:import --yes
podman exec drupal vendor/bin/dr cache:rebuild
```
