# credfeto-audiobookshelf

Docker configuration for Audiobookshelf, and LibriSync Server, which downloads new Audible purchases into its library.

## Configuration

Settings can be overridden per host in a `.env` file next to `docker-compose.yml`.
Copy [.env.example](.env.example) to `.env` and uncomment the values to change.
The `.env` file is git-ignored and must never be committed.

### Scheduled updates

`./update` installs and enables `audiobookshelf-update.timer`, which runs `./update` as root through `audiobookshelf-update.service` once an hour, at a fixed minute with no random delay.
Nothing else updates the containers.

Each run:

1. Pulls the checkout (`git pull --ff-only`) and, when that brought new commits, re-runs the new `./update` once.
2. When run by hand, or when the pull brought new commits, sets up the host first: firewall rules (and a firewall reload), storage folders and docker volumes.
3. Pulls the images (`docker compose pull`) and runs `docker compose up -d --remove-orphans`, which recreates only the containers whose image or config changed, then removes dangling images (`docker image prune -f`).
   A run with nothing new recreates nothing.
4. When run by hand, or when the pull brought new commits, installs the [NAS backup](#nas-backup) units.
5. Exits non-zero on any failure, so a failed run shows in `systemctl --failed`.

A manual `./update` and the timer both hold `/run/audiobookshelf-update.lock`, so they never overlap: a manual run while the timer's run is active stops with an error, and a timer run while a manual one is active is skipped.
As root, `./update` runs git as the checkout's owner, so the scheduled pull leaves no root-owned files in the checkout.

| Variable        | Type   | Default                              | Description                                                                   |
| --------------- | ------ | ------------------------------------ | ----------------------------------------------------------------------------- |
| `UPDATE_MINUTE` | number | minute of `WATCHTOWER_SCHEDULE`, `0` | Minute past each hour (`0`-`59`) at which `audiobookshelf-update.timer` runs. |

When `UPDATE_MINUTE` is unset, the minute comes from the minute field of an old `WATCHTOWER_SCHEDULE` still in `.env` (`0 17 * * * *` or `17 * * * *` gives minute `17`), so a host keeps its old Watchtower slot without an `.env` edit; with neither set, the timer runs on the hour.
A schedule whose minute is not a single number stops `./update` before it changes anything: set `UPDATE_MINUTE` instead.
After changing `UPDATE_MINUTE`, run `./update` to apply it.

To update by hand and check the timer:

```sh
./update
systemctl list-timers audiobookshelf-update.timer
journalctl -u audiobookshelf-update.service --since -1d
```

## LibriSync Server

[LibriSync Server][librisync] (GPL-3.0) downloads new Audible purchases into the Audiobookshelf library, replacing Libation.
It runs as the `librisync` service, image `ghcr.io/promises/librisync-server`, pinned to a version.
The scheduled update only re-pulls the pinned tag: the project is young, so bump the tag in `docker-compose.yml` by PR.

| Setting                     | Value                                    | Why                                                                               |
| --------------------------- | ---------------------------------------- | --------------------------------------------------------------------------------- |
| Port                        | `8383`                                   | Reachable only from the reverse proxies (firewalld rules in `./update`).          |
| `/config`                   | `librisync_config` volume                | Secrets: see below.                                                               |
| `/audiobooks`               | `/data/bookshelf/audiobooks`             | The same folder Audiobookshelf mounts as `/audiobooks`.                           |
| `PUID` / `PGID`             | `0` / `0`                                | The existing library is `root:root` 755, so the service writes into it as root.   |
| `LIBRISYNC_TRUSTED_PROXIES` | `192.168.140.250,192.168.140.251`        | Only the proxies may set `X-Forwarded-*` headers.                                 |
| `LIBRISYNC_APPLICATION_URL` | `https://librisync.markridgwell.com`     | The public URL used in links; overrides Settings, General, External URL.          |
| `TZ`                        | `Europe/London`                          | Used for the back-fill time window.                                               |

Running as root avoids changing the ownership of the existing library.
The alternative is to give the library to a dedicated uid and set `PUID`/`PGID` to it; that means a recursive `chown` of the whole library first.

### `/config` is secret and root-only

`/config` holds the Audible device registration and the store tokens, LibriSync's own API key and the Audiobookshelf API key given to it.
These are secrets.

- `./update` creates it at `/data/librisync/config`, owned by `root:root` with mode `0700`, outside `/data/bookshelf`, and binds it to the external `librisync_config` volume.
- The [NAS backup](#nas-backup) copies it, root-only, to a NAS share that only the backup user can read; nothing in this repository prints its contents.
  Its databases are copied through SQLite's backup API, never as live files.
- No secret is set in `docker-compose.yml`, `.env` or the environment: the Audible sign-in happens in the web UI.

### First start

1. `./update` creates the folder, volume and firewall rules and starts the container.
2. On first start the server prints a one-time setup code to its log, until the admin user exists.
   Read it with `docker logs librisync`, open the UI and create the admin user straight away.
   The code also goes to the host's log shipping (journal), so claim the server promptly.
3. Do the following in the UI **before adding the Audible account**.

#### Settings, Back-fill: OFF

Turn **Settings, Back-fill, "Back-fill the existing library"** OFF and save, before adding the account.

The existing library (about 406 GB) came from Libation, and LibriSync cannot recognise it.
Back-fill would download every book again into a second layout, and that would not fit on the disk.
A new account copies the global back-fill setting when it is added, and the first sync treats everything already owned as the existing library.
So with back-fill off, only purchases made after the account is added are downloaded.

After adding the account, check that **"Back-fill old library"** is also OFF on the account's card under **Accounts**.

#### Settings, Media: folder template and format

- **Output format**: M4B.
- **Folder for books in a series** and **Folder for standalone books**: the same template, matching Libation's layout.

Libation's default folder template is `<title short> [<id>]`, one folder per book with no author folder, and the file is `<title> [<id>].m4b`.
The matching LibriSync template, with the books under `audible/` in the library, is:

```text
audible/{title} [{asin}]
```

If the Libation books sit directly in the library folder instead, drop the `audible/` prefix: `{title} [{asin}]`.

**Check this against the existing `audible/` folders before the first download.**
It was written from Libation's documented default, not from the host's library, and Libation's template may have been changed.
Known differences from Libation's default:

- Libation's `<title short>` stops at the first colon; LibriSync's `{title}` keeps the whole title and turns a colon followed by a space into a spaced hyphen.
- LibriSync names the file `{title}.m4b`, without Libation's `[ASIN]` suffix. Audiobookshelf does not mind.

Available tokens: `{author}`, `{authors}`, `{title}`, `{subtitle}`, `{series}`, `{seriesSequence}`, `{year}`, `{narrator}`, `{asin}`, `{provider}`.
Literal text such as `audible/` and the brackets is allowed; each template must contain `{title}`.

#### Accounts: add Audible

**Accounts, Add account, Audible**, choose the country, then **Sign in with a code**.
The sign-in happens on Amazon's own code page, so no password reaches the server.

#### Connect: Audiobookshelf library scan

Add an **Audiobookshelf** notification so each imported book triggers a library scan:

- URL: `http://audiobookshelf:80/audiobookshelf` (the two services share the compose network; Audiobookshelf serves under `/audiobookshelf`), or the host port `13378`.
- API key: an Audiobookshelf API key, entered in the UI only.
- Library: pick the "Audible" library from the list.
- Path prefix: leave empty; both containers mount the library at `/audiobooks`.

### Updating LibriSync

Read the [LibriSync changelog][librisync-changelog], change the tag in `docker-compose.yml` by PR, then `./update` on the host.

## NAS backup

`audiobookshelf-nas-backup.timer` runs `backup/audiobookshelf-nas-backup` every 30 minutes.
It copies Audiobookshelf and LibriSync to the NAS (nas-02) whenever it is online, so the copy runs on Saturdays, when the NAS is powered on.
nas-02 replicates the share to nas-01 itself (Snapshot Replication), so only nas-02 is copied to.
Each run:

1. Skips straight away if the last successful copy was less than 6 hours ago (`/var/lib/audiobookshelf-nas-backup/last-success`), so it copies once per Saturday window.
2. Tries a TCP connection to the NAS on port 22, with a 5 second timeout. If that fails, it logs `NAS offline, skipped` and exits successfully.
3. Takes a consistent copy of each live SQLite database (`absdatabase.sqlite`, `librisync.db`, `server.db`, all in WAL mode) with SQLite's backup API, into a root-only (0700) staging folder under the state directory, emptied before and after every run.
4. Runs `rsync -a --partial --inplace --no-owner --no-group` over SSH to `ABS_NAS_USER@ABS_NAS_HOST:ABS_NAS_PATH/`.

What is copied, from the folders behind the docker volumes (`./update` reads them with `docker volume inspect`) and the library bind mount (read from `docker compose config`):

| Source                                                                           | NAS folder                                          |
| -------------------------------------------------------------------------------- | --------------------------------------------------- |
| the library, the `/audiobooks` bind mount in `docker-compose.yml`                | `Library/`                                          |
| `bookshelf_metadata`, with Audiobookshelf's own backups                          | `Audiobookshelf/metadata/`                          |
| `bookshelf_config` (the staged `absdatabase.sqlite`)                             | `Audiobookshelf/config/`                            |
| `bookshelf_books`, `bookshelf_podcasts`                                          | `Audiobookshelf/books/`, `Audiobookshelf/podcasts/` |
| `librisync_config` (the staged databases), without `cache/`, `logs/` and `work/` | `LibriSync/config/`                                 |

The live database files and their `-wal`, `-shm` and `-journal` files are never copied; the staged copies take their place.
Nothing is ever deleted on the NAS: a file removed here stays in the backup.
Exit code 24 (files vanished during the copy) counts as success.

The `bookshelf_audiobooks` volume is no longer used by any service (both containers bind-mount the library folder directly); `./update` still creates it, and it can be left in place.
Only a complete run stamps `last-success`, so a first copy that doesn't finish in one Saturday window resumes on the next run (`--partial`).

Settings in `.env` (optional; the defaults apply when they are unset):

| Setting        | Default               | Meaning                                     |
| -------------- | --------------------- | ------------------------------------------- |
| `ABS_NAS_HOST` | `192.168.220.18`      | The NAS                                     |
| `ABS_NAS_USER` | `bk-abs`              | The DSM user, with access to the share only |
| `ABS_NAS_PATH` | `/volume2/Audiobooks` | Where the copy goes                         |

`./update` installs and enables the units.
The first time, it creates the SSH key `ssh/id_abs_nas` (ed25519, never committed) and prints its public half.
Add that line to `bk-abs`'s `~/.ssh/authorized_keys` on the NAS.
The service passes the key in with `LoadCredential=` and learns the NAS's host key on its first connection (`/var/lib/audiobookshelf-nas-backup/known_hosts`).
To print the public key again: `cat ssh/id_abs_nas.pub`.

To run it by hand (the 6-hour rule still applies; delete `/var/lib/audiobookshelf-nas-backup/last-success` to force a copy) and see the result:

```sh
sudo systemctl start audiobookshelf-nas-backup
sudo journalctl -u audiobookshelf-nas-backup --since -1h
```

The service runs as root, because the files belong to the containers and the LibriSync config is root-only, with the file system read-only apart from its state directory.
A run has no time limit: the first copy is several hundred GB.

### Restoring from the NAS

1. Stop the stack: `docker compose down`.
2. Run `./update` once on a new host first, so the folders, volumes and key exist, then `docker compose down` again.
3. Copy each NAS folder back into the folder behind its volume, as root (`sudo docker volume inspect -f '{{ .Options.device }}' <volume>` gives the folder), for example:

   ```sh
   sudo rsync -a bk-abs@192.168.220.18:/volume2/Audiobooks/Audiobookshelf/config/ "$(sudo docker volume inspect -f '{{ .Options.device }}' bookshelf_config)/"
   ```

   Repeat for `Library/`, `Audiobookshelf/metadata/`, `Audiobookshelf/books/`, `Audiobookshelf/podcasts/` and `LibriSync/config/`.
   Delete any `absdatabase.sqlite-wal`, `-shm`, `librisync.db-wal`, `server.db-wal` (and their `-shm`) left in the target folders first: the copied databases are complete on their own.
4. Keep the LibriSync config root-only: `sudo chown -R root:root /data/librisync/config` and `sudo chmod 0700 /data/librisync/config`.
5. Start the stack: `./update` (or `docker compose up -d`).

[librisync]: https://github.com/Promises/librisync-server
[librisync-changelog]: https://github.com/Promises/librisync-server/blob/main/CHANGELOG.md
