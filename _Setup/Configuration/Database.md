---
layout: default
title: Database Settings
parent: Configuration
nav_order: 1
---

# Database Settings

Data Foundry uses a relational database via the Play Framework and Ebean ORM to store user accounts, project metadata, dataset configurations, and dynamic dataset tables. By default, Data Foundry runs on the **H2 Database Engine (v2.5.x)**.

> **Database Naming Convention (v0.9.41+):** Starting with H2 2.x, persistent file-based installations use `./data/datafoundry` (`data/datafoundry.mv.db`) rather than the legacy H2 1.4 `./data/play` (`data/play.mv.db`). This keeps the legacy H2 1.4 file untouched during upgrades and prevents accidental boots on unmigrated database files.

---

## Required H2 2.x Compatibility Parameters

When configuring an H2 connection URL in `conf/application.conf`, always append `;MODE=MySQL;NON_KEYWORDS=END`:

* **`MODE=MySQL`**: Enables MySQL dialect compatibility required by Play Evolution scripts (such as `ALTER TABLE ... MODIFY COLUMN`) and dynamic dataset operations.
* **`NON_KEYWORDS=END`**: Unreserves the SQL `END` keyword so existing schema columns (`project.end` and `dataset.end`) operate seamlessly without requiring schema changes or alters to historical evolution checksums.

---

## H2 Connection Modes

Depending on how you host your Data Foundry instance, you can choose between four H2 connection modes in `conf/application.conf`:

### 1. Embedded File Mode (Recommended for Self-Hosted Single-Node Instances)
Persists all database tables and data to a local MVStore file (`./data/datafoundry.mv.db` relative to the application working directory, or an absolute path). Only the Data Foundry JVM process accesses the file directly, offering high throughput and zero network overhead.

```hocon
# Relative path (creates ./data/datafoundry.mv.db)
db.default.url="jdbc:h2:./data/datafoundry;MODE=MySQL;NON_KEYWORDS=END"
db.default.driver=org.h2.Driver

# Or absolute path on a dedicated persistent volume
# db.default.url="jdbc:h2:/var/lib/datafoundry/data/datafoundry;MODE=MySQL;NON_KEYWORDS=END"
```

### 2. In-Memory Mode (Development, CI & Ephemeral Sandboxes)
Runs the database entirely in RAM. This mode is fast and requires no disk cleanup, but **all data is lost when the JVM process exits**.

```hocon
db.default.url="jdbc:h2:mem:play;DB_CLOSE_DELAY=-1;MODE=MySQL;NON_KEYWORDS=END"
db.default.driver=org.h2.Driver
```

* **`DB_CLOSE_DELAY=-1`**: Essential for in-memory mode; prevents H2 from wiping the in-memory database when the last active connection returns to the pool.

### 3. Automatic Mixed Mode (`AUTO_SERVER=TRUE`)
Starts the database in fast Embedded File Mode inside Data Foundry while automatically opening a local TCP server port in the background and recording the port in `datafoundry.lock.db`. This allows administrators to inspect or query the live database using external JDBC clients (such as DBeaver, IntelliJ Database Tools, or the H2 Console) **while Data Foundry is running**.

```hocon
db.default.url="jdbc:h2:./data/datafoundry;AUTO_SERVER=TRUE;MODE=MySQL;NON_KEYWORDS=END"
db.default.driver=org.h2.Driver
```

To specify a fixed port for the automatic mixed-mode server, add `AUTO_SERVER_PORT=9092`:

```hocon
db.default.url="jdbc:h2:./data/datafoundry;AUTO_SERVER=TRUE;AUTO_SERVER_PORT=9092;MODE=MySQL;NON_KEYWORDS=END"
```

### 4. Standalone TCP Server Mode (Decoupled Container / Linux `systemd` Service)
Connects over TCP to a dedicated H2 Server process (`org.h2.tools.Server`). Use this mode when running H2 as an independent Linux `systemd` service (`h2.service`) or in a separate container so the database process stays up independently of application restarts.

> **Important — Matching the Standalone H2 JAR Version:**
> When running H2 as a standalone TCP server, the standalone server runs its own H2 JAR file outside Data Foundry. **The standalone server JAR version (`2.5.252`) must match Data Foundry's H2 JDBC client driver (`2.5.252`)**. An H2 1.4.x TCP server cannot serve H2 2.x clients or open H2 2.x `.mv.db` files.

```hocon
# When the standalone H2 TCP server is started with: -baseDir /home/data/foundry/data
db.default.url="jdbc:h2:tcp://localhost/datafoundry;MODE=MySQL;NON_KEYWORDS=END"
db.default.driver=org.h2.Driver

# When the standalone H2 TCP server is started without -baseDir (relative to server working dir):
# db.default.url="jdbc:h2:tcp://localhost:9092/./data/datafoundry;MODE=MySQL;NON_KEYWORDS=END"

# Connecting over TLS/SSL to a remote database host:
# db.default.url="jdbc:h2:ssl://db.internal:9093/datafoundry;MODE=MySQL;NON_KEYWORDS=END"
```

#### Obtaining the Standalone H2 2.5.252 JAR
You can either copy `com.h2database.h2-2.5.252.jar` directly from the `lib/` directory of a packaged Data Foundry release (`sbt dist`), or download it from Maven Central:

```bash
# Option 1: Copy from packaged Data Foundry release (lib/ folder)
cp /home/data/foundry/current/lib/com.h2database.h2-2.5.252.jar /home/data/scripts/database/

# Option 2: Download directly from Maven Central
curl -fsSL -o /home/data/scripts/database/com.h2database.h2-2.5.252.jar \
  https://repo1.maven.org/maven2/com/h2database/h2/2.5.252/h2-2.5.252.jar
```

#### Launching a Standalone H2 TCP Server (CLI & `systemd`)
To start a dedicated H2 2.5.252 TCP server from the command line hosting databases from `/home/data/foundry/data`:

```bash
java -Xms256m -Xmx1000m -Xss16m \
  -cp /home/data/scripts/database/com.h2database.h2-2.5.252.jar \
  org.h2.tools.Server -baseDir /home/data/foundry/data -tcp -ifNotExists
```

To run the standalone H2 server as a Linux `systemd` service (`/etc/systemd/system/h2.service`, see `examples/DF_Linux_services/h2.service` or `tools/services/h2.service`):

```ini
[Unit]
Description=H2 Database server

[Service]
Type=simple
User=data
WorkingDirectory=/home/data/scripts
Restart=on-failure
RestartSec=5s
ExecStart=/usr/bin/java -Xms256m -Xmx1000m -Xss16m -cp /home/data/scripts/database/com.h2database.h2-2.5.252.jar org.h2.tools.Server -baseDir /home/data/foundry/data -tcp -ifNotExists
ExecStop=/usr/bin/java -cp /home/data/scripts/database/com.h2database.h2-2.5.252.jar org.h2.tools.Server -tcpShutdown tcp://localhost

[Install]
WantedBy=multi-user.target
```

> **Security Tip:** By default (without `-tcpAllowOthers`), the H2 TCP server only accepts connections from `localhost`. Only pass `-tcpAllowOthers` when the TCP port (`9092`) is restricted to an internal Docker/VPC network and protected by a strong database password (`db.default.username` and `db.default.password`).

#### Launching the H2 Web Console (Optional Inspection UI)
Administrators can start the built-in H2 browser console on port `8082` using the same JAR:

```bash
java -cp /home/data/scripts/database/com.h2database.h2-2.5.252.jar org.h2.tools.Server -web -webPort 8082
```

---

## Connection Pool & Evolutions Settings

```hocon
db.default.driver=org.h2.Driver
db.default.jndiName=DefaultDS
db.default.leakTimeMinutes=2

# Automatically apply Play database evolutions on startup in production:
# play.evolutions.db.default.autoApply=true
```

---

## Migrating Existing Databases & Backups

If you are upgrading an existing Data Foundry instance from **H2 1.4.x** (`v0.9.40` and earlier) to **H2 2.x** (`v0.9.41+`), you **must** perform an offline database migration from `data/play.mv.db` to `data/datafoundry.mv.db` because H2 2.x uses a new MVStore binary file format (`format:2`).

See the **[Database Administration & Migration Guide]({% link _Setup/Administrators/DatabaseAdministration.md %})** for step-by-step migration instructions, live backups, and compaction procedures.
