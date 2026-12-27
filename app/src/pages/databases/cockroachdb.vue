<template>
  <div class="pb-5">
    <h2>{{ database }}</h2>
  </div>

  <div class="pb-5">
    <v-alert border="start" variant="text" density="compact">
      <p>
        Dumper uses <Chip :items="utility" /> with CockroachDB's
        <code>BACKUP</code> statement and stores a backup collection in
        <code>nodelocal</code>. It archives the collection as
        <code>.tar.gz</code>.
      </p>
      <p>
        The output is always archived, regardless of the archive flag. By
        default, BACKUP covers the full cluster; set backup_full_cluster to
        false to back up the named database or its inc_tables list.
      </p>
      <p>
        Install the CockroachDB CLI and <code>tar</code> where their respective
        commands run. The SQL user needs the privileges required by CockroachDB
        for the selected backup.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <v-alert variant="text" type="warning" density="compact">
      <p>
        If Docker is enabled, the configured Docker command runs
        <code>cockroach sql</code> inside the container; the subsequent
        <code>tar</code> and cleanup commands run on the SSH host. Bind-mount
        the container's external I/O directory to the host path in
        <code>data_dir</code>. The host and container must each be able to
        access the appropriate paths.
      </p>
      <p>
        <code>insecure: true</code> disables connection security and is only
        suitable for disposable test clusters. Database <code>password</code>
        is not passed to the CockroachDB CLI by this driver.
      </p>
      <p>
        The generator does not prevent reuse of an existing collection. With
        <code>remove_dump: true</code>, it recursively removes the collection
        directory after archiving. Never point it at valuable existing data.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <v-alert border="start" variant="text" density="compact">
      <p>
        This configuration describes a single-node setup.
        <code>shard</code> identifies the node used by the
        <code>nodelocal</code> URI, not a SQL port or a table shard.
      </p>
      <p>
        <code>data_dir</code> must point to the node's external I/O directory.
        CockroachDB must be able to write to it, and the SSH user must be able
        to read the collection and create the archive in
        <code>dir_remote</code>. Use a unique dump name on each run.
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
    <BackupCommand :command="backupCommand">
      <template #description>
        <p>
          This native, single-node example matches the default configuration
          below: SQL connects to 127.0.0.1:26257 as root in insecure test mode.
          The full-cluster backup uses a point in time 10 seconds in the past.
          The collection name is an example generated from the dump filename
          template; use a unique name for each run.
        </p>
      </template>
      <template #notes>
        <p>
          nodelocal://1 is relative to node 1's external I/O directory,
          /var/lib/cockroach/extern. The archive is written to
          /tmp/dumper-backups/srv-cockroach_app.tar.gz. Both directories must
          already exist with the required permissions. With remove_dump enabled,
          the collection is removed only after successful archiving; the archive
          remains for subsequent processing.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <RestoreDatabase :items="restoreDatabase" />
    <p>
      Extract the archive into the target node's external I/O directory,
      retaining the collection directory. Use the full-cluster restore command
      for the default backup, or the database command for a database-scoped
      backup. Restore into an appropriate test cluster first and consult the
      CockroachDB documentation for version compatibility, licensing,
      privileges, and name conflicts.
    </p>
    <p>
      <a href="https://www.cockroachlabs.com/docs/stable/restore"
        >CockroachDB RESTORE documentation</a
      >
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
      name: "app",
      driver: "cockroachdb",
      server: "srv-cockroach",
      user: "root",
      port: "26257",
      format: "tar",
      dir_remote: "/tmp/dumper-backups",
      storages: ["local"],
      remove_dump: true,
      options: {
        data_dir: "/var/lib/cockroach/extern",
        host: "127.0.0.1",
        insecure: true,
        backup_full_cluster: true,
        shard: "1",
        system_time: "10s",
      },
    };

    return {
      driver: "cockroachdb",
      database: "CockroachDB",
      utility: ["cockroach"],
      backupCommand: String.raw`cockroach sql \
  --execute="BACKUP INTO 'nodelocal://1/srv-cockroach_app' AS OF SYSTEM TIME '-10s'" \
  --user="root" --host="127.0.0.1" --port="26257" --insecure >/dev/null && \
tar -czf /tmp/dumper-backups/srv-cockroach_app.tar.gz \
  -C /var/lib/cockroach/extern srv-cockroach_app && \
rm -rf /var/lib/cockroach/extern/srv-cockroach_app`,
      restoreDatabase: [
        {
          title: "Restore the default full-cluster backup into a new cluster",
          value: "RESTORE FROM LATEST IN 'nodelocal://1/srv-cockroach_app';",
        },
        {
          title:
            "Use this command to restore a database backup after extracting the collection",
          value:
            "RESTORE DATABASE app FROM LATEST IN 'nodelocal://1/collection';",
        },
      ],
      configKeys: [
        {
          key: "title",
          value: "Human-readable database name",
          type: "string",
          required: false,
        },
        {
          key: "name",
          value:
            "Database name; the driver uses it for database and table backups when full-cluster mode is disabled",
          type: "string",
          required: false,
        },
        {
          key: "server",
          value: "Server key from the servers section",
          type: "string",
          required: true,
        },
        {
          key: "driver",
          value: "Set to cockroachdb",
          type: "string",
          required: true,
        },
        {
          key: "format",
          value: "Set to tar; output is a .tar.gz archive",
          type: "string",
          required: true,
        },
        {
          key: "user",
          value: "SQL user passed to cockroach sql",
          type: "string",
          required: false,
        },
        {
          key: "port",
          value:
            "SQL port; driver default 26257. Passed only when url is empty and host is explicitly set",
          type: "string",
          required: false,
        },
        {
          key: "dir_remote",
          value: "Directory on the SSH host for the resulting archive",
          type: "string",
          required: false,
        },
        {
          key: "storages",
          value: "Storage keys; inherits global settings when omitted",
          type: "array",
          required: false,
        },
        {
          key: "remove_dump",
          value:
            "Remove the collection after archiving and the remote archive after processing; inherits global settings",
          type: "boolean",
          required: false,
        },
        {
          key: "docker",
          value: "Run the CockroachDB CLI through a Docker command",
          type: "object",
          required: false,
          info: { link: "#/docker" },
        },
        {
          key: "encrypt",
          value: "Encrypt the backup",
          type: "object",
          required: false,
          info: { link: "#/crypt/database" },
        },
        {
          key: "shell",
          value: "Run shell scripts before or after backup",
          type: "object",
          required: false,
          info: { link: "#/shell" },
        },
        {
          key: "options",
          value: "CockroachDB backup and connection settings",
          type: "object",
          required: true,
          sub: [
            {
              key: "source",
              value: "CockroachDB CLI command; defaults to cockroach",
              type: "string",
              required: false,
            },
            {
              key: "data_dir",
              value: "External I/O directory on the SSH host",
              type: "string",
              required: true,
            },
            {
              key: "backup_full_cluster",
              value:
                "Back up the full cluster when true or omitted; false selects the named database or inc_tables",
              type: "boolean",
              required: false,
            },
            {
              key: "inc_tables",
              value:
                "Table names within the named database; used only when backup_full_cluster is false. Omitted means the entire database",
              type: "array",
              required: false,
            },
            {
              key: "shard",
              value: "Node ID in the nodelocal URI; default 1",
              type: "string",
              required: false,
            },
            {
              key: "system_time",
              value:
                "Look-back interval for AS OF SYSTEM TIME; default 10s; omit the leading minus sign",
              type: "string",
              required: false,
            },
            {
              key: "url",
              value:
                "CockroachDB connection URL; when set, host and port are not passed",
              type: "string",
              required: false,
            },
            {
              key: "host",
              value:
                "SQL host name or IP without a URL scheme; explicitly set it when using port",
              type: "string",
              required: false,
            },
            {
              key: "insecure",
              value:
                "Disable TLS and authentication; default false, test use only",
              type: "boolean",
              required: false,
            },
            {
              key: "certs_dir",
              value: "Directory containing CockroachDB client certificates",
              type: "string",
              required: false,
            },
            {
              key: "cert_principal_map",
              value: "Certificate-to-database principal mapping",
              type: "string",
              required: false,
            },
            {
              key: "oauth_issuer",
              value: "OAuth issuer URL",
              type: "string",
              required: false,
            },
            {
              key: "oauth_client_id",
              value: "OAuth client ID",
              type: "string",
              required: false,
            },
            {
              key: "oauth_scope",
              value: "OAuth scope",
              type: "string",
              required: false,
            },
          ],
        },
      ],
      yamlConfig: [
        {
          title: "Default",
          value: {
            databases: {
              cockroachdb: {
                ...configBase,
              },
            },
          },
        },
        {
          title: "TLS with client certificates",
          value: {
            databases: {
              cockroachdb: {
                name: "app",
                driver: "cockroachdb",
                server: "srv-cockroach",
                user: "backup_user",
                port: "26257",
                format: "tar",
                dir_remote: "/var/backups/dumper",
                storages: ["local"],
                options: {
                  data_dir: "/var/lib/cockroach/extern",
                  host: "db.example.com",
                  certs_dir: "/etc/cockroach/certs",
                  backup_full_cluster: true,
                  shard: "1",
                },
              },
            },
          },
        },
        {
          title: "options",
          value: {
            databases: {
              cockroachdb: {
                ...configBase,
                options: {
                  ...configBase.options,
                  shard: "1",
                  system_time: "30s",
                },
              },
            },
          },
        },
        {
          title: "docker",
          value: {
            databases: {
              cockroachdb: {
                ...configBase,
                docker: {
                  enabled: true,
                  command: "docker exec -i cockroach-node",
                },
              },
            },
          },
        },
        {
          title: "shell",
          value: {
            databases: {
              cockroachdb: {
                ...configBase,
                shell: {
                  enabled: true,
                  before: 'echo "Starting CockroachDB backup"',
                  after: 'echo "CockroachDB backup completed"',
                },
              },
            },
          },
        },
        {
          title: "encrypt",
          value: {
            databases: {
              cockroachdb: {
                ...configBase,
                encrypt: {
                  enabled: true,
                  type: "aes",
                  password: "CHANGE_ME",
                },
              },
            },
          },
        },
        {
          title: "All",
          value: {
            databases: {
              cockroachdb: {
                ...configBase,
                docker: {
                  enabled: true,
                  command: "docker exec -i cockroach-node",
                },
                shell: {
                  enabled: true,
                  before: 'echo "Starting CockroachDB backup"',
                  after: 'echo "CockroachDB backup completed"',
                },
                encrypt: {
                  enabled: true,
                  type: "aes",
                  password: "CHANGE_ME",
                },
              },
            },
          },
        },
        {
          title: "disabled",
          value: {
            databases: {
              cockroachdb: {
                ...configBase,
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
