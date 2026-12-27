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
    </v-alert>
  </div>

  <div class="pb-5">
    <v-alert variant="text" type="warning" density="compact">
      <p>
        This creates an archive for one node, not a coordinated cluster-wide
        backup. Back up the required nodes separately. The driver does not
        explicitly export the schema; save it separately and test restores.
      </p>
      <p>
        Table selection runs a separate snapshot command for each table with
        the same tag. Verify this works with your ScyllaDB version before
        relying on it. Snapshot and archive completeness are not verified by
        the driver.
      </p>
      <p>
        Use unique snapshot names, and use simple keyspace names, table names,
        paths and dump names without spaces or shell metacharacters: these
        values are inserted into shell commands without escaping. Database
        port, user and password settings are not passed to
        <code>nodetool</code>.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <v-alert border="start" variant="text" density="compact">
      <p>
        With Docker enabled, the configured Docker command prefixes the first
        snapshot command. Archiving runs on the SSH host, so mount the data
        directory on the host and point <code>data_dir</code> to the directory
        containing the keyspaces. When mounting <code>/var/lib/scylla</code>,
        this is its <code>data</code> subdirectory. Any subsequent snapshot
        commands and <code>clearsnapshot</code> run on the host, not in the
        container.
      </p>
      <p>
        The Docker example below uses the whole keyspace and
        <code>remove_dump: false</code>, leaving the snapshot in place. Clean
        it up separately using <code>nodetool clearsnapshot</code> inside the
        container after verifying the backup. Docker backup and restore have
        not been verified end to end.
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
    <RestoreDatabase :items="restoreDatabase" />
    <p>
      Restore the schema separately and follow ScyllaDB's procedure for your
      topology, ScyllaDB version and backup. A snapshot from one node alone is
      not necessarily a complete cluster backup. Verify the procedure on a
      disposable cluster before using it for recovery. Restoring may require
      additional steps, including truncation or repair, depending on the
      selected procedure.
    </p>
    <p>
      <a href="https://docs.scylladb.com/manual/stable/operating-scylla/procedures/backup-restore/restore.html">
        ScyllaDB restore documentation
      </a>
    </p>
  </div>
</template>

<script>
import RestoreDatabase from "@/components/RestoreDatabase.vue";

export default {
  components: { RestoreDatabase },
  data() {
    const configBase = {
      name: "app",
      driver: "scylladb",
      server: "srv-scylla",
      format: "tar",
      dir_remote: "/var/backups/dumper",
      storages: ["local"],
      remove_dump: true,
      options: {
        data_dir: "/var/lib/scylla/data",
      },
    };

    return {
      driver: "scylladb",
      database: "ScyllaDB",
      utility: ["nodetool"],
      restoreDatabase: [
        {
          title: "For the load-and-stream procedure, run this after preparing the schema and placing the table SSTables in its upload directory:",
          value: "nodetool refresh app events --load-and-stream",
        },
      ],
      configKeys: [
        { key: "title", value: "Human-readable database name", type: "string", required: false },
        { key: "name", value: "ScyllaDB keyspace name", type: "string", required: true },
        { key: "server", value: "SSH server key from the servers section", type: "string", required: true },
        { key: "driver", value: "Set to scylladb", type: "string", required: true },
        { key: "format", value: "Set to tar; output is a .tar.gz archive", type: "string", required: true },
        { key: "dir_remote", value: "Archive directory on the SSH host; inherits global settings", type: "string", required: false },
        { key: "storages", value: "Storage keys; inherits global settings when omitted", type: "array", required: false },
        { key: "remove_dump", value: "After archiving, clear the snapshot and remove the remote archive after processing; inherits global settings", type: "boolean", required: false },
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
            { key: "source", value: "nodetool command or path; defaults to nodetool", type: "string", required: false },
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
                options: { data_dir: "/tmp/scylla-data/data" },
                docker: { enabled: true, command: "docker exec -i scylla-node" },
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
                options: { data_dir: "/tmp/scylla-data/data" },
                docker: { enabled: true, command: "docker exec -i scylla-node" },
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
