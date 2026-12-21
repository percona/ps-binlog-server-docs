# Core behavior

Percona Binary Log Server connects to a MySQL or MySQL-compatible server as a [replication client](glossary.md#replication-client). The server reads [binary log](glossary.md#binary-log) events and writes the events to [storage](glossary.md#storage).

Read the following sections before you operate or recover production workloads. The sections explain how the server implements `fetch` and `pull`. For installation, see [Install](install.md). For a summary of the modes, see [Command Reference](command-reference.md).

Collection modes:

* [fetch](glossary.md#fetch) for one-time collection

* [pull](glossary.md#pull) for continuous collection

## Transaction atomicity and partial writes

Percona Binary Log Server never writes partial transactions to storage. The server commits data to disk or to object storage only at [transaction boundary](glossary.md#transaction-boundary) points. Each stored binlog file therefore contains transactions that are complete up to the last commit. Alternatively, the file ends before the next transaction begins. This rule keeps storage consistent for recovery and resume. In global transaction identifier (GTID) based replication, the complete transactions in each binlog file correspond to the `added_gtids` field in the file's [companion metadata](#metadata-json-schema).

How partial writes are prevented:

* The server parses transaction boundaries in the binlog stream. The server uses GTID log events, in particular the `transaction_length` field values. A flush happens only after a complete transaction has arrived.

* When `replication.verify_checksum` is enabled, the server verifies binlog event checksums before writing. The source controls the algorithm. The `binlog_checksum` variable defaults to `CRC32`, the 32-bit cyclic redundancy check. Set the variable to `NONE` to disable checksums. The server verifies events with the algorithm that the source uses. The server accepts only the two algorithms that the source exposes: `CRC32` and `NONE`. Before the switch to replication, the client sets `@source_binlog_checksum` and `@master_binlog_checksum` to match `verify_checksum`. Verification detects corruption early and prevents the server from storing bad data. For details, see `easymysql/connection.cpp` in [percona/percona-binlog-server](https://github.com/percona/percona-binlog-server).

* Some implementation details, such as write-ahead buffers, are internal. The guarantee is that flushed transactions remain complete. After a hard kill, the next start repairs leftover `*.tmp` objects and a size mismatch on the current binlog file. See [Automatic storage recovery](#automatic-storage-recovery).

If the process is killed mid-stream, for example with `kill -9`, the last flushed transaction remains complete. The server discards any transaction in progress. Temporary objects or a truncated current file can remain until the next start. At the next start, automatic recovery restores a consistent storage state. The next run resumes from that safe position.

## Where the resume position is stored

The server keeps no local database. The server uses no SQLite database and no hidden state file. All information that defines the resume position lives in the configured backend. The backend is a local directory or Amazon Simple Storage Service (S3). This design provides a single source of truth. The backend holds the binlog data, the metadata that describes the resume position, and the search indexes.

The following items show where each piece lives. For the code, see `storage.hpp` and `storage.cpp` in [percona/percona-binlog-server](https://github.com/percona/percona-binlog-server).

* Top-level replication mode. A single `metadata.json` file at the storage root records the replication mode (`position` or `gtid`). The server loads `metadata.json` first when storage is not empty.

* List of binlog files. A single `binlog.index` file at the root lists the binlog file paths in order, one per line. An example line is `./binlog.000001`. Lines always start with `./`. Subdirectories are not allowed. The last line names the current file. The server uses the full list for validation.

* Per-file metadata for the resume position and the search index. Each binlog file has a companion JavaScript Object Notation (JSON) file. For example, `binlog.000001` has the companion file `binlog.000001.json`. The [Metadata JSON schema](#metadata-json-schema) section lists the fields of the companion file. The `size` field is the flushed size in bytes. The field marks the byte where the server writes the next event.

    * In position-based replication mode, the resume position is the pair `(current binlog file name, byte position)`. The server reads the file name from the last line of `binlog.index`. The server reads the byte position from the `size` field of the companion JSON file.

    * In GTID-based replication mode, the resume position is the GTID set `previous_gtids ∪ added_gtids`. The server computes the set from the companion JSON file of the most recent binlog file. The `size` field is not used for resume in this mode.

All of these objects pass through the same backend abstraction (`put_object` and `get_object`). On a file backend, the objects are plain files under `storage.uri`. Examples are `metadata.json`, `binlog.index`, `binlog.000001`, and `binlog.000001.json`. On an S3 or S3-compatible backend, the objects are stored under the same bucket and prefix as the binlog files. No state is kept only on the local host. With an S3 backend, the resume position is stored in S3.

If the local solid-state drive (SSD) fails, a file backend loses both the state and the binlogs, unless you have another copy. An S3 backend keeps all data in the bucket. Configure another instance with the same `storage.uri`. The instance loads `metadata.json`, `binlog.index`, and every `*.json` file from S3. Then the instance resumes from the saved position. You can rebuild the state from the S3 metadata and the binlog objects alone. You do not need a local SSD.

## Automatic storage recovery

When a previous process did not shut down cleanly, storage can contain leftover artifacts. At the next start, the server repairs those artifacts before the server resumes.

Leftover temporary objects:

* The server looks for objects whose names end in `.tmp`, for example `binlog.000001.tmp`.

* For each such object, the server writes a `warning` message to the log.

* In `fetch`, `pull`, and `purge_binlogs`, the server deletes those temporary objects.

* In read-only commands (`list`, `search_by_timestamp`, `search_by_gtid_set`), the server leaves the objects in place and does not treat them as binlog files.

Size mismatch on the current binlog:

* The server compares the actual size of each binlog object with the `size` field in the sidecar metadata of that file.

* If the latest (current) binlog object is larger than the recorded `size`, the server truncates the object to the metadata size and writes a `warning` to the log.

* If an older binlog object does not match the recorded `size`, the server does not repair the file. The server reports an error.

* If the recorded `size` is larger than the actual object size, the server cannot recover. The server reports an error.

* On the `file` backend, truncation is a local resize.

* On the `s3` backend, truncation downloads the object, truncates the local copy, and uploads the object again.

A forced stop can still drop unflushed transactions. Automatic recovery restores index and object consistency around the last flushed transaction. Automatic recovery does not reconstruct discarded work in progress.

See `storage.cpp` in [percona/percona-binlog-server](https://github.com/percona/percona-binlog-server).

## Metadata files (JSON schema and how to use them)

Percona Binary Log Server keeps one JSON metadata file for each stored binlog. The metadata file uses the binlog file name plus a `.json` extension, for example `binlog.000001.json`. The metadata files record the contents of each binlog. Search commands and resume logic therefore do not need to scan the binary data.

### Metadata JSON schema

Each metadata file describes one binlog file. The file name encodes the binlog file name. For example, `binlog.000001.json` describes `binlog.000001`. The binlog file name is not stored as a JSON field. The server writes every field during normal operation. Operators read these files but do not modify the contents. The fields are:

* `version`: The schema version of the metadata file. The current value is `1`.

* `size`: The current size of the binlog file in bytes. In position-based replication mode, this value is the byte position that the server uses for resume. In GTID mode, the server does not use this value for resume.

* `min_timestamp`: The earliest event timestamp in the file, in ISO format.

* `max_timestamp`: The latest event timestamp in the file, in ISO format.

* `previous_gtids`: The GTID set that was already present at the start of the binlog file. The value is empty when you do not use GTID mode. For the first stored file, the field is normally empty. A non-empty value means the source MySQL had a non-empty `@@gtid_purged` when the server started. The `previous_gtids` value then reflects that purged set.

* `added_gtids`: The GTID set that the events in the binlog file add. The value is empty when you do not use GTID mode.

* `last_sequence_number`: The `sequence_number` value of the last GTID-class event written to this binlog file. GTID-class events are `GTID_LOG`, `ANONYMOUS_GTID_LOG`, and `GTID_TAGGED_LOG`. The server uses the field internally to resume `replication.rewrite` correctly after a restart. The rewritten `sequence_number` and `last_committed` values then stay monotonic across the restart boundary. The value is `0` when the server has not yet written a GTID-class event. The value is also `0` when storage was not created in GTID mode. The field is present only in the on-disk `binlog.NNNNNN.json` file. The `search_by_timestamp` and `search_by_gtid_set` JSON output does not expose the field.

* `encryption` (optional): The per-file encryption envelopes, when storage has encryption metadata. The object contains `file_key_envelope` and `file_data_envelope`. The field is present in the on-disk sidecar. The field is also present in the JSON output of `list`, `search_by_timestamp`, `search_by_gtid_set`, and `purge_binlogs`. Storage without encryption metadata omits the field. See [Binlog storage encryption](binlog-encryption.md).

A non-empty `previous_gtids` on the first stored file means the server started after some events were purged from the source. The archive does not contain those events. Point-in-time recovery from this archive cannot cover GTIDs that fall inside the `previous_gtids` of the first file. To eliminate the gap, start the server before the `@@gtid_purged` of the source advances past what you need to recover. Alternatively, capture the purged window with a separate logical or physical backup.

The `search_by_timestamp` and `search_by_gtid_set` JSON output reuses these per-file fields, except `version` and `last_sequence_number`. The output also adds two fields that the on-disk file does not contain:

* `name`: The binlog file name, for example `binlog.000001`.

* `uri`: The full storage Uniform Resource Identifier (URI) of the binlog file, for example `file:///var/lib/binlog-server/data/binlog.000001` or `s3://bucket/prefix/binlog.000001`.

When present on disk, the optional `encryption` object is also included in that command JSON output.

The search command output wraps the per-file entries in a top-level object. The object carries its own `version`, a `status`, and a `result` array. See [Search, list, and purge response format](#search-list-and-purge-response-format).

Both the per-file metadata on disk and the search command JSON output use the key `previous_gtids`. Search commands and resume logic need the timestamp and GTID information to select the relevant files for a given time or GTID set. The two search commands select files differently:

* `search_by_timestamp` walks binlog records in order from the oldest. The command returns every record up to and including the last one whose `min_timestamp` is less than or equal to the requested timestamp. The command stops at the first record whose `min_timestamp` is greater than the requested timestamp. The result is the first N records of the binlog metadata list, not a minimal cover. If the `min_timestamp` of the oldest file is greater than the requested timestamp, the command returns the error `Timestamp is too old`.

* `search_by_gtid_set` returns a minimal cover. The command iterates binlog records in order. The command skips any record whose `added_gtids` does not intersect the still-uncovered GTID set. The command includes only the files that contribute to covering the requested set. The command stops when the set is fully covered. If the set cannot be covered, the command returns the error `The specified GTID set cannot be covered`. A common cause is that part of the requested set falls inside the `previous_gtids` of the first stored file. See the preceding note for details.

### Using the metadata when you only have the files

Assume that the server process is gone. The binlog files and metadata files still exist on local disk or in S3. You can still use the storage. You have the following options:

* Configure another Percona Binary Log Server instance with the same `storage.uri` and `storage.backend`. A later run resumes from the position recorded in storage. The server reads the existing metadata for the last position. The server does not download again the data that the server already has.

* Run `search_by_timestamp` or `search_by_gtid_set` with a configuration that targets the same URI. The commands read the metadata files. The commands return the binlog files that match your timestamp or GTID set without scanning the raw binlog data. `search_by_timestamp` returns the first N metadata records of files from the oldest up to the requested time. `search_by_gtid_set` returns the minimal cover for the requested GTID set. See [Metadata JSON schema](#metadata-json-schema) for the selection rules.

* For point-in-time recovery, run `search_by_timestamp` to get the files that cover the target time. Then pass those files, together with a full backup, to your server recovery procedure. For GTID-based recovery, use `search_by_gtid_set` instead.

The metadata files are the index that search and resume use. Keep the metadata files together with the binlogs. Without the metadata files, you must scan the binlogs manually to find the right files or the resume position.

## Resume behavior

A later run continues from the position that the previous run saved, in every operation mode. The server reads that position from the storage backend.

In position-based replication mode (`replication.mode: position`), the server reads the last binlog file name from `binlog.index`. The server reads the flushed byte position from the `size` field of the companion `.json` file. The server sends both values to the source.

In GTID-based replication mode (`replication.mode: gtid`), the server computes the union `previous_gtids ∪ added_gtids` from the most recent binlog metadata file. The server sends this GTID set to the source. The GTID set indicates what the server already has. The `size` field is not used for resume in this mode.

For details, see [Where the resume position is stored](#where-the-resume-position-is-stored). The server needs no manual bookkeeping, no local database, and no hidden local state.

When `replication.rewrite` is enabled, every run starts a new binlog file when it receives the first transaction. This rule applies even when the last file is smaller than `rewrite.file_size`. The server never appends to a binlog file that contains events after a restart, because the file can already end with a `ROTATE` event.

When the process stops in a controlled way, the server closes the current file with a `STOP` event. A graceful shutdown is an example. A new file that has no complete transaction is the exception. The server leaves the file empty and the next run continues the file.

After a crash, the last file can end without a `ROTATE` or a `STOP` event.

When `replication.rewrite` is enabled, the server also restores `last_sequence_number` from the most recent binlog metadata file on restart. The restored value seeds the rewrite logic. As a result, `sequence_number` and `last_committed` in later rewritten GTID-class events remain monotonic across the restart. This behavior keeps the rewritten archive consumable by parallel-replication replicas.

## Graceful shutdown

Percona Binary Log Server supports graceful shutdown for `fetch` and `pull`.

Supported Portable Operating System Interface (POSIX) signals:

* `SIGINT`

* `SIGTERM`

Examples:

```bash
Ctrl+C
kill <pid>
```

Graceful shutdown keeps storage consistent. The server flushes buffered data and commits at a transaction boundary before the process exits.

`kill -9` does not provide this safety. A forced stop can leave buffered data unwritten and can lose recent progress. The next start runs [automatic storage recovery](#automatic-storage-recovery) for leftover `*.tmp` objects and a size mismatch on the current binlog file.

Under systemd, set `TimeoutStopSec` long enough for a graceful flush. Use at least `connection.read_timeout` plus a few seconds. For example, set `TimeoutStopSec` to 90 or 120 seconds when `read_timeout` is 60. Otherwise, systemd can send `SIGKILL` before the process finishes flushing.

`libmysqlclient` uses synchronous calls. As a result, the response to a stop signal can wait for:

* Up to `connection.read_timeout` seconds in the read call

* Up to one additional second in the idle sleep

## Network failure and reconnect behavior

The response of the server to a network failure or an unreachable source depends on the operation mode. The response also depends on where the failure occurs. This behavior comes directly from the implementation. See [percona/percona-binlog-server](https://github.com/percona/percona-binlog-server).

### Fetch mode

In `fetch` mode, any error stops the process. The following errors stop the process:

* A failed Transmission Control Protocol (TCP) connection

* A failure to switch the session into replication mode

* A connection loss or other error during the read

* A non-network error such as a full disk

The process exits. Storage stays consistent at the last flushed transaction boundary. Fetch mode never retries or reconnects within a single run. After a transient failure, you can run `fetch` again against the same storage. The rerun resumes from the last flushed transaction.

### Pull mode: failure during connect or replication switch

Two failures fall into this category:

* The server cannot open a TCP connection to the source.

* The connection opens, but the session cannot switch to replication mode (position or GTID).

In both cases, the server catches the client-library error. The server logs the error and returns. Example messages are "unable to establish connection to mysql server" and "unable to switch to replication". The main pull loop then sleeps for `replication.idle_time` seconds and tries again. The delay is fixed. The retry loop applies no exponential backoff. During a partition or a source outage, the process retries at the same interval until the source returns.

### Pull mode: failure while reading binlog events

The server reads events through the binlog fetch application programming interface (API) of the client library. If the fetch call fails, the server checks the error code.

The server handles `CR_SERVER_LOST` (connection dropped) cleanly. The fetch call returns false. The current event buffer flushes at a transaction boundary. The server discards all data from the last partially downloaded transaction. The read loop exits. Control returns to the main pull loop. The loop sleeps for `idle_time` seconds and then reconnects. This path is the same path that runs after a normal "no more events" timeout. The server then resumes from the last position in metadata.

Any other error code during fetch raises an exception that the read loop does not catch. Examples are a protocol error or a server error. As a result, the process exits and does not reconnect automatically.

### Pull mode: non-recoverable errors

Any error that is not in the "retry after idle" class causes the process to exit. Non-recoverable errors include the following:

* An out-of-disk condition

* A storage write failure

* Any server-side error during read other than `CR_SERVER_LOST`

A later run, or a restart by a process manager, resumes from the last position in storage.

### Best practice: `idle_time`

In pull mode, `replication.idle_time` is the only delay between reconnect attempts. The retry loop applies no backoff. During a partition or a source outage, the process retries every `idle_time` seconds.

A short value, for example 10 seconds, produces a high rate of connection attempts. In cloud environments, a high rate of connection attempts can trigger rate limiting, connection caps, or circuit breakers. These controls can exist on the source or on intermediate infrastructure such as load balancers, proxies, and security controls. The client can also be blocked temporarily.

Choose an `idle_time` value that is high enough to avoid overloading the source during an outage. A typical value is 30 to 60 seconds or more when the source is behind cloud infrastructure or rate limiters. A value of 10 seconds is often too aggressive for production. Consider 30 seconds or 60 seconds unless you need faster retries for a specific reason.

Monitor and alert on repeated reconnect cycles or process exits. These alerts help you respond to source or network issues.

## Failover and topology awareness

Percona Binary Log Server has no built-in failover handling, no topology awareness, and no node-role inspection. At each retry, the server reconnects to whatever `connection.host` and `connection.port` (or `connection.dns_srv_name`) resolve to. The server opens a replication session and pulls the binlog stream that the node publishes. Operating the server safely behind a failover-capable topology is therefore the responsibility of the operator.

At reconnect time, the server behaves as follows:

* The server does not issue `SELECT @@read_only`, `SELECT @@super_read_only`, `SHOW REPLICA STATUS`, or any other check. The server does not decide whether the node is a current primary, a current replica, or in read-only state.

* The server does not integrate with Orchestrator, Patroni, MHA, ProxySQL, the election logic of Percona Operator, or any other topology manager.

* The server follows Domain Name System (DNS) resolution and virtual IP address (VIP) swaps transparently. The connect call resolves the host again on every retry. A DNS or VIP swap by your topology manager routes the next retry to the replacement primary. This works only if the resolved target is in fact the replacement primary.

* The server retries forever at a fixed `replication.idle_time` interval. See [Network failure and reconnect behavior](#network-failure-and-reconnect-behavior).

Implications by replication mode:

* `replication.mode: gtid`. The stored cursor is a GTID set. After a failover, resuming against the promoted primary works correctly as long as that primary has executed every GTID up to the stored set and continues from there. The server can reconnect to a different node in the topology. Examples are a different cluster member, a promoted replica, or any source that does not share the binlog file sequence of the previous node. Each node maintains its own binlog file names and rotation layout. The required `replication.rewrite` section handles this difference. The server uses a server-side file name (`rewrite.base_file_name`) and rotation threshold (`rewrite.file_size`) instead of the file names and rotation layout of the source. The stored archive therefore stays coherent regardless of the node that the server reads from. For the event-level behavior that the rewrite enables, see [Binlog rewriting internals](#binlog-rewriting-internals). The behavior covers file boundary events, offset rewriting, logical-clock fields, tagged-GTID transaction length, and checksum recalculation. Confirm that every source that the failover topology can route to runs with `@@global.binlog_checksum = CRC32`. See [Source-side checksum requirement](#source-side-checksum-requirement). The safe configuration for production behind a failover-capable topology is `replication.mode: gtid`. This mode always includes `replication.rewrite`.

* `replication.mode: position`. The stored cursor is `(binlog file name, byte position)` in the binlog namespace of the source. Binlog file names and offsets are not portable across nodes after a failover. Each node maintains its own binlog file sequence. Resuming against the wrong node can fail outright when the file does not exist on that node. In rare layouts, the server can read data that does not belong to your historical stream. Do not rely on position mode behind a failover topology.

Recommendations:

* Use `replication.mode: gtid` whenever the source can fail over. The `replication.rewrite` section is required in GTID mode. The `rewrite` setting decouples the file layout of the stored archive from the binlog naming of any individual node. Reserve `replication.mode: position` for single sources that are never promoted.

* Configure `connection.host` (or `connection.dns_srv_name`) with a write-tracking endpoint. Never use a fixed node IP address. Examples:

    * A proxy with health checks that always forwards to the current primary, such as ProxySQL, HAProxy with a custom check, or MySQL Router

    * A DNS service (SRV) record managed by your topology manager

    * The operator-managed primary `Service` in Kubernetes, not a per-pod service. For example, use the `*-haproxy` or `*-mysql-primary` service of Percona Operator.

* Ensure `log_bin=ON` and `log_replica_updates=ON` on every node that could be promoted, not only on the current primary. Without `log_replica_updates`, the binlog of a promoted replica does not contain writes that originated on other nodes. Any archive that you keep collecting after the failover is then incomplete.

* Alert on the absence of stored progress, not on TCP reachability. The server can reconnect successfully to a stale or read-only node and appear "healthy" while no transactions are archived. Use the `max_timestamp` of the latest stored binlog as the source of truth for liveness. You can also use the staleness alert in [Setting an alert when "binlog lag" exceeds a threshold](operations.md#setting-an-alert-when-binlog-lag-exceeds-a-threshold).

This behavior comes directly from the implementation. For the connection and pull loop, see `src/app.cpp` and `src/easymysql/connection.cpp` in [percona/percona-binlog-server](https://github.com/percona/percona-binlog-server).

## Binlog rewriting internals

When [`replication.rewrite`](configuration-reference.md#replicationrewrite) is enabled, the server takes over several event-level decisions. The server still consumes the binlog stream of the source. The server rewrites events to fit its own file layout and to preserve parallel-replication ordering.

### Generated file boundary events

The server generates its own `ROTATE`, `FORMAT_DESCRIPTION`, and `PREVIOUS_GTIDS_LOG` events at file boundaries. The server discards the corresponding events from the source. Each rewritten file begins with a server-generated `FORMAT_DESCRIPTION`. The file contains a server-generated `PREVIOUS_GTIDS_LOG` that reflects the cumulative GTID set. The file ends with a server-generated `ROTATE` event. The `ROTATE` event names the next rewritten file based on `rewrite.base_file_name`. The server ignores all source-side `ROTATE` events.

### Common-header offset rewriting

The server splits files by its own rules: `rewrite.file_size` and `rewrite.base_file_name`. The `ROTATE` events of the source no longer determine file boundaries. The byte offsets that the source attaches to each event no longer match the rewritten file. The server updates the `next_event_position` field in the common header of every incoming event. The updated value reflects the position of the event in the rewritten file.

### Logical-clock rewriting

The server rewrites the `sequence_number` and `last_committed` fields inside `GTID_LOG`, `ANONYMOUS_GTID_LOG`, and `GTID_TAGGED_LOG` events. The rewritten values satisfy two invariants:

* `sequence_number` values increase monotonically within a single rewritten file.

* `last_committed < sequence_number` for every rewritten event.

On restart, the server seeds the values from [`last_sequence_number`](#metadata-json-schema) in the most recent binlog metadata file. The invariants therefore hold across the restart boundary.

### Variable-length encoding for tagged GTID events

`GTID_TAGGED_LOG` uses a variable-length encoding for its body. A change to `sequence_number` or `last_committed` can therefore change the encoded size of the event. In that case, the server also updates the `transaction_length` field in the event body. The updated value matches the actual on-disk event size.

### Recalculating checksum

For every generated or modified event, the server calculates or recalculates the `CRC32` checksum. The server writes the checksum to the event footer.

### Source-side checksum requirement

`replication.rewrite` requires that every source binlog file was generated with `@@global.binlog_checksum = CRC32`. When `replication.rewrite` is enabled, the server inspects the `FORMAT_DESCRIPTION` event at the start of each source binlog file. If the source generated the file with `binlog_checksum = NONE`, the server logs the following message and exits with a non-zero status code:

```text
rewrite is supported in gtid replication mode only when all events received from the MySQL server have checksums
```

The check runs for each source binlog file. A history that mixes files with checksums and files without checksums is rejected when the server reaches the first file without a checksum. For example, the operator switched `@@global.binlog_checksum` from `NONE` to `CRC32` between two source binlog files. To avoid this failure, set `@@global.binlog_checksum = CRC32` and run `FLUSH BINARY LOGS` on the source before you configure the server to read from the source.

The constraint exists because the rewrite recomputes `transaction_length` based on the actual on-disk size of events. Adding a `CRC32` footer to events that did not have one would change the encoded size of every event in the transaction. Removing a footer from events that had one would have the same effect. The rewrite stage does not buffer whole transactions before the flush. The stage therefore cannot fix `transaction_length` afterward if the encoded size changes within a transaction. Requiring `CRC32` across the entire stream avoids the problem.

## Impact on the primary, memory footprint, and internal flow

Database administrators want to know whether a slow or failing consumer can block the primary. An example of a slow consumer is an S3 region that is temporarily degraded. This section comes from the implementation. See [percona/percona-binlog-server](https://github.com/percona/percona-binlog-server).

### Can the server block the primary?

In pull mode, the client uses `libmysqlclient` in blocking replication mode. The `BINLOG_DUMP_NON_BLOCK` flag is not set. A single thread runs the following loop:

1. The thread performs a blocking read of one binlog event from the source.

2. The thread appends the event to an in-memory event buffer.

3. When a checkpoint condition is met, the thread flushes the buffer synchronously to the backend. The thread waits for the file write or S3 write to complete.

If the backend is slow, the thread spends more time in the write path and does not call fetch again. Slow backends include high S3 latency, an unreliable network to the storage region, and rate limiting. The client library stops reading from the TCP socket. The receive buffer fills. The binlog dump thread of the primary blocks on the next send.

The answer is yes: a slow or blocked consumer can block the dump thread of the primary. The primary as a whole is not blocked. Other clients and replicas continue to work. Only the dump thread that serves the server waits until the consumer reads again.

In fetch mode, the client runs in non-blocking replication and reads until no events remain. Fetch is typically a one-time operation. Long-term backpressure on the primary is therefore rarely a concern in fetch mode.

### Memory footprint

The server keeps event data in a single in-memory `std::vector` until a flush. The buffer is reserved at 16,384 bytes. See `default_event_buffer_size_in_bytes` in the source. The implementation defines no documented hard cap.

Flushes happen only at transaction boundaries. A flush also requires both of the following conditions:

* At least one full transaction is present in the buffer.

* One of the following events occurs:

    * The data that is ready to flush reaches `checkpoint_size`.

    * The time since the last checkpoint reaches `checkpoint_interval`.

    * An end-of-file marker (`ROTATE` or `STOP`) arrives.

As a result, the buffer grows until the next transaction boundary and the next checkpoint. In the worst case, one very large transaction, such as a large batch insert, remains in the buffer. The transaction stays until it commits and a checkpoint condition triggers a flush.

The process also depends on client-library buffers, for example the buffers that `mysql_binlog_fetch` uses. The library and the server size these buffers. Size your memory budget for your largest transaction between checkpoints, plus the base process and client-library overhead. `checkpoint_size` and `checkpoint_interval` directly control how often the buffer is flushed.

### Internal flow and queueing

The server does not use a separate producer thread and consumer thread. One thread reads from the source and writes to storage. The thread performs a blocking read of one event. The thread appends the event to the event buffer. At a transaction boundary, the thread flushes the buffer if a checkpoint condition is met. The flush is a blocking operation.

The architecture uses no unbounded queue between read and write. The only buffers are the event buffer described under Memory footprint and the TCP receive buffer on the source connection.

This design produces natural backpressure. When the backend slows, the thread blocks in the flush and stops reading from the socket. As a result, the send call of the primary can also block. This chain is the mechanism that blocks the dump thread of the primary during storage slowdowns.

If you cannot tolerate this behavior, run the server where storage is fast and reliable. Use local disk or a nearby S3 region. Otherwise, accept that the dump thread on the primary can block during storage slowdowns.

## list mode

[`list`](command-reference.md#list) opens storage in querying-only mode. The mode reads `binlog.index` and the per-file `.json` metadata sidecars. The mode does not write to storage and does not lock storage against other processes. Running `list` against storage that a `fetch` or `pull` process is writing is therefore safe. The snapshot reflects the entries that `binlog.index` contained when `list` opened the file.

`list` returns metadata for every stored binlog file in the order recorded in `binlog.index`. This order matches the chronological order in which the server wrote the files. The output schema is the same one that `search_by_timestamp` and `search_by_gtid_set` use. See [Search, list, and purge response format](#search-list-and-purge-response-format).

Empty-storage behavior is the operational distinction between `list` and the search commands. `list` returns `status: success` with an empty `result` array. The two search commands raise `Binlog storage is empty` instead. Use `list` to distinguish freshly initialized storage (the empty-result case) from corrupted storage. Corrupted storage fails to open and produces `status: error`.

## purge_binlogs mode

[`purge_binlogs`](command-reference.md#purge_binlogs) deletes a contiguous prefix of stored binlog files from the storage backend. The command also deletes the `.json` metadata sidecar of each file. The target argument is a stored binlog file name. The command removes every file with a sequence number at or below the target.

### Algorithm

The mode opens storage in purging mode. The mode runs three steps:

1. Compute the victim prefix. The mode validates the target name. The mode raises `status: error` and exits without touching storage in the following cases:

    * The target name is malformed: `binlog composite name is too short`

    * The storage is empty: `cannot purge: binlog storage is empty`

    * The base name of the target does not match the stored files: `cannot purge: target binlog name has a different base name than the binlog records in the storage`

    * The target is not in the storage: `cannot purge: target binlog name is not present in the storage`

    * The target is the current tail file: `cannot purge: target is the current tail binlog file; at least one binlog file must remain in the storage to preserve the resume position`

2. Rewrite `binlog.index`. The mode writes a replacement `binlog.index` that contains only the surviving files. The backend writes the file atomically: write-temp-and-rename for the file backend, and a single PUT for S3. The mode considers the purge committed when `binlog.index` is rewritten. The resume position then points at the first surviving file.

3. Delete payloads and metadata. The mode removes the payload (`binlog.NNNNNN`) and the metadata sidecar (`binlog.NNNNNN.json`) for each victim in a single batch. The batch uses the `remove_objects` operation of the backend. The batch runs the durability barrier of the backend once instead of per file. The file backend runs one `fsync`. S3 runs no operation. A failure in this step is not propagated as an error to the caller. The index is already committed. Otherwise, the caller would believe that the purge failed and retry it on a state that no longer matches.

### Tail protection

`purge_binlogs` refuses to delete the current tail file, which is the most recent `binlog.NNNNNN` in `binlog.index`. Emptying storage would erase the resume position. The next `fetch` or `pull` would have nothing to anchor to. The next run would stream again from the earliest retained binlog of the source.

To clear an archive fully, use the storage-level deletion path instead of `purge_binlogs`. Delete the directory, drop the bucket prefix, or apply an S3 lifecycle policy. Stop the server first.

### Failure modes and recovery

`purge_binlogs` produces one of three response statuses:

* `status: "success"`: All three steps completed. Storage is consistent. `result` lists the deleted files.

* `status: "error"`: The mode raised an error before step 2, the index commit. Storage is unchanged. The error message identifies the cause. See step 1 for the enumerated cases.

* `status: "warning"`: Step 2 succeeded, and step 3 partially or fully failed. `result` lists the deleted files. The underlying backend error appears in `message`. The storage is in a partial state. `binlog.index` no longer references the leftover files. Their payload or metadata objects still exist on disk or in the bucket. The startup validators detect that state on the next `fetch`, `pull`, `list`, `search_by_timestamp`, `search_by_gtid_set`, or `purge_binlogs` run. The validators refuse to open the storage. Recovery is manual. Delete the leftover files named in `result`, with the corresponding `.json` sidecars. Then restart the server.

### Concurrency requirements

Run `purge_binlogs` only when no `fetch` or `pull` process is writing to the same storage. The mode rewrites `binlog.index` from the current set of stored files. A concurrent writer against the same storage rewrites the same file when the writer rotates to the next binlog. Without a cross-process lock, the two writers race. The update of the losing writer is lost. The archive is left inconsistent.

The constraint is scoped to a single storage. The `storage.uri` identifies a storage: an absolute filesystem path for the `file` backend, or the bucket-and-prefix pair for the `s3` backend. A separate server instance that writes to a different `storage.uri` is unaffected by `purge_binlogs` against this storage. That instance can keep running, even on the same host. See [Safe-deletion rules](operations.md#safe-deletion-rules) for the operational rule.

## Search, list, and purge response format

The `search_by_timestamp`, `search_by_gtid_set`, [`list`](#list-mode), and [`purge_binlogs`](#purge_binlogs-mode) commands emit JSON on stdout. The JSON wraps a top-level object with one of three `status` values:

* `status: "success"`: The command completed normally. `result` contains the file metadata that the command returns. For `list` against an empty storage, `result` is an empty array.

* `status: "error"`: The command failed before any storage change. `message` carries the error text. `result` is absent or empty.

* `status: "warning"`: Only `purge_binlogs` produces this status. Step 2, the index rewrite, succeeded. Step 3, the payload and metadata deletion, partially or fully failed. `result` lists the metadata of every file that the command tried to delete. `message` carries the underlying backend error. Storage is in a partial state. See [`purge_binlogs` failure modes and recovery](#failure-modes-and-recovery).

A success or warning result usually contains a list of binlog file entries. Each entry uses the same schema as the [metadata JSON schema](#metadata-json-schema). Each entry contains the following fields:

* `name`

* `size`

* `uri`

* `min_timestamp`

* `max_timestamp`

* `previous_gtids`

* `added_gtids`

* `encryption` (optional field, present when storage has encryption metadata)
