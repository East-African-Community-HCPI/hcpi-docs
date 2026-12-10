# Updating a Country Deployment

Each country runs its own HCPI deployment off its own branch — Uganda on `ug_18`, Kenya on `ke_18`, Tanzania on `tz_18`, Zanzibar on `zar_18` (see [Country Variants](../understanding-the-codebase/country-variants.md) for the full map). "Updating" a deployment means pulling the latest commits for **that country's branch** from the canonical EAC repo, **updating the modules** so the database picks up the changes, and restarting the service so the new code loads.

There are two ways: [one command](#the-short-way-one-command) that does it all (recommended on servers), or [the same steps by hand](#the-long-way-step-by-step).

## The short way: one command

The command is a file in the HCPI code, `scripts/hcpi`. There is nothing to install:

```bash
sudo /opt/hcpi/custom/HCPI/scripts/hcpi check     # what an update would bring; changes nothing
sudo /opt/hcpi/custom/HCPI/scripts/hcpi update    # asks once, then does everything
```

Change `/opt/hcpi/custom/HCPI` if the code is in another folder. If the file is not there yet, do [the first update](#the-first-update-on-a-server) once.

The EAC Secretariat server (`secretariat` branch, Odoo 19) works the same way. The command is already installed there, so `sudo hcpi update` is enough.

`update` does this, in order:

1. Shows what is new and which modules will be updated, and asks before going on.
2. Stops HCPI, then backs up the database and the filestore.
3. Gets the new code of the branch the server already uses.
4. Updates the modules that changed.
5. Starts HCPI and checks that the login page answers.

It ends with the version, the modules updated, the time offline and the backup file. Run it when nobody is entering data.

**If the module update fails, it puts the old code and the database back by itself** and starts HCPI again. If it cannot, it prints the commands to do it by hand. If the update worked but the login page does not answer, it does not go back: it tells you which log to read.

It refuses to start while indices or background jobs are running, or if somebody changed code files on the server.

### Starting, stopping and checking HCPI

The same command looks after HCPI between updates:

| Command | What it does |
|---|---|
| `sudo hcpi status` | Whether the service runs and the login page answers, the branch and version, whether the database was updated to this code, where the log is, free disk |
| `sudo hcpi start` | Starts HCPI and waits until the login page answers |
| `sudo hcpi stop` | Stops HCPI. Nobody can log in until it is started again |
| `sudo hcpi restart` | Stops and starts, for example after a change to the configuration file |
| `sudo hcpi logs` | Shows the Odoo log as it is written. Ctrl+C to leave |
| `sudo hcpi service` | Makes HCPI a systemd service, once, on a server where it was started by hand ([below](#the-first-update-on-a-server)) |

Without the [shorter name](#the-first-update-on-a-server), type the full path: `sudo /opt/hcpi/custom/HCPI/scripts/hcpi status`. They all take `--service NAME` when the service is not called `hcpi`.

If `status` says **"the code is now … Run: sudo hcpi update"**, somebody pulled code without updating the modules. Run `update` before users notice missing fields or screens.

### The first update on a server

A server whose code is older than 8 December 2026 does not have the file yet. Take it from GitHub and run it once. This first update also brings the file into the code folder.

The server must be able to read the EAC repo on GitHub ([Step 1](#step-1-ssh-access-to-github-from-wsl-first-time-only) and [Step 2](#step-2-add-the-eac-remote-first-time-only), set up for the Linux user that runs HCPI). Replace `BRANCH` with `ug_18`, `ke_18`, `tz_18` or `zar_18`, and change the folder and the user `hcpi` if yours are different:

```bash
cd /opt/hcpi/custom/HCPI
sudo -u hcpi git fetch eac BRANCH
sudo -u hcpi git show FETCH_HEAD:scripts/hcpi > /tmp/hcpi
sudo bash /tmp/hcpi update --modules all
```

The same file can also be downloaded from this site, which is handy when you want the command before git works on the server:

```bash
curl -fsSL -o /tmp/hcpi https://east-african-community-hcpi.github.io/hcpi-docs/scripts/hcpi
curl -fsSL https://east-african-community-hcpi.github.io/hcpi-docs/scripts/hcpi.sha256 | (cd /tmp && sha256sum -c -)
sudo bash /tmp/hcpi check
```

`sha256sum` must print `hcpi: OK`. The update itself still gets the new code from the EAC repo with git, so the server needs read access to it either way.

??? note "Server behind a firewall that blocks port 22"
    The HCPI repo is private, so the server needs a key or a token to read it. A read-only **deploy key** is the simplest. When the firewall lets out HTTPS (443) but not SSH (22), GitHub also answers SSH on port 443. As the user that runs HCPI:

    ```bash
    ssh-keygen -t ed25519 -f ~/.ssh/hcpi_deploy -N "" -C "hcpi deploy key"
    cat ~/.ssh/hcpi_deploy.pub     # add on GitHub: repo Settings > Deploy keys, read-only
    cat >> ~/.ssh/config <<'EOF'
    Host github.com
      HostName ssh.github.com
      Port 443
      User git
      IdentityFile ~/.ssh/hcpi_deploy
      IdentitiesOnly yes
    EOF
    ssh -T git@github.com          # "Hi East-African-Community-HCPI/HCPI! You've successfully authenticated..."
    ```

    The `eac` remote stays `git@github.com:East-African-Community-HCPI/HCPI.git`.

    If the firewall decrypts HTTPS (TLS inspection), `curl` and `git` fail with a certificate error. Ask for the server, or GitHub, to be left out of the inspection rather than turning certificate checks off.

!!! warning "Why all modules the first time"
    The command remembers the version the database was last updated to, and works out from there which modules changed. The first time it has nothing to compare with, so it assumes the database matches the code on the server. If somebody ran `git pull` before without updating the modules, those changes would be missed. After the first time, leave out `--modules all`.

??? note "It stops with `no systemd service 'hcpi'`: HCPI is not a service yet"
    The command reads the user, configuration and database from the systemd service `hcpi`. On a server where HCPI was started by hand (with `nohup`, `screen` or `tmux`) there is none, so it stops before doing anything.

    First check whether a service exists under another name:

    ```bash
    systemctl list-units --type=service --all | grep -iE 'hcpi|odoo|cpi'
    ```

    If one is listed, say `cpi18.service`, add `--service cpi18` to every command. If none is listed, create the service once:

    ```bash
    sudo bash /tmp/hcpi service
    ```

    Use the file downloaded from this site (above) for this: the copy in the code folder only has `service` after the first update. The command:

    - finds the configuration of the HCPI that runs now, or the only one in `/opt/hcpi/conf`. With several (one per country), choose one: `--conf /opt/hcpi/conf/ug.conf`. For a second one, also give it a name of its own: `--service hcpi-ke`
    - runs Odoo as the user that runs it now, or as the owner of the configuration (`--user NAME` to choose). Never as root.
    - writes `/etc/systemd/system/hcpi.service`, so HCPI also starts by itself when the server starts
    - asks before stopping the HCPI that was started by hand, then starts the service and checks that the login page answers. Users are logged out for a few seconds.

    If the service is already there, it shows it and changes nothing. After that, `sudo bash /tmp/hcpi update` works as described above.

    ??? note "The same by hand"
        Find the command that runs HCPI now: `ps -eo user,args | grep [o]doo-bin`. It shows the user, the python, `odoo-bin` and the configuration after `-c`. Put them in the file below (here: user `hcpi`, the code in `/opt/hcpi`):

        ```bash
        sudo tee /etc/systemd/system/hcpi.service >/dev/null <<'EOF'
        [Unit]
        Description=HCPI
        After=network.target postgresql.service

        [Service]
        Type=simple
        User=hcpi
        Group=hcpi
        WorkingDirectory=/opt/hcpi
        Environment="PATH=/opt/hcpi/venv/bin:/usr/local/bin:/usr/bin:/bin"
        ExecStart=/opt/hcpi/venv/bin/python3 /opt/hcpi/odoo/odoo-bin -c /opt/hcpi/conf/hcpi.conf
        Restart=on-failure
        RestartSec=10

        [Install]
        WantedBy=multi-user.target
        EOF
        sudo systemctl daemon-reload
        sudo systemctl enable hcpi
        ```

        Stop the HCPI that runs by hand (`sudo kill PID`, the number from `ps -eo pid,args | grep [o]doo-bin`), then `sudo systemctl start hcpi` and `systemctl status hcpi`.

??? note "Optional: a shorter name"
    To type `sudo hcpi update` from anywhere, run this once:

    ```bash
    sudo /opt/hcpi/custom/HCPI/scripts/hcpi install
    ```

    It puts a copy in `/usr/local/bin` that only root can change. That is also the safer choice on a server where other people can use the `hcpi` account, because the file in the code folder can be changed from that account and you run it with `sudo`.

### Options

| Option | What it does |
|---|---|
| `--modules all` | Updates every installed module, not only the ones that changed |
| `--modules a,b` | Updates only the modules you name |
| `--service NAME` | For servers where the systemd service is not called `hcpi`, such as `odoo` or `cpi18` ([how to find the name](#step-8-restart)) |
| `--no-pull` | Uses the code already on the server. For when somebody has already run `git pull` |
| `--no-filestore` | Backs up the database but not the attachments. Faster |
| `-y` | Does not ask before starting |

`scripts/hcpi --help` lists the rest.

!!! tip "Keep an eye on the disk"
    Each update leaves a full backup in the `backups` folder of the deployment (`/opt/hcpi/backups`). Nothing is deleted automatically and free space is not checked first, so look with `df -h` before an update and move old backups elsewhere.

??? note "It says…"
    - **`no systemd service 'hcpi'`**: the service has another name (use `--service NAME`), or HCPI is not a service yet. See [HCPI is not a service yet](#the-first-update-on-a-server) above.
    - **`could not fetch`**: the server cannot read the EAC repo. See [Step 1](#step-1-ssh-access-to-github-from-wsl-first-time-only).
    - **`files were changed on this server`**: somebody edited the code on the server. See the warning in [Step 3](#step-3-check-the-current-branch).
    - **`computations or jobs are running`**: wait for them to finish, then run it again.
    - **`This command has a newer version`**: only if you installed the shorter name. Run the `install` line it shows.

## The long way: step by step

The rest of this page does the same by hand: for local machines, for servers that do not run HCPI as a service, or when you want to check each step.

!!! warning "`git pull` alone is not enough"
    The pull only changes the files on disk. New fields, screens, menus, access rights and reports live in the database, and they only appear after the modules are updated. **After every pull, do [Step 7](#step-7-update-the-modules).**

Every command below uses two shell variables — the deployment folder and its config file — so the same commands work whether your install lives in `/opt/hcpi`, `/opt/cpi18`, or anywhere else.

!!! info "Set `$INSTALL` and `$CONF` at the top of your session"
    Before running any of the steps below, set these two variables. They persist for the rest of the shell session and every later command picks them up:

    ```bash
    INSTALL=/opt/hcpi               # the deployment root
    CONF=$INSTALL/conf/hcpi.conf    # the config file Odoo runs with
    ```

    Edit both lines if your install lives elsewhere (e.g. `INSTALL=/opt/cpi18` and `CONF=$INSTALL/conf/cpi18.conf`). Not sure? `ps auxf | grep odoo-bin` shows the running process's `-c` argument — the file path right after `-c` is `$CONF`, and the folder above `odoo/` is `$INSTALL`.

!!! info "One branch per deployment"
    A deployment's database is built against its branch's code. Always pull the **same branch** the deployment already runs — never switch a live deployment to a different country's branch, or the installed modules won't match the database.

## Step 1: SSH access to GitHub from WSL (first time only)

Most teams run these updates from WSL, and the single most common reason `git fetch` / `git pull` fails is that this WSL instance has no SSH key registered with the GitHub account that can read the EAC repo. **If you see `Permission denied (publickey)`, this is the step that fixes it.**

Quick check — if this prints your GitHub username, you can skip the rest of this step:

```bash
ssh -T git@github.com
# Hi <your-username>! You've successfully authenticated, ...
```

Otherwise, run the following **inside the WSL shell** (not in PowerShell or Git Bash on the Windows side):

```bash
# 1. Generate a key (press Enter through all prompts to accept the defaults)
ssh-keygen -t ed25519 -C "your-email@example.com"

# 2. Print the public key — copy the whole line that starts with ssh-ed25519
cat ~/.ssh/id_ed25519.pub
```

Open <https://github.com/settings/keys> → **New SSH key**, paste the public key, give it a descriptive title (e.g. *"WSL on KE server"*), and save.

Test the connection again:

```bash
ssh -T git@github.com
```

You should now see the `Hi <your-username>!` line. If you do, move on to Step 2.

!!! warning "WSL gotchas that cause `Permission denied`"
    - **WSL has its own `~/.ssh/`** — completely separate from `%USERPROFILE%\.ssh\` on the Windows side. A key that works in Git Bash will not be picked up here. Generate the key inside WSL.
    - **Don't put the key under `/mnt/c/...`.** NTFS permissions don't translate to POSIX, and `ssh` will refuse a private key whose file mode isn't `600`. Keep it in the WSL home directory (`~/.ssh/id_ed25519`).
    - **Every WSL distro / instance needs its own key.** A fresh `wsl --install` starts with no keys at all.
    - **Agent not running?** If a later `git push` says `Could not open a connection to your authentication agent`, start one and add the key:
      ```bash
      eval "$(ssh-agent -s)"
      ssh-add ~/.ssh/id_ed25519
      ```

??? note "Authenticated but still denied — `Permission to East-African-Community-HCPI/HCPI.git denied`"
    `ssh -T` worked but `git push` fails with the message above. That means GitHub recognises your key but your account hasn't been granted write access to the EAC organisation. Request access from [mkakinyi@eachq.org](mailto:mkakinyi@eachq.org).

For HTTPS-with-Personal-Access-Token (no SSH) and the non-WSL setup, see [Git Remotes (EAC)](../getting-started/git-remotes.md).

## Step 2: Add the `eac` remote (first time only)

If this machine has never pushed to or pulled from the EAC repo, add it as a remote. Skip this step if `git remote -v` already lists `eac` (or an `origin` pointing at `East-African-Community-HCPI/HCPI`).

```bash
cd $INSTALL/custom/HCPI
git remote add eac git@github.com:East-African-Community-HCPI/HCPI.git
git fetch eac
```

## Step 3: Check the current branch

Find out which branch this deployment runs on — every step below uses it. Capture it into `$BR` so you can paste the same commands without retyping the name:

```bash
BR=$(git branch --show-current)
echo "$BR"                     # e.g. ug_18
git status                     # should say "nothing to commit, working tree clean"
```

!!! warning "Uncommitted local changes?"
    If `git status` shows modified files, a previous edit was made directly on the server. Stash or commit it before pulling, or the pull will refuse to run:
    ```bash
    git stash --include-untracked         # set the changes aside
    ```
    To recover the changes and bring them back, run
     ```bash
    git stash pop        # bring them back, then resolve any conflicts
    ```

## Step 4: Point this branch at `eac` (first time only)

Now that you know the branch, set its upstream to `eac` so plain `git pull` and `git push` target the EAC repo without naming it every time. You only need this once per branch — skip it on subsequent updates.

```bash
git branch --set-upstream-to=eac/"$BR"
```

??? note "Optional: make `eac` the default for the whole repo"
    So new branches and pushes go to `eac` too:

    ```bash
    git config remote.pushDefault eac
    git config checkout.defaultRemote eac
    ```

## Step 5: Back up the database and filestore

Before pulling any code or applying any schema upgrades, take a snapshot of the live database and the Odoo filestore. If anything in the steps that follow misbehaves — a bad migration, a corrupted view, a module that won't load — this backup is what lets you revert in minutes instead of hours.

Run this as the Linux user that runs Odoo (often `hcpi` or `odoo`) — that user already has the right filesystem permissions on the filestore, and PostgreSQL's default local auth will accept it as the database owner without a password. If you are logged in as someone else, `sudo -iu hcpi` (or the right username) first.

### Discover the database and filestore paths

The same pattern as the export guide ([Find the filestore](../extraction/linux-export.md#find-the-filestore)) — read the conf, then derive the filestore from the run user's HOME via `getent` so the path is correct regardless of which user is currently logged in:

```bash
DB=$(grep      '^db_name' "$CONF" | awk -F'=' '{print $2}' | xargs)
DB_USER=$(grep '^db_user' "$CONF" | awk -F'=' '{print $2}' | xargs)

# By convention the Linux user that runs Odoo matches the db_user. If not, set RUN_USER manually.
RUN_USER=$DB_USER
RUN_USER_HOME=$(getent passwd "$RUN_USER" | cut -d: -f6)
FILESTORE_PARENT=$RUN_USER_HOME/.local/share/Odoo/filestore
FILESTORE=$FILESTORE_PARENT/$DB
```

Echo everything back so you can sanity-check that nothing is blank before you do anything destructive — a missing variable here will silently break the backup or, worse, write the dump to the wrong place:

```bash
cat <<EOF
INSTALL          = $INSTALL
CONF             = $CONF
DB               = $DB
DB_USER          = $DB_USER
RUN_USER         = $RUN_USER
RUN_USER_HOME    = $RUN_USER_HOME
FILESTORE_PARENT = $FILESTORE_PARENT
FILESTORE        = $FILESTORE
EOF
```

Every line should have a value to the right of `=`. If `DB`, `DB_USER`, or `RUN_USER_HOME` is empty, `$CONF` is probably wrong (re-check the path against `ps auxf | grep odoo-bin`) or the conf uses a different key name (e.g. `db_name` is commented out). Fix that before continuing.

Now confirm the filestore directory actually exists at the discovered path:

```bash
sudo ls "$FILESTORE" | head
```

You should see a bunch of two-character folders (`01`, `02`, `03`, …) plus a `checklist` file. That confirms the path is right.

??? note "Didn't find it there?"
    Same fallback ladder as the export guide:

    1. **Check the config for an explicit `data_dir`:**

        ```bash
        sudo grep -E '^\s*data_dir' "$CONF"
        ```

        If it prints something, override the discovered path with `<data_dir>/filestore`:

        ```bash
        FILESTORE_PARENT=<the data_dir>/filestore
        FILESTORE=$FILESTORE_PARENT/$DB
        ```

    2. **Search the filesystem:**

        ```bash
        sudo find / -type d -name filestore 2>/dev/null
        ```

        Several results are possible (old Odoo installs, multi-instance hosts). Pick the one that contains a subfolder matching your `$DB`, then set `FILESTORE_PARENT` to that and re-run the `sudo ls "$FILESTORE"` check.

    3. **Confirm the live process is using the conf you think it is:** `ps -ef | grep odoo-bin` and look at the `-c` argument. If it's a different conf, repeat Step 5 against that one.

### Take the backup

```bash
TS=$(date +%Y%m%d-%H%M%S)
BACKUP_DIR=$INSTALL/backups
mkdir -p "$BACKUP_DIR"

# 1. Database dump (custom format — compressed, supports pg_restore)
pg_dump -U "$DB_USER" -Fc "$DB" -f "$BACKUP_DIR/${DB}-${TS}.dump"

# 2. Filestore (attachments and binary fields). -C makes the tar store a clean
#    "$DB/" top-level entry, the same trick the export guide uses with zip.
tar -czf "$BACKUP_DIR/filestore-${DB}-${TS}.tar.gz" -C "$FILESTORE_PARENT" "$DB"

# 3. Record the current git commit so you can return to it
git -C "$INSTALL/custom/HCPI" rev-parse HEAD > "$BACKUP_DIR/git-head-${TS}.txt"

ls -lh "$BACKUP_DIR" | tail -5
```

The three files you should now see — `<db>-<ts>.dump`, `filestore-<db>-<ts>.tar.gz`, and `git-head-<ts>.txt` — together let you reconstruct the deployment exactly as it was right now.

??? note "If `pg_dump` asks for a password or refuses to connect"
    `pg_dump -U "$DB_USER"` relies on PostgreSQL's local `peer` or `trust` auth — the usual setup for HCPI — so it just works when you're logged in as the Odoo user. If your installation uses password auth, or you can't switch to the Odoo user, pick one of these fallbacks:

    **Pass the password from the conf:**

    ```bash
    DB_PASS=$(grep '^db_password' "$CONF" | awk -F'=' '{print $2}' | xargs)
    PGPASSWORD="$DB_PASS" pg_dump -U "$DB_USER" -Fc "$DB" -f "$BACKUP_DIR/${DB}-${TS}.dump"
    ```

    **Dump as the `postgres` superuser** (works regardless of how `db_user` is configured, but needs sudo and leaves a root-owned dump file that you may need to `chown` afterwards):

    ```bash
    sudo -u postgres pg_dump -Fc "$DB" -f "$BACKUP_DIR/${DB}-${TS}.dump"
    sudo chown "$USER:$USER" "$BACKUP_DIR/${DB}-${TS}.dump"
    ```

!!! tip "Keep backups outside the deployment folder"
    `$INSTALL/backups` is fine for a quick rollback, but for anything you care about long-term, copy these three files off the server (rsync to a backup host, push to object storage, etc.). A disk failure on the deployment server takes the in-tree backups with it.

??? warning "If something goes wrong — rolling back"
    Open this section **only if a later step fails** (the pull conflicts, the `-u` upgrade errors out, or the service refuses to boot after restart). The rollback is destructive — it replaces the current database with the snapshot you just took, so any data entered after the backup will be lost.

    **Stop the service first** so nothing writes while you restore:

    ```bash
    sudo systemctl stop hcpi
    ```

    **Revert the database** to the snapshot. The drop/recreate pattern is the most reliable — `pg_restore` against an existing database can leave orphaned objects. Run as the Odoo user (same as Step 5):

    ```bash
    DB=$(grep      '^db_name' "$CONF" | awk -F'=' '{print $2}' | xargs)
    DB_USER=$(grep '^db_user' "$CONF" | awk -F'=' '{print $2}' | xargs)
    TS=<the timestamp from Step 5>
    BACKUP_DIR=$INSTALL/backups

    dropdb     -U "$DB_USER" "$DB"
    createdb   -U "$DB_USER" -O "$DB_USER" "$DB"
    pg_restore -U "$DB_USER" -d "$DB" "$BACKUP_DIR/${DB}-${TS}.dump"
    ```

    If `db_user` lacks `CREATEDB` (rare on HCPI deployments but possible), or you hit auth errors, do the same three commands as the postgres superuser instead:

    ```bash
    sudo -u postgres dropdb   "$DB"
    sudo -u postgres createdb "$DB" -O "$DB_USER"
    sudo -u postgres pg_restore -d "$DB" "$BACKUP_DIR/${DB}-${TS}.dump"
    ```

    **Revert the filestore.** Re-derive `FILESTORE_PARENT` the same way Step 5 did (so it's correct even if you're now in a fresh session):

    ```bash
    RUN_USER=$DB_USER
    RUN_USER_HOME=$(getent passwd "$RUN_USER" | cut -d: -f6)
    FILESTORE_PARENT=$RUN_USER_HOME/.local/share/Odoo/filestore

    rm -rf "$FILESTORE_PARENT/$DB"
    tar -xzf "$BACKUP_DIR/filestore-${DB}-${TS}.tar.gz" -C "$FILESTORE_PARENT"
    ```

    If Step 5's "Didn't find it there?" fallback was used, set `FILESTORE_PARENT` to the same override value here.

    **Revert the code** to the commit you recorded:

    ```bash
    cd $INSTALL/custom/HCPI
    PREV=$(cat "$BACKUP_DIR/git-head-${TS}.txt")
    git reset --hard "$PREV"
    ```

    Alternatively, if you have not done anything else with git since the failed pull, `git reset --hard HEAD@{1}` jumps back to the pre-pull state using the reflog.

    **Bring the service back up** and confirm it boots cleanly:

    ```bash
    sudo systemctl start hcpi
    sudo systemctl status hcpi
    sudo journalctl -u hcpi -n 100      # check for CRITICAL / Failed to load lines
    ```

    Once you're stable, investigate the failure *before* attempting the update again — running the same broken pull a second time will produce the same result.

## Step 6: Pull the latest for that branch

If you `sudo -iu` switched users for the backup, your shell may not be inside the repo any more. `cd` back in before fetching:

```bash
cd "$INSTALL/custom/HCPI"
git fetch eac
git pull --ff-only eac "$BR"
```

`--ff-only` keeps the deployment's history a clean fast-forward — it refuses to create a surprise merge commit. If it fails, the working tree has diverged (see the warning above).

??? note "`git pull` reports conflicts or refuses to fast-forward"
    The deployment has commits that aren't on `eac` (someone edited on the server). Inspect what diverged with `git log --oneline eac/"$BR"..HEAD`, then either push those commits to a branch for review or stash them. Don't force the pull — you'd lose server-side work.

## Step 7: Update the modules

Do this after **every** pull. It makes Odoo re-read all the module files and write the new fields, screens, menus, access rights and reports into the database. There are two ways to do it, and you only need one:

| | Use it when |
|---|---|
| [Option A: one command](#option-a-one-command-updates-everything) (recommended) | You are already in the terminal after the pull. Updates every module in one go. |
| [Option B: from inside HCPI](#option-b-from-inside-hcpi-apps-screen) | You prefer to do it in the browser, as an administrator. |

Either way, do it when nobody is entering data, and make sure the Step 5 backup exists first.

### Option A: one command updates everything

**On a server (systemd)**, stop the service, update all modules, then start it again. Use an account that has `sudo`: if you switched to the Odoo user for the backup, type `exit` first, and set `INSTALL` and `CONF` again if they are empty.

```bash
SERVICE=hcpi                          # edit to match this deployment's unit name (see Step 8)
RUN_USER=$(grep '^db_user' "$CONF" | awk -F'=' '{print $2}' | xargs)

sudo systemctl stop "$SERVICE"
if sudo -u "$RUN_USER" "$INSTALL/venv/bin/python" "$INSTALL/odoo/odoo-bin" \
    -c "$CONF" -u all --stop-after-init --no-http --logfile=
then sudo systemctl start "$SERVICE"
else echo "UPDATE FAILED: see the messages above"
fi
```

The service only starts again if the update worked.

**On a local machine**, stop Odoo first (`Ctrl+C` in its terminal), then:

```bash
source "$INSTALL/venv/bin/activate"
python "$INSTALL/odoo/odoo-bin" -c "$CONF" -u all --stop-after-init --no-http --logfile=
echo "exit code: $?"                  # 0 means the update finished
```

| Part | What it does |
|---|---|
| `-u all` | Updates every installed module: the shared HCPI modules, the country modules and Odoo's own |
| `--stop-after-init` | Exits when the update is done instead of staying up as a server |
| `--no-http` | Does not open the web port during the update |
| `--logfile=` | Shows the progress in the terminal instead of the log file set in `$CONF` |

It can take several minutes. Let it finish, and do not close the terminal. A good run shows `Modules loaded.` and `Registry loaded` near the end. `WARNING` lines are normal, even long ones. If you see `CRITICAL`, `Failed to load registry`, `UPDATE FAILED`, or an exit code other than `0`, the update failed: do not carry on, and use the rollback section in [Step 5](#step-5-back-up-the-database-and-filestore).

??? note "Faster: update only the HCPI modules, or only the ones that changed"
    `-u all` also updates Odoo's own modules, which a pull of the HCPI repo does not change. To update only the modules in the HCPI repo, build the list from the folder and use it in place of `all`:

    ```bash
    cd "$INSTALL/custom/HCPI"
    MODS=$(ls -d */__manifest__.py | xargs -n1 dirname | paste -sd,)
    echo "$MODS"                      # base_import_inherit,hcpi_brand,hcpi_coicop,...
    ```

    Then run the same command with `-u "$MODS"`. Modules in the list that are not installed are skipped.

    To see which modules the last pull touched:

    ```bash
    git diff --name-only HEAD@{1} HEAD | cut -d/ -f1 | sort -u
    ```

    You can name just those, separated by commas (`-u hcpi_index,hcpi_dashboard`). Odoo also updates the modules that depend on them. If in doubt, use `-u all`.

### Option B: from inside HCPI (Apps screen)

This does the same update from the browser. You need an administrator account (**Administration: Settings**).

1. **Restart HCPI first** ([Step 8](#step-8-restart)), so it is running the code you just pulled. Without the restart, the update runs with the old code.
2. Log in and open **Apps** from the main menu.
3. In the search box, remove the **Apps** filter by clicking its **×**. The HCPI modules stay hidden while it is on.
4. Click the arrow at the right end of the search box and choose **Installed**.

    ![Apps screen with the Apps filter removed and the Installed filter chosen](img/update-apps-filter.png)

5. Switch to the **list** view (the icon with lines, top right).
6. Tick the box in the table header to select every module, then click **Upgrade** at the top.

    ![All installed modules selected in the list, with the Upgrade button at the top](img/update-apps-upgrade.png)

7. Wait. It can take several minutes, and the page reloads by itself when the update is done. Do not click **Upgrade** again or close the tab.

!!! warning "Only upgrade modules marked Installed"
    Do not click **Activate**: it installs extra Odoo apps that HCPI does not use. The blue **Upgrade** buttons on apps that are not installed only open Odoo's pricing page.

??? note "To update just one module"
    Search for its name (for example `HCPI DASHBOARD`) with the **Apps** filter removed, click the three dots on its card and choose **Upgrade**. Modules that depend on it are updated too.

??? note "The page shows an error or times out"
    - **HCPI does not open, or shows errors, after the restart.** The new code may need database changes that are not there yet. Use [Option A](#option-a-one-command-updates-everything), which does not need the site to be working.
    - **The browser times out during the update.** The update may still be running on the server. Check the log for `Modules loaded.` before trying again.

## Step 8: Restart

Restart so the running process picks up the new code. On a server with the update command, `sudo hcpi restart` does it and waits until the login page answers; `sudo hcpi status` shows the result. If you used Option A on a server, the service is already started with the new code: just check its status and the log. If you used Option B, you restarted before updating, so there is nothing more to do here.

**Local development** is the default below; production servers running under systemd are in the collapsed section.

```bash
source "$INSTALL/venv/bin/activate"
python "$INSTALL/odoo/odoo-bin" -c "$CONF"
```

Watch the log as it boots — `Registry loaded` with no `CRITICAL`/`Failed to load` lines means the update is live. Open the site and confirm.

??? note "On a production server (systemd)"
    A server deployment runs HCPI under a systemd unit (defined during [Linux installation](../installation/linux.md#running-as-a-service-recommended-for-production)), so you don't launch `odoo-bin` by hand — you restart the unit. **The unit name varies by deployment** — Uganda's is `hcpi`, others have shipped as `odoo`, `cpi18`, `eac-cpi`, etc. Set `SERVICE` once and reuse:

    ```bash
    SERVICE=hcpi                          # edit to match this deployment's unit name
    sudo systemctl restart "$SERVICE"
    sudo systemctl status  "$SERVICE"     # should show "active (running)"
    ```

    Never run the Step 7 update command while the service is up: two processes would be changing the same database. Stop the service first, as Option A shows.

    Follow the logs with `sudo journalctl -u "$SERVICE" -f` (or `tail -f` on the `logfile` set in the conf).

    ??? note "`Unit <name>.service could not be found` — how to discover the real name"
        If `systemctl status` reports the unit isn't loaded, the deployment was either registered under a different name or never set up as a systemd service at all. Find out which:

        **1. Ask the kernel which unit owns the running Odoo process** — the most reliable signal:

        ```bash
        PID=$(pgrep -fo "odoo-bin -c $CONF")
        cat /proc/$PID/cgroup
        ```

        A line like `0::/system.slice/<name>.service` is your unit — use that name. Anything under `user.slice/...` means the process was started by a login shell (nohup / screen / tmux), not systemd, and there is no unit to manage.

        **2. Grep unit files for this install's paths:**

        ```bash
        sudo grep -rEl "$INSTALL|$(basename "$CONF")" \
            /etc/systemd/system/ /lib/systemd/system/ 2>/dev/null
        ```

        The matching `.service` filename (minus the extension) is the unit name.

        **3. Sweep all registered units:**

        ```bash
        systemctl list-units      --type=service --all | grep -iE 'cpi|odoo|hcpi'
        systemctl list-unit-files --type=service       | grep -iE 'cpi|odoo|hcpi'
        ```

        **4. If none of the above match**, the install was started manually. Stop and restart it the same way:

        ```bash
        RUN_USER=$(grep '^db_user' "$CONF" | awk -F'=' '{print $2}' | xargs)
        sudo -u "$RUN_USER" kill "$PID"
        sudo -u "$RUN_USER" nohup "$INSTALL/venv/bin/python" "$INSTALL/odoo/odoo-bin" \
            -c "$CONF" >/dev/null 2>&1 &
        ```

        Once you know the real name, write it down — it should become a registered systemd unit so future updates don't go through this lookup. The [Linux installation guide's service section](../installation/linux.md#running-as-a-service-recommended-for-production) covers how to set one up.

## Quick reference

```bash
# Set once per session — edit if your install lives elsewhere
INSTALL=/opt/hcpi
CONF=$INSTALL/conf/hcpi.conf

# first time only: SSH key + remote + upstream
ssh -T git@github.com                            # must say "Hi <your-username>!" before continuing
# if not, generate a key inside WSL and add it at https://github.com/settings/keys
#   ssh-keygen -t ed25519 -C "your-email@example.com"
#   cat ~/.ssh/id_ed25519.pub

cd "$INSTALL/custom/HCPI"
git remote add eac git@github.com:East-African-Community-HCPI/HCPI.git
BR=$(git branch --show-current)                  # this deployment's branch, e.g. ug_18
git branch --set-upstream-to=eac/"$BR"

# every update from here on
BR=$(git branch --show-current)
git status                                       # must be clean

# back up before pulling (see Step 5 for full commands, filestore discovery, and fallbacks)
DB=$(grep      '^db_name' "$CONF" | awk -F'=' '{print $2}' | xargs)
DB_USER=$(grep '^db_user' "$CONF" | awk -F'=' '{print $2}' | xargs)
RUN_USER_HOME=$(getent passwd "$DB_USER" | cut -d: -f6)
FILESTORE_PARENT=$RUN_USER_HOME/.local/share/Odoo/filestore
TS=$(date +%Y%m%d-%H%M%S)
mkdir -p "$INSTALL/backups"
pg_dump -U "$DB_USER" -Fc "$DB" -f "$INSTALL/backups/${DB}-${TS}.dump"
tar -czf "$INSTALL/backups/filestore-${DB}-${TS}.tar.gz" -C "$FILESTORE_PARENT" "$DB"
git rev-parse HEAD > "$INSTALL/backups/git-head-${TS}.txt"

git fetch eac && git pull --ff-only eac "$BR"

# update ALL modules + restart (server)
SERVICE=hcpi                                     # see Step 8 for how to find your unit name
sudo systemctl stop "$SERVICE"
if sudo -u "$DB_USER" "$INSTALL/venv/bin/python" "$INSTALL/odoo/odoo-bin" \
    -c "$CONF" -u all --stop-after-init --no-http --logfile=
then sudo systemctl start "$SERVICE"
else echo "UPDATE FAILED: see the messages above"
fi
sudo systemctl status "$SERVICE"

# update ALL modules + restart (local: stop Odoo with Ctrl+C first)
# source "$INSTALL/venv/bin/activate"
# python "$INSTALL/odoo/odoo-bin" -c "$CONF" -u all --stop-after-init --no-http --logfile=
# python "$INSTALL/odoo/odoo-bin" -c "$CONF"
```

| If you want to… | See |
|---|---|
| Set up SSH keys / push access to EAC | [Git Remotes (EAC)](../getting-started/git-remotes.md) |
| Confirm which branch a country runs | [Country Variants](../understanding-the-codebase/country-variants.md) |
| Diagnose a failed restart | [Troubleshooting](../troubleshooting.md) |
