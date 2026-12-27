<template>
  <div class="pb-5">
    <h2>{{ database }}</h2>
  </div>

  <div class="pb-5">
    <v-alert border="start" variant="text" density="compact">
      <p>
        Dumper uses <Chip :items="utility" /> to create a snapshot for a
        {{ database }} keyspace and archives
        files from the matching snapshot directories as <code>.tar.gz</code>.
        Install <code>nodetool</code> on the node and Bash, <code>find</code>,
        and <code>tar</code> on the SSH host.
      </p>
      <p>
        Set <code>data_dir</code> to the directory containing the keyspace
        directories, for example <code>/var/lib/scylla/data</code>. The SSH
        user must be able to read snapshot files and write to
        <code>dir_remote</code>.
      </p>
      <p>
        The generator exports <code>DESC KEYSPACE</code> to a CQL file, takes
        a tagged snapshot with <code>nodetool</code>, and archives that schema
        file plus the selected snapshot SSTables. The tag and archive filename
        use the generated dump name.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <v-alert variant="text" type="warning" density="compact">
      <p>
        This creates an archive for one node, not a coordinated cluster-wide
        backup. Back up every required node separately, or use ScyllaDB
        Manager or the supported native backup workflow. The generated
        <code>DESC KEYSPACE</code> file is not ScyllaDB's recommended full
        schema, roles, permissions and service-level backup:
        <code>DESC SCHEMA WITH INTERNALS AND PASSWORDS</code> requires a
        superuser and a compatible recent <code>cqlsh</code>. Make that
        recommended schema backup separately before production recovery.
      </p>
      <p>
        Table selection runs a separate snapshot command for each table with
        the same tag. Verify this works with your ScyllaDB version before
        relying on it. Snapshot and archive completeness are not verified by
        the driver.
      </p>
      <p>
        The CQL username and password are included in the shell command; use
        test credentials only and protect generated command logs. The
        <code>nodetool</code> command uses its local configuration and does
        not receive the CQL credentials or port.
      </p>
      <p>
        Use unique snapshot names, and use simple keyspace names, table names,
        paths and dump names without spaces or shell metacharacters: these
        values are inserted into shell commands without escaping.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <v-alert border="start" variant="text" density="compact">
      <p>
        With Docker enabled, the configured Docker command prefixes the
        <code>cqlsh</code> schema export and snapshot commands. Archiving runs
        on the SSH host, so mount the data directory on the host and point
        <code>data_dir</code> to the directory containing the keyspaces. When
        mounting <code>/var/lib/scylla</code>, this is its
        <code>data</code> subdirectory.         Snapshot cleanup, when enabled, also runs through the configured
        Docker command. Archive creation and removal of the temporary schema
        file run on the SSH host.
      </p>
      <p>
        The Docker example below uses the whole keyspace and
        <code>remove_dump: false</code>, leaving the snapshot and schema file
        in place. The archive is created on the host from the mounted data
        directory. With <code>remove_dump: false</code>, Dumper leaves the
        snapshot and temporary schema file; clear the snapshot inside the
        container after verifying the archive with
        <code>sudo docker compose --file /tmp/dumper-test/scylladb/compose.yaml exec -T scylladb nodetool clearsnapshot -t &lt;tag&gt; &lt;keyspace&gt;</code>,
        and remove the schema file from the host when it is no longer needed.
        If enabled,
        <code>clearsnapshot</code> is run through the configured Docker
        command, while the schema-file removal is host-side. Docker backup
        and restore have not been verified end to end.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <h2>Config keys</h2>
    <Chip :items="['driver: ' + driver]" />
    <List :items="configKeys" />
  </div>

  <div class="pb-5">
    <YamlViewer :configObject="yamlConfig" />
  </div>

  <div class="pb-5">
    <BackupCommand title="ScyllaDB keyspace snapshot backup command" :command="backupCommand">
      <template #description>
        <p>
          Native example for keyspace scylladb_test on localhost:9043, using
          CQL credentials cassandra / CHANGE_ME, data_dir
          /var/lib/scylla/data and snapshot tag scylladb_scylladb_test.
          The tag and filenames are illustrative; Dumper derives them from
          its configured dump-name template.
        </p>
      </template>
      <template #notes>
        <p>
          This command archives the CQL output and SSTables from the selected
          tag into /tmp/dumps/scylladb_scylladb_test.tar.gz, then clears the
          snapshot and removes the temporary CQL file because remove_dump is
          true. It does not remove the archive in this command.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <RestoreDatabase :items="restoreDatabase" />
    <p>
      Extract the archive and inspect its contents. Apply the schema CQL to
      the target first; for production, use the separately created
      <code>DESC SCHEMA WITH INTERNALS AND PASSWORDS</code> backup rather than
      relying only on the generator's <code>DESC KEYSPACE</code> export.
      ScyllaDB's documented load-and-stream procedure requires truncating
      existing table data before restoring, then copying that table's
      SSTables into its <code>upload</code> directory and running
      <code>nodetool refresh &lt;keyspace&gt; &lt;table&gt; --load-and-stream</code>.
      Repeat for each restored base table; do not restore materialized-view
      or secondary-index SSTables with this procedure.
    </p>
    <p>
      The example refresh command assumes the schema exists, the selected
      table's SSTables have been staged in its upload directory, and existing
      rows were truncated. A single node's snapshot is not a coordinated
      cluster backup. Select a restore method appropriate for the topology:
      direct in-place restore requires the identical vnode cluster and
      same-node backup, while load-and-stream supports topology changes.
      Test recovery on a disposable cluster first.
    </p>
    <p>
      <a href="https://docs.scylladb.com/manual/stable/operating-scylla/procedures/backup-restore/restore.html">
        ScyllaDB restore documentation
      </a>
      and
      <a href="https://docs.scylladb.com/manual/stable/operating-scylla/procedures/backup-restore/backup.html">
        backup documentation
      </a>.
    </p>
  </div>
</template>

<script>
import BackupCommand from "@/components/BackupCommand.vue";
import RestoreDatabase from "@/components/RestoreDatabase.vue";

export default {
  components: { BackupCommand, RestoreDatabase },
  data() {
    const configBase = {
      name: "scylladb_test",
      driver: "scylladb",
      user: "cassandra",
      password: "CHANGE_ME",
      port: 9043,
      server: "srv-scylla",
      format: "tar",
      dir_remote: "/tmp/dumps",
      storages: ["local"],
      remove_dump: true,
      options: {
        data_dir: "/var/lib/scylla/data",
        host: "127.0.0.1",
      },
    };

    return {
      driver: "scylladb",
      database: "ScyllaDB",
      utility: ["nodetool"],
      backupCommand: String.raw`cqlsh 127.0.0.1 9043 --execute "DESC KEYSPACE scylladb_test" \
  --user "cassandra" --password "CHANGE_ME" --keyspace "scylladb_test" \
  > /tmp/dumps/db_schema_scylladb_scylladb_test.cql && \
nodetool snapshot -t scylladb_scylladb_test scylladb_test && \
tar -czf /tmp/dumps/scylladb_scylladb_test.tar.gz \
  /tmp/dumps/db_schema_scylladb_scylladb_test.cql \
  -C /var/lib/scylla/data --files-from <(cd /var/lib/scylla/data && \
  find scylladb_test -type f -path "*/snapshots/scylladb_scylladb_test/*") && \
nodetool clearsnapshot -t scylladb_scylladb_test scylladb_test && \
rm /tmp/dumps/db_schema_scylladb_scylladb_test.cql`,
      restoreDatabase: [
        {
          title: "Restore one table after recreating its schema, truncating old data, and staging its SSTables in the table upload directory:",
          value: "nodetool refresh scylladb_test filler_data_1 --load-and-stream",
        },
      ],
      configKeys: [
        { key: "title", value: "Human-readable database name", type: "string", required: false },
        { key: "name", value: "ScyllaDB keyspace name", type: "string", required: true },
        { key: "user", value: "CQL username used by cqlsh for schema export", type: "string", required: false },
        { key: "password", value: "CQL password used by cqlsh for schema export", type: "string", required: false },
        { key: "port", value: "CQL native transport port used by cqlsh; nodetool uses local configuration", type: "integer", required: false },
        { key: "server", value: "SSH server key from the servers section", type: "string", required: true },
        { key: "driver", value: "Set to scylladb", type: "string", required: true },
        { key: "format", value: "Set to tar; output is a .tar.gz archive", type: "string", required: true },
        { key: "dir_remote", value: "Archive directory on the SSH host; inherits global settings", type: "string", required: false },
        { key: "storages", value: "Storage keys; inherits global settings when omitted", type: "array", required: false },
        { key: "remove_dump", value: "After archiving, run nodetool clearsnapshot and remove the temporary CQL schema file; archive remains. With Docker, clearsnapshot uses the configured Docker command and schema cleanup runs on the SSH host", type: "boolean", required: false },
        { key: "archive", value: "Archive older dumps according to global settings", type: "boolean", required: false },
        { key: "docker", value: "Prefix the first snapshot command with a Docker command", type: "object", required: false, info: { link: "#/docker" } },
        { key: "encrypt", value: "Encrypt the archive", type: "object", required: false, info: { link: "#/crypt/database" } },
        { key: "shell", value: "Run shell commands before or after backup", type: "object", required: false, info: { link: "#/shell" } },
        {
          key: "options",
          value: "ScyllaDB snapshot settings",
          type: "object",
          required: true,
          sub: [
            { key: "source", value: "nodetool command or path; cqlsh remains the fixed schema-export command", type: "string", required: false },
            { key: "host", value: "CQL host used by cqlsh; defaults to 127.0.0.1", type: "string", required: false },
            { key: "ssl", value: "Enable cqlsh TLS with --ssl", type: "boolean", required: false },
            { key: "data_dir", value: "Host directory containing the keyspace directories", type: "string", required: true },
            { key: "inc_tables", value: "Table names to snapshot; omit for the entire keyspace", type: "array", required: false },
          ],
        },
      ],
      yamlConfig: [
        {
          title: "Default",
          value: { databases: { scylladb: { ...configBase } } },
        },
        {
          title: "Tables",
          value: {
            databases: {
              scylladb: {
                ...configBase,
                options: { ...configBase.options, inc_tables: ["events", "users"] },
              },
            },
          },
        },
        {
          title: "Custom nodetool",
          value: {
            databases: {
              scylladb: {
                ...configBase,
                options: { ...configBase.options, source: "/usr/bin/nodetool" },
              },
            },
          },
        },
        {
          title: "archive",
          value: { databases: { scylladb: { ...configBase, archive: true } } },
        },
        {
          title: "docker",
          value: {
            databases: {
              scylladb: {
                ...configBase,
                remove_dump: false,
                options: {
                  ...configBase.options,
                  data_dir: "/tmp/scylla-data/data",
                  host: "127.0.0.1",
                },
                docker: {
                  enabled: true,
                  command: "sudo docker compose --file /tmp/dumper-test/scylladb/compose.yaml exec -T scylladb",
                },
              },
            },
          },
        },
        {
          title: "shell",
          value: {
            databases: {
              scylladb: {
                ...configBase,
                shell: {
                  enabled: true,
                  before: 'echo "Starting ScyllaDB backup"',
                  after: 'echo "ScyllaDB backup completed"',
                },
              },
            },
          },
        },
        {
          title: "encrypt",
          value: {
            databases: {
              scylladb: {
                ...configBase,
                encrypt: { enabled: true, type: "aes", password: "CHANGE_ME" },
              },
            },
          },
        },
        {
          title: "All",
          value: {
            databases: {
              scylladb: {
                ...configBase,
                archive: true,
                remove_dump: false,
                options: {
                  ...configBase.options,
                  data_dir: "/tmp/scylla-data/data",
                  host: "127.0.0.1",
                },
                docker: {
                  enabled: true,
                  command: "sudo docker compose --file /tmp/dumper-test/scylladb/compose.yaml exec -T scylladb",
                },
                shell: {
                  enabled: true,
                  before: 'echo "Starting ScyllaDB backup"',
                  after: 'echo "ScyllaDB backup completed"',
                },
                encrypt: { enabled: true, type: "aes", password: "CHANGE_ME" },
              },
            },
          },
        },
        {
          title: "disabled",
          value: {
            databases: {
              scylladb: {
                ...configBase,
                archive: false,
                docker: { enabled: false },
                shell: { enabled: false },
                encrypt: { enabled: false },
              },
            },
          },
        },
      ],
    };
  },
};
</script>
