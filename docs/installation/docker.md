# Docker (Mac, Windows or Linux)

This guide runs HCPI in two Docker containers, one for PostgreSQL 16 and one for Odoo 18. Nothing else is installed on your computer: no Python, no PostgreSQL, no Odoo source. It suits a **developer's or tester's machine**, on a Mac in particular, where a native Odoo install is fiddly.

For a country's live server, use the [Linux Server](linux.md) guide: the [update command](../next-steps/updating-deployments.md) (`sudo hcpi update`) expects that layout, not Docker.

```mermaid
flowchart LR
    B[Browser<br/>localhost:9201] --> O[odoo container<br/>Odoo 18]
    O --> D[db container<br/>PostgreSQL 16]
    C[Your HCPI clone<br/>./HCPI] -. mounted .-> O
    O --- FV[(odoo-data volume<br/>filestore)]
    D --- DV[(pgdata volume<br/>database)]
```

Your code stays in a normal folder on your computer. You edit it with your usual editor, and the Odoo container reads it from there.

## Step 1: Install Docker

| Your computer | Install |
|---|---|
| Mac | [Docker Desktop](https://www.docker.com/products/docker-desktop/) or [OrbStack](https://orbstack.dev/) (lighter, also free for personal use) |
| Windows | [Docker Desktop](https://www.docker.com/products/docker-desktop/) with the WSL 2 backend. Keep the project folder **inside WSL** (e.g. `~/hcpi-local` in Ubuntu), not on `C:\`: it is much faster |
| Linux | Docker Engine and the Compose plugin: `sudo apt install docker.io docker-compose-v2` on Ubuntu 24.04 |

Check it works:

```bash
docker --version
docker compose version
```

Give Docker at least **4 GB of memory** (Docker Desktop → Settings → Resources). A restored country database needs it while modules upgrade.

## Step 2: Create the project folder and get the code

```bash
mkdir -p ~/hcpi-local/{conf,data/dump}
cd ~/hcpi-local
git clone --branch ug_18 git@github.com:East-African-Community-HCPI/HCPI.git HCPI
```

Use your country's branch: `ug_18`, `ke_18`, `tz_18` or `zar_18`, or `18.0` for the shared core only. See [Country Variants](../understanding-the-codebase/country-variants.md) and [Git Remotes (EAC)](../getting-started/git-remotes.md); access to the private repo comes from [mkakinyi@eachq.org](mailto:mkakinyi@eachq.org).

At the end of this guide you will have:

```
~/hcpi-local/
├── Dockerfile
├── docker-compose.yml
├── conf/hcpi.conf
├── data/dump/          # database backups and filestore archives you restore from
└── HCPI/               # your clone of the HCPI repo
```

## Step 3: The Dockerfile

The official `odoo:18` image has everything except three Python packages HCPI needs. Save as `~/hcpi-local/Dockerfile`:

```dockerfile
FROM odoo:18
USER root
RUN pip3 install --no-cache-dir --break-system-packages numpy openupgradelib openpyxl
USER odoo
```

## Step 4: docker-compose.yml

Save as `~/hcpi-local/docker-compose.yml`:

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: hcpi
      POSTGRES_PASSWORD: hcpi_local
      POSTGRES_DB: hcpi
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./data/dump:/dump:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U hcpi -d hcpi"]
      interval: 5s
      retries: 20

  odoo:
    build: .
    depends_on:
      db: { condition: service_healthy }
    command: ["odoo", "-c", "/etc/odoo/hcpi.conf"]
    environment:
      HOST: db
      USER: hcpi
      PASSWORD: hcpi_local
    ports:
      - "9201:8069"
    volumes:
      - ./HCPI:/mnt/extra-addons:ro
      - ./conf/hcpi.conf:/etc/odoo/hcpi.conf:ro
      - odoo-data:/var/lib/odoo
      - ./data/dump:/dump:ro

volumes:
  pgdata:
  odoo-data:
```

What it does:

- **`db`**: PostgreSQL 16. The database lives in the `pgdata` volume, so it survives restarts and `docker compose down`.
- **`odoo`**: built from your Dockerfile. Inside the container Odoo listens on 8069; you open it on **9201**.
- **`./HCPI` is mounted read-only** at `/mnt/extra-addons`. You change code on your computer, never inside the container.
- **`odoo-data`** holds the filestore (attachments, images) and Odoo's session files.
- **`./data/dump`** is where you put backups to restore. Both containers can read it.

!!! warning "Local passwords only"
    `hcpi_local` is fine on your own computer because the database port is not published. Never reuse this file on a server that others can reach.

## Step 5: The configuration file

Save as `~/hcpi-local/conf/hcpi.conf`:

```ini
[options]
admin_passwd = change_me_local
db_host = db
db_port = 5432
db_user = hcpi
db_password = hcpi_local
db_name = hcpi
dbfilter = ^hcpi$
list_db = False
addons_path = /usr/lib/python3/dist-packages/odoo/addons,/mnt/extra-addons
data_dir = /var/lib/odoo
http_port = 8069
server_wide_modules = base,web,queue_job
without_demo = True
workers = 0
max_cron_threads = 1
limit_time_cpu = 999999
limit_time_real = 999999

[queue_job]
channels = root:3,root.hcpi_ea:1,root.hcpi_index:1
scheme = http
host = localhost
port = 8069
```

!!! info "Why these values"
    - `db_host = db` is the name of the database service in `docker-compose.yml`.
    - `[queue_job] port` **must equal `http_port`**, the port *inside* the container (8069), not 9201. If they differ, background jobs (computations, imports) are queued but never run.
    - `workers = 0` runs Odoo in one process, which is easiest for debugging.
    - `dbfilter = ^hcpi$` keeps Odoo on the one database even when you create a test copy next to it.

## Step 6: Build and start the database

```bash
cd ~/hcpi-local
docker compose build
docker compose up -d db
```

Now choose **A** (a copy of an existing system) or **B** (an empty system).

## Step 7A: Restore a copy of an existing system

You need two files from the source system:

| File | Where it comes from |
|---|---|
| The database, a PostgreSQL custom-format dump (`hcpi.dump`, or `hcpi-<date>.dump` from a server's `/opt/hcpi/backups`) | the [export guide](../extraction/linux-export.md), or the backups `sudo hcpi update` leaves on the server |
| The filestore, as `hcpi-filestore.zip` or `filestore-hcpi-<date>.tar.gz` | same |

Copy both into `~/hcpi-local/data/dump/`. They contain real prices and staff names: keep them off shared drives and out of every git repo.

**1. Restore the database.** Use your file name in place of `hcpi.dump`:

```bash
docker compose stop odoo
docker compose exec -T db dropdb -U hcpi --if-exists -f hcpi
docker compose exec -T db createdb -U hcpi hcpi
docker compose exec -T db pg_restore -U hcpi -d hcpi --no-owner --no-privileges -j 4 /dump/hcpi.dump
```

A few warnings at the end of `pg_restore` (about roles or extensions) are normal.

**2. Restore the filestore.** It goes to `/var/lib/odoo/filestore/hcpi` inside the `odoo-data` volume. Use your archive's name:

=== "tar.gz (server backup)"

    ```bash
    docker compose run --rm -T --no-deps --user root --entrypoint bash odoo -c '
      set -e; rm -rf /var/lib/odoo/filestore/hcpi /tmp/fs; mkdir -p /tmp/fs /var/lib/odoo/filestore
      tar -xzf /dump/filestore-hcpi-DATE.tar.gz -C /tmp/fs
      SRC=$(find /tmp/fs -type d -name hcpi | head -1); [ -z "$SRC" ] && SRC=/tmp/fs
      mv "$SRC" /var/lib/odoo/filestore/hcpi; chown -R odoo:odoo /var/lib/odoo
      du -sh /var/lib/odoo/filestore/hcpi'
    ```

=== "zip (export guide)"

    ```bash
    docker compose run --rm -T --no-deps --user root --entrypoint bash odoo -c '
      set -e; rm -rf /var/lib/odoo/filestore/hcpi /tmp/fs; mkdir -p /tmp/fs /var/lib/odoo/filestore
      python3 -m zipfile -e /dump/hcpi-filestore.zip /tmp/fs
      SRC=$(find /tmp/fs -type d -name hcpi | head -1); [ -z "$SRC" ] && SRC=/tmp/fs
      mv "$SRC" /var/lib/odoo/filestore/hcpi; chown -R odoo:odoo /var/lib/odoo
      du -sh /var/lib/odoo/filestore/hcpi'
    ```

The last line prints the filestore's size. Expect hundreds of MB for a country in use.

**3. Neutralise the copy.** This is not optional. It turns off outgoing email and scheduled jobs, so your copy does not email real users or push data to the EAC Secretariat hub:

```bash
docker compose run --rm -T --no-deps odoo odoo neutralize -c /etc/odoo/hcpi.conf -d hcpi
```

**4. Upgrade the modules to your code.** The dump matches the code that ran on the server. Your clone may be newer, so upgrade every module in it:

```bash
MODS=$(for d in HCPI/*/; do [ -f "$d/__manifest__.py" ] && basename "$d"; done | paste -sd, -)
docker compose run --rm -T odoo odoo -c /etc/odoo/hcpi.conf -d hcpi -u "$MODS" --stop-after-init
```

This takes a few minutes. It ends with `Registry loaded in ...s`. Look for `ERROR` lines above that.

**5. Start Odoo:**

```bash
docker compose up -d odoo
```

Sign in at <http://localhost:9201> with a user from the source system. Then open *Settings → EAC Secretariat* (if you see it) and check the frequency is **off**.

??? tip "Put it in a script"
    Save steps 1–5 as `restore.sh` in `~/hcpi-local`, taking the backup's date as an argument, so restoring a newer backup is one command. Run it only on your own computer: it deletes the local database first.

## Step 7B: Start with an empty system

```bash
docker compose run --rm -T odoo odoo -c /etc/odoo/hcpi.conf -d hcpi \
  -i hcpi_dashboard,hcpi_data_collection_mobile_app,kola_web_enterprise,ug_outlet,ug_base_import \
  --stop-after-init
docker compose up -d odoo
```

Replace `ug_outlet,ug_base_import` with your country's modules (the `ke_*`, `tz_*` or `zar_*` folders in your clone), or leave them out on `18.0`. The other modules HCPI needs come in as dependencies.

Sign in at <http://localhost:9201> as `admin` / `admin` and change that password straight away. An empty system has no COICOP, items, outlets or prices, so you cannot test the path to the CPI with it. For that, restore a copy (7A).

## Everyday commands

Run them from `~/hcpi-local`.

| To | Run |
|---|---|
| Start everything | `docker compose up -d` |
| Stop (keeps the data) | `docker compose stop` |
| Follow the log | `docker compose logs -f odoo` |
| Restart after a **Python** change | `docker compose restart odoo` |
| Upgrade a module after a change to fields, views, menus, access rights or data | see below |
| Odoo shell | `docker compose run --rm odoo odoo shell -c /etc/odoo/hcpi.conf -d hcpi --no-http` |
| psql | `docker compose exec db psql -U hcpi hcpi` |
| Status | `docker compose ps` |

**Upgrade a module.** Stop the running Odoo first, so two Odoos do not work on the same database:

```bash
docker compose stop odoo
docker compose run --rm -T odoo odoo -c /etc/odoo/hcpi.conf -d hcpi -u hcpi_data_collection --stop-after-init
docker compose up -d odoo
```

For several modules, separate them with commas: `-u hcpi_index,hcpi_dashboard`. See [Making Your First Edits](../first-edits/index.md) for when an upgrade is needed.

!!! danger "`docker compose down -v` deletes your data"
    `down` on its own removes the containers but keeps the database and filestore. **`-v` also removes the volumes**, which means the whole local database and filestore. Use it only when you mean to start again from a backup.

## After pulling new code

```bash
cd ~/hcpi-local/HCPI
OLD=$(git rev-parse HEAD)
git pull --ff-only
cd ..
MODS=$(git -C HCPI diff --name-only $OLD HEAD | cut -d/ -f1 | sort -u \
       | while read d; do [ -f "HCPI/$d/__manifest__.py" ] && echo "$d"; done | paste -sd, -)
echo "Upgrading: $MODS"
docker compose stop odoo
docker compose run --rm -T odoo odoo -c /etc/odoo/hcpi.conf -d hcpi -u "$MODS" --stop-after-init
docker compose up -d odoo
```

This upgrades only the modules whose files changed. Read the [Changelog](../changelog.md) to see what the new code does.

## Running the automated tests

Always run tests on a **copy** of the database:

```bash
docker compose stop odoo                                   # the copy needs no one connected to hcpi
docker compose exec -T db createdb -U hcpi -T hcpi hcpi_test
docker compose run --rm -T odoo odoo -c /etc/odoo/hcpi.conf -d hcpi_test --db-filter=hcpi_test \
  -u hcpi_data_collection,hcpi_index --test-enable --test-tags /hcpi_data_collection,/hcpi_index \
  --stop-after-init --log-level=test
docker compose exec -T db dropdb -U hcpi hcpi_test
docker compose up -d odoo
```

Look for `0 failed, 0 error(s)` near the end.

## Troubleshooting

??? note "Port 9201 is already in use"
    Another program (perhaps a native HCPI) uses it. Change the left-hand number in `docker-compose.yml`, e.g. `"9202:8069"`, then `docker compose up -d`. Leave the `[queue_job] port` at 8069.

??? note "`could not translate host name \"db\"` or connection refused"
    The database container is not running or not healthy yet. Run `docker compose up -d db`, wait for `docker compose ps` to show `healthy`, then start Odoo.

??? note "Module not found (`hcpi_...`, `queue_job`)"
    The clone is not at `~/hcpi-local/HCPI`, or it is on the wrong branch. Check with `docker compose run --rm --no-deps --entrypoint ls odoo /mnt/extra-addons`.

??? note "Images and attachments are missing after a restore"
    The filestore was not restored, or its folder is not named after the database. Check with `docker compose exec odoo ls /var/lib/odoo/filestore`, which should show `hcpi`. Then redo step 2 of 7A.

??? note "Computations or imports stay *Pending*"
    The queue_job runner is not reaching Odoo. `[queue_job] port` must be 8069 (the port inside the container) and `server_wide_modules` must include `queue_job`. Restart with `docker compose restart odoo`.

??? note "Missing icons"
    See *Fix Missing Icons* in the [Linux Server](linux.md#fix-missing-icons) guide, or upgrade `web` once: `-u web`.

??? note "Changes to Python code have no effect"
    Python is only read when Odoo starts: `docker compose restart odoo`. Changes to fields, views or data also need the module upgraded (above).
