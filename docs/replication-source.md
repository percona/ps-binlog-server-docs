# Replication source

While `pull` runs, Percona Binary Log Server also acts as a MySQL-compatible replication source. Downstream clients connect to a TCP port and read the archived binary logs. The clients are `mysqlbinlog` and MySQL replicas.

The listener starts with the `pull` command only. The other commands do not open the port. Configure the listener in the [`replication_source`](configuration-reference.md#replication_source) section.

## Network listener

The listener binds to `replication_source.port` on all IPv4 interfaces.

The listener accepts multiple simultaneous connections. Each connection runs in its own session.

The `read_timeout` and `write_timeout` parameters set the network timeouts for each connection, in seconds.

The listener reads from the storage while `pull` writes to the storage. A client can dump events during an active archive.

## Authentication

The listener accepts one user. Configure the user in `replication_source.authentication`.

The only supported plugin is `caching_sha2_password`. A client that offers another plugin is asked to switch.

The following table shows the available authentication modes:

| Mode | Configuration | Behavior |
|------|---------------|----------|
| Secure | `require_secure_transport` is `true` and `ssl` is set | The listener accepts only TLS connections. |
| Non-secure | `require_secure_transport` is `false` | The listener accepts connections with and without TLS. |

A connection without TLS needs `auth_rsa_private_key` for full authentication. Without this key, a connection without TLS cannot complete full authentication.

The first successful login for a user in a server process uses full authentication. Later logins for the same user in the same process use the fast path.

A client can supply the RSA public key locally or request the key from the listener. For example, `mysql --get-server-public-key` requests the key.

The listener accepts TLS 1.2 and TLS 1.3 only. This restriction applies regardless of the OpenSSL policy of the host.

## Supported commands

The listener implements the commands that a replica or `mysqlbinlog` sends before a binary log dump. The listener is not a general SQL server.

The listener answers the following protocol commands:

* `COM_QUERY` for the statements in the following table

* `COM_PING`

* `COM_REGISTER_SLAVE`

* `COM_BINLOG_DUMP`

* `COM_BINLOG_DUMP_GTID`

* `COM_QUIT`

The listener answers the following SQL statements:

| Statement | Response |
|-----------|----------|
| `SELECT @@GLOBAL.SERVER_ID` | The value of `replication_source.server_id` |
| `SELECT @@GLOBAL.SERVER_UUID` | The value of `replication_source.server_uuid` |
| `SELECT @@GLOBAL.GTID_MODE` | `ON` for a GTID-mode archive, `OFF` for a position-mode archive |
| `SELECT UNIX_TIMESTAMP()` | The current time of the server |
| `SELECT VERSION()` | A fixed version string |
| `SELECT @@version_comment LIMIT 1` | `Percona Binlog Server - GPL` |
| `SET @source_binlog_checksum = ...` and `SET @master_binlog_checksum = ...` | Records the checksum algorithm for the session. The values are `NONE`, `CRC32`, or `@@global.binlog_checksum`. |
| `SELECT @source_binlog_checksum` and `SELECT @master_binlog_checksum` | The value that the session set |
| `SET @source_heartbeat_period = <NANOSECONDS>` | Records the heartbeat period for the session |
| `SET NAMES ...` | Accepted and ignored |
| `SET @replica_uuid = ...` and `SET @slave_uuid = ...` | Accepted and ignored |

The listener answers every other statement with a syntax error. The listener answers every other protocol command with an unknown command error.

A client must set the binlog checksum variable before a dump. The listener refuses a dump from a client that did not set the variable.

## Switch to replication mode

A client switches the connection to replication mode with a dump command. The listener supports the following dump commands:

| Command | Archive mode | Used by |
|---------|--------------|---------|
| `COM_BINLOG_DUMP` | `position` or `gtid` | `mysqlbinlog` and replicas with `SOURCE_AUTO_POSITION = 0` |
| `COM_BINLOG_DUMP_GTID` | `gtid` only | Replicas with `SOURCE_AUTO_POSITION = 1` |

The listener rejects `COM_BINLOG_DUMP_GTID` when the archive is in `position` mode.

A dump is blocking or non-blocking:

* A blocking dump stays open at the end of the archive. The listener sends new events as `pull` stores them.

* A non-blocking dump ends at the end of the archive. A client requests this behavior with the non-blocking flag or with a server ID of 0. For example, use `mysqlbinlog --stop-never --connection-server-id=0`.

The listener never uses the server ID of the client to filter events. Filtering with `mysqlbinlog --server-id=<N>` happens on the client side.

While a blocking dump waits for events, the listener sends `HEARTBEAT_LOG_EVENT_V2` events. The client sets the period with `SET @source_heartbeat_period`. A period of 0 disables heartbeats.

The listener decrypts encrypted binary logs before it sends events. The client receives plaintext.

## Position-based dumps

A client sends a binary log file name and a position.

When the client sends an empty file name, the listener starts at the first file in the archive.

When the requested file is not in the archive, the listener returns the error `Could not find first log file name in binary log index file`.

## Auto-positioning

A replica with `SOURCE_AUTO_POSITION = 1` sends its executed GTID set. The listener selects the binary log file to start from. The replica receives the transactions that it does not have.

Auto-positioning needs an archive in `gtid` mode.

## Purged transaction detection

In GTID mode, the listener compares the GTIDs that the archive purged with the GTID set of the replica. When the archive purged a transaction that the replica does not have, the listener returns an error. The error text is `Cannot replicate because the source purged required binary logs.`

The listener does not return an error when the replica has GTIDs that the archive does not have. The replica waits for the archive to receive those transactions.

## Use as a source for `mysqlbinlog`

Run `mysqlbinlog` with the remote server options. Replace the placeholders with your values.

```bash
mysqlbinlog --read-from-remote-server \
  --host=<PBS_HOST> --port=3307 \
  --user=rpl_user --password \
  --get-server-public-key \
  --raw --stop-never <FIRST_BINLOG_NAME>
```

Remove `--get-server-public-key` when the connection uses TLS.

## Use as a source for a MySQL replica

Configure the replica to connect to the listener. Replace the placeholders with your values.

```sql
CHANGE REPLICATION SOURCE TO
  SOURCE_HOST = '<PBS_HOST>',
  SOURCE_PORT = 3307,
  SOURCE_USER = 'rpl_user',
  SOURCE_PASSWORD = 'rpl_password',
  SOURCE_SSL = 1,
  SOURCE_AUTO_POSITION = 1;

START REPLICA;
```

Use the following settings with these values:

* Set `SOURCE_AUTO_POSITION = 1` for an archive in `gtid` mode.

* Set `SOURCE_AUTO_POSITION = 0` with a file name and position for an archive in `position` mode.

* Set `GET_SOURCE_PUBLIC_KEY = 1` instead of `SOURCE_SSL = 1` for a connection without TLS.

The `replication_source.server_id` and `replication_source.server_uuid` values must differ from the values of the replica. A replica stops its I/O thread when the values are equal.
