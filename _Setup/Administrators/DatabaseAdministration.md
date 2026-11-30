---
layout: default
title: Database Administration
parent: Administration
nav_order: 6
---

# Database Administration & H2 2.x Migration Guide

This guide covers database operations for administrators running their own Data Foundry instance, including the offline migration from **H2 1.4.x (`data/play.mv.db`)** to **H2 2.x (`data/datafoundry.mv.db`)**, live backups, compaction, dataset schema maintenance, and disaster recovery.

---

## 1. Upgrading from H2 1.4.x to H2 2.x (Offline Migration)

Starting with Data Foundry `v0.9.41` (upgrading from `v0.9.40` or earlier):
1. The embedded H2 database engine has been upgraded from **H2 1.4.199** to **H2 2.5.252**.
2. The default file-based database path has changed from `./data/play` (`data/play.mv.db`) to **`./data/datafoundry`** (`data/datafoundry.mv.db`).

Because H2 2.x introduces a new MVStore storage format (`format:2`), **H2 2.x cannot directly open `.mv.db` files created by H2 1.4.x**. Keeping the legacy H2 1.4 file at `data/play.mv.db` and migrating into `data/datafoundry.mv.db` ensures your original H2 1.4 file is never overwritten in place and prevents accidental corruption.

> **Startup Safety Guard:** If Data Foundry boots onto an empty `data/datafoundry.mv.db` while `data/play.mv.db` exists on disk, Data Foundry logs a prominent `ERROR` warning on startup reminding you to stop the server and run `./tools/h2-migration/migrate_h2.sh`.

### Pre-Upgrade Checklist
1. **Verify Free Disk Space**: Ensure at least **3–4× the size of `./data/play.mv.db`** is free on the target filesystem (the offline migration keeps a timestamped safety backup in `data/backups/`, exports an uncompressed SQL dump, creates a patched SQL dump when `SYSTEM_LOB_STREAM` LOBs are present, and writes the compacted `data/datafoundry.mv.db`).
2. **Trigger a Live Backup (Optional but Recommended)**: While your pre-upgrade instance is still running, visit `/admin/database` and click **Make a database backup**, or make a cold copy of `./data/play.mv.db`.
3. **Stop the Data Foundry Server**: Ensure the application is completely stopped and no `.lock.db` file (`./data/play.lock.db`) is present.
4. **Run the Offline Migration Script**: Convert `./data/play.mv.db` (H2 1.4) into `./data/datafoundry.mv.db` (H2 2.x).
5. **Update `conf/application.conf`**: Point `db.default.url` to `./data/datafoundry` with `;MODE=MySQL;NON_KEYWORDS=END`:
   ```hocon
   db.default.url="jdbc:h2:./data/datafoundry;MODE=MySQL;NON_KEYWORDS=END"
   ```

---

### Option A: Automated Migration Using `tools/h2-migration/migrate_h2.sh` (Recommended)

Data Foundry includes a self-contained migration script at `tools/h2-migration/migrate_h2.sh` (see `tools/h2-migration/README.md`) that defaults to reading `./data/play.mv.db` and creating `./data/datafoundry.mv.db`. If you are running from a packaged release without the repository `tools/` directory, you can also download the script (and optional container `Dockerfile`) directly:

[Download migrate_h2.sh]({% link assets/files/h2-migration/migrate_h2.sh %}){: .btn .btn-green download="migrate_h2.sh"}
[Download Dockerfile]({% link assets/files/h2-migration/Dockerfile %}){: .btn .btn-outline download="Dockerfile"}

```bash
chmod +x tools/h2-migration/migrate_h2.sh
./tools/h2-migration/migrate_h2.sh
```

Or specify explicit source and target database prefixes, credentials (`--user` / `--password`), or custom JVM memory/stack flags via `JAVA_OPTS` (defaults to `-Xms256m -Xmx2048m -Xss16m`):

```bash
./tools/h2-migration/migrate_h2.sh data/play data/datafoundry
# With custom paths and credentials:
./tools/h2-migration/migrate_h2.sh /var/df/data/play /var/df/data/datafoundry --user myuser --password mypass
# Override JVM heap/stack sizing for very large databases:
JAVA_OPTS="-Xms512m -Xmx4096m -Xss16m" ./tools/h2-migration/migrate_h2.sh /home/data/foundry/data/play /home/data/foundry/data/datafoundry
```

#### Containerized Migration (Docker / Podman — No Host Java Required)

If Java is not installed on the server, you can run `migrate_h2.sh` inside a container using `tools/h2-migration/Dockerfile` (which bundles Java 25 JRE and pre-caches both `h2-1.4.199.jar` and `h2-2.5.252.jar` for offline use).

> **Mount the directory containing your `.mv.db` file** (not only the single `.mv.db` file) so the container can write the migrated `datafoundry.mv.db` file and `backups/` directory back to the host.

1. **Build the migration image** (from the repository root, or from a folder containing both `migrate_h2.sh` and `Dockerfile`):
   ```bash
   # Using Docker
   docker build -t datafoundry-h2-migration tools/h2-migration

   # Using Podman
   podman build -t datafoundry-h2-migration tools/h2-migration
   ```
2. **Run with Docker:**
   ```bash
   # Mount your data directory containing play.mv.db to /app/data (defaults: data/play -> data/datafoundry)
   docker run --rm \
     --user "$(id -u):$(id -g)" \
     -v /home/data/foundry/data:/app/data \
     datafoundry-h2-migration

   # Or mount to /data and pass explicit source/target prefixes, JAVA_OPTS, and credentials
   docker run --rm \
     --user "$(id -u):$(id -g)" \
     -e JAVA_OPTS="-Xms512m -Xmx4096m -Xss16m" \
     -v /var/df/data:/data \
     datafoundry-h2-migration /data/play /data/datafoundry --user myuser --password mypass
   ```
3. **Run with Podman (rootless):**
   Use `--userns=keep-id` (or omit `--user`) so the container can write to the mounted directory while keeping your host file ownership:
   ```bash
   # Mount your data directory containing play.mv.db to /app/data
   podman run --rm \
     --userns=keep-id \
     -v /home/data/foundry/data:/app/data \
     datafoundry-h2-migration

   # Or mount to /data with explicit prefixes, JAVA_OPTS, and credentials
   podman run --rm \
     --userns=keep-id \
     -e JAVA_OPTS="-Xms512m -Xmx4096m -Xss16m" \
     -v /var/df/data:/data \
     datafoundry-h2-migration /data/play /data/datafoundry --user myuser --password mypass
   ```
   - **SELinux (Fedora / RHEL / Rocky / Alma):** Append `:Z` to the volume mount (e.g., `-v /home/data/foundry/data:/app/data:Z`).
   - **Rootful Podman (`sudo podman`):** Use `--user "$(id -u):$(id -g)"` instead of `--userns=keep-id`.
   - If Data Foundry runs under a dedicated service user (e.g., `foundry`), ensure that user owns or can read/write the resulting `datafoundry.mv.db` file.

#### What `tools/h2-migration/migrate_h2.sh` Does Automatically
1. **Lock & Format Detection**: Verifies that no running process holds `play.mv.db` or `datafoundry.mv.db` open, and checks whether `data/datafoundry.mv.db` already exists in H2 2.x format (making the script safe and idempotent).
2. **JAR Resolution**: Locates `h2-1.4.199.jar` and `h2-2.5.252.jar` from `lib/`, `/home/data/foundry/current/lib/`, `/home/data/scripts/database/`, or your local Coursier/Ivy/Maven cache, or automatically downloads them from Maven Central into `.h2-migration-jars/` alongside the script.
3. **Non-Destructive Backup**: Leaves `data/play.mv.db` completely untouched and also stores a timestamped copy at `data/backups/play.mv.db.bak.<YYYYMMDD_HHMMSS>` (which you can prune after verifying the migrated instance).
4. **Read-Only H2 1.4 Inspection & SQL Export (`;ACCESS_MODE_DATA=r`)**: Opens `data/play.mv.db` in read-only mode with `-Xss16m` (preventing MVStore background chunk GC from touching the source file or hitting `StackOverflowError` on large multi-table stores) and runs `org.h2.tools.Script` with H2 `1.4.199` to export all sequences, tables, LOB streams, and rows.
5. **Conditional Legacy LOB DDL Patching**: When `SYSTEM_LOB_STREAM` is present in the export, rewrites H2 1.4's non-standard `CREATE PRIMARY KEY SYSTEM_LOB_STREAM_PRIMARY_KEY ON SYSTEM_LOB_STREAM(ID, PART);` statement into standard SQL `ALTER TABLE SYSTEM_LOB_STREAM ADD CONSTRAINT SYSTEM_LOB_STREAM_PRIMARY_KEY PRIMARY KEY(ID, PART);` required by H2 2.x (otherwise moves the dump directly without duplicating it).
6. **Clean H2 2.x Import (`FROM_1X`) & Compaction**: Imports the dump into a temporary H2 `2.5.252` database with `;MODE=MySQL;NON_KEYWORDS=END` and `-options from_1x` (enabling H2 1.4 hex `BLOB` and bare `BINARY` column compatibility), verifies table counts and `PLAY_EVOLUTIONS` state (`applied`), compacts the store (`SHUTDOWN COMPACT`), and atomically moves the result to `data/datafoundry.mv.db`.

---

### Option B: Manual Step-by-Step Migration

If you prefer to run each step manually (note `-Xss16m`, `;ACCESS_MODE_DATA=r`, and `-options from_1x` are required for large stores and H2 1.4 LOB/`BINARY` compatibility):

```bash
# 1. Back up the existing H2 1.4 database file
cp -p data/play.mv.db data/play.mv.db.v1.bak

# 2. Export to SQL using H2 1.4.199 in read-only mode with a 16 MB thread stack
java -Xms256m -Xmx2048m -Xss16m -cp h2-1.4.199.jar org.h2.tools.Script \
  -url "jdbc:h2:./data/play;ACCESS_MODE_DATA=r" \
  -script dump_v1.sql

# 3. Patch legacy SYSTEM_LOB_STREAM primary key syntax in the dump (if present)
if grep -q 'CREATE PRIMARY KEY SYSTEM_LOB_STREAM_PRIMARY_KEY ON SYSTEM_LOB_STREAM(ID, PART);' dump_v1.sql; then
  sed 's/CREATE PRIMARY KEY SYSTEM_LOB_STREAM_PRIMARY_KEY ON SYSTEM_LOB_STREAM(ID, PART);/ALTER TABLE SYSTEM_LOB_STREAM ADD CONSTRAINT SYSTEM_LOB_STREAM_PRIMARY_KEY PRIMARY KEY(ID, PART);/g' \
    dump_v1.sql > dump_v2_patched.sql
else
  mv dump_v1.sql dump_v2_patched.sql
fi

# 4. Import into the new H2 2.5.252 database file (-options from_1x must be last)
java -Xms256m -Xmx2048m -Xss16m -cp h2-2.5.252.jar org.h2.tools.RunScript \
  -url "jdbc:h2:./data/datafoundry;MODE=MySQL;NON_KEYWORDS=END" \
  -script dump_v2_patched.sql \
  -options from_1x

# 5. Compact the migrated H2 2.5.252 store
echo "SHUTDOWN COMPACT;" > compact.sql
java -Xms256m -Xmx2048m -Xss16m -cp h2-2.5.252.jar org.h2.tools.RunScript \
  -url "jdbc:h2:./data/datafoundry;MODE=MySQL;NON_KEYWORDS=END" \
  -script compact.sql

# 6. Clean up temporary SQL files once verified
rm -f dump_v1.sql dump_v2_patched.sql compact.sql
```

---

### Option C: Upgrading a Standalone H2 TCP Server (`h2.service`)

Many production Linux deployments run H2 as a separate `systemd` service (`/etc/systemd/system/h2.service`, see `examples/DF_Linux_services/h2.service` and `tools/services/h2.service`) using a standalone H2 JAR file in `/home/data/scripts/database/`.

Because the standalone H2 server runs its own JAR outside Data Foundry, **you must update the standalone server's JAR from `com.h2database.h2-1.4.199.jar` to `com.h2database.h2-2.5.252.jar`** at the same time that you migrate the database file:

#### Step-by-Step Standalone Server Upgrade

1. **Stop Both `foundry.service` and `h2.service`**:
   ```bash
   sudo systemctl stop foundry.service
   sudo systemctl stop h2.service
   ```
2. **Install the New `com.h2database.h2-2.5.252.jar` Alongside the Old 1.4.199 JAR**:
   Keep `com.h2database.h2-1.4.199.jar` in `/home/data/scripts/database/` (as `tools/h2-migration/migrate_h2.sh` uses it to export the legacy database) and place `com.h2database.h2-2.5.252.jar` next to it:
   ```bash
   # Copy from the unpacked Data Foundry distribution's lib/ directory:
   cp /home/data/foundry/current/lib/com.h2database.h2-2.5.252.jar /home/data/scripts/database/

   # Or download directly from Maven Central:
   curl -fsSL -o /home/data/scripts/database/com.h2database.h2-2.5.252.jar \
     https://repo1.maven.org/maven2/com/h2database/h2/2.5.252/h2-2.5.252.jar
   ```
3. **Run the Offline Database Migration (`play.mv.db` $\rightarrow$ `datafoundry.mv.db`)**:
   `tools/h2-migration/migrate_h2.sh` automatically detects both `com.h2database.h2-1.4.199.jar` and `com.h2database.h2-2.5.252.jar` in `/home/data/scripts/database/`:
   ```bash
   ./tools/h2-migration/migrate_h2.sh /home/data/foundry/data/play /home/data/foundry/data/datafoundry
   ```
4. **Update `/etc/systemd/system/h2.service` to Use `com.h2database.h2-2.5.252.jar`**:
   Edit `/etc/systemd/system/h2.service` so **both** `ExecStart` and `ExecStop` reference `com.h2database.h2-2.5.252.jar`:
   ```ini
   ExecStart=/opt/graalvm/graalvm-21.2.0-java11/bin/java -Xms256m -Xmx1000m -Xss16m -cp /home/data/scripts/database/com.h2database.h2-2.5.252.jar org.h2.tools.Server -baseDir /home/data/foundry/data -tcp -ifNotExists
   ExecStop=/opt/graalvm/graalvm-21.2.0-java11/bin/java -cp /home/data/scripts/database/com.h2database.h2-2.5.252.jar org.h2.tools.Server -tcpShutdown tcp://localhost
   ```
   *(Adjust the Java binary path to match your server's JDK/GraalVM installation.)*
5. **Update `db.default.url` in `/home/data/foundry/conf/application.conf`**:
   Point the TCP connection string to the new `datafoundry` database with the H2 2.x compatibility parameters:
   ```hocon
   # When h2.service runs with -baseDir /home/data/foundry/data:
   db.default.url="jdbc:h2:tcp://localhost/datafoundry;MODE=MySQL;NON_KEYWORDS=END"
   db.default.driver=org.h2.Driver
   ```
6. **Reload `systemd` and Start Both Services**:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl start h2.service
   sudo systemctl start foundry.service
   ```
   Verify startup logs with `journalctl -u h2 -n 50` and `journalctl -u foundry -n 50`.

---

## 2. Admin Portal Database Tools (`/admin/database`)

Authenticated administrators can access built-in maintenance operations at:

`{{ site.external_base_urls.datafoundryurl }}/admin/database`

{% include df-link.html text="Go to Admin Database Tools" path="/admin/database" %}

### Live Database Backup (`BACKUP TO`)
* **Scheduled Nightly Run**: Every night at `01:01:01` (server local time), `DatabaseBackupService` automatically creates a hot zip backup named `<YYYYMMDD>_db.zip` in the application working directory using H2's online `BACKUP TO` command.
* **On-Demand Admin Backup**: Clicking **Make a database backup** in the Admin Portal immediately triggers an online backup named `<YYYYMMDD_HHmm>_admin_db.zip` without interrupting active users.

### Database Shutdown Compact (`SHUTDOWN COMPACT`)
* Clicking **Compact Database** executes `SHUTDOWN COMPACT;`, which flushes the MVStore transaction log, rewrites and defragments the `datafoundry.mv.db` file on disk to reclaim free space, and reopens the connection pool on the next request.
* **Caution**: Never run `SHUTDOWN COMPACT` if your instance is configured in **In-Memory Mode** (`jdbc:h2:mem:...`), as shutting down an in-memory database drops its contents.

### Dataset Schema Migration
* Clicking **Migrate Dataset Schemas** iterates through all registered datasets and ensures dynamic `DS_*` tables have up-to-date column widths (`TEXT`) and performance indexes (`_ts_idx`, `_fn_idx`, `_pid_ts_idx`).

---

## 3. Disaster Recovery & Restoring Backups

### Restoring an H2 2.x Backup Zip (`YYYYMMDD_db.zip`)
1. Stop the Data Foundry server.
2. Move or back up the existing `./data/datafoundry.mv.db` file.
3. Extract the `.mv.db` file from the backup zip into `./data/`:
   ```bash
   unzip 20261128_db.zip -d ./data/
   ```
   *(Or use `java -cp h2-2.5.252.jar org.h2.tools.Restore -file 20261128_db.zip -dir ./data -db datafoundry`)*
4. Start the Data Foundry server.

### Restoring a Legacy Pre-Upgrade (H2 1.4) Backup Zip on H2 2.x
Because H2's `BACKUP TO` command archives the raw binary `.mv.db` file, any `<YYYYMMDD>_db.zip` created **before** upgrading to H2 2.x contains an H2 1.4 (`format:1`) `play.mv.db` file.

1. Extract the legacy backup zip into `./data/` (producing `data/play.mv.db`).
2. Remove or move aside any existing `data/datafoundry.mv.db`, then run `./tools/h2-migration/migrate_h2.sh data/play data/datafoundry` to convert the restored H2 1.4 file into `data/datafoundry.mv.db` before starting Data Foundry.
3. **Best Practice**: Immediately after upgrading your instance to H2 2.x, trigger a fresh backup via `/admin/database` so your latest recovery archive contains `datafoundry.mv.db` in native H2 2.x format.
