<template>
  <div class="pb-5">
    <h2>{{ database }}</h2>
  </div>

  <div class="pb-5">
    <v-alert border="start" variant="text" density="compact">
      <p>
        Dumper uses <Chip :items="utility" /> to create a logical SQL dump of
        one MariaDB database. Install a compatible
        <code>mariadb-dump</code> client where the command runs and use an
        account with the required backup privileges.
      </p>
      <p>
        With <code>archive: false</code>, the output is <code>.sql</code>. With
        <code>archive: true</code>, Dumper pipes the SQL stream through
        <code>gzip</code> and creates <code>.sql.gz</code>; this is not a tar
        archive.
      </p>
      <p>
        The generator passes the database name directly to
        <code>mariadb-dump</code>, without <code>--databases</code>. Create the
        target database before restoring a dump.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <v-alert variant="text" type="warning" density="compact">
      <p>
        The generated command does not add <code>--single-transaction</code>,
        <code>--routines</code> or <code>--events</code>. Consistency and
        locking depend on client defaults, option files and table engines;
        validate them for your workload. Stored routines and events are not
        explicitly included. Triggers are included with their tables by
        <code>mariadb-dump</code>.
      </p>
      <p>
        The compressed command uses a pipeline without <code>pipefail</code>. A
        successful gzip status alone does not prove that
        <code>mariadb-dump</code> completed successfully. Review errors and
        verify the dump and a restore.
      </p>
      <p>
        MariaDB 11.0 and newer dump clients emit a sandbox-mode directive. Older
        MariaDB command-line clients and the MySQL <code>mysql</code>
        client cannot interpret it; restore with a compatible MariaDB client and
        test cross-version imports.
      </p>
      <p>
        The username, password and other values are inserted into a shell
        command without robust quoting. The password is passed as
        <code>-pPASSWORD</code>; protect configuration and command logs, and
        avoid shell metacharacters in these values.
      </p>
      <p>
        With Docker enabled, <code>mariadb-dump</code> and optional
        <code>gzip</code> run inside the container. Output redirection is on the
        SSH host. Dumper creates the configured remote dump directory there; the
        SSH user must be able to write to it. The directory does not need to be
        mounted into the container.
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
    <p>
      <code>inc_tables</code> includes only the named tables. If it is set,
      <code>exc_tables</code> is ignored; omit <code>inc_tables</code> to use
      exclusions. Exclusions are passed as
      <code>--ignore-table=database.table</code>. With no effective table
      filter, the dump contains the whole selected database. Filtered dumps also
      require an existing target database when restored. An empty
      <code>inc_tables</code> list suppresses <code>exc_tables</code> and
      results in a full-database dump.
    </p>
  </div>

  <div class="pb-5">
    <BackupCommand
      title="MariaDB SQL backup command"
      :command="backupCommandSql"
    >
      <template #description>
        <p>
          Native example for database mydb on 127.0.0.1:3306, with
          <code>archive: false</code> and no table filters. The configured
          remote directory is /tmp/dumps; dev_mydb is an illustrative dump
          filename.
        </p>
      </template>
      <template #notes>
        <p>
          This creates a plain SQL file, not a tar archive. The command uses the
          configured user and password directly as command-line options.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <BackupCommand
      title="MariaDB compressed SQL backup command"
      :command="backupCommandGzip"
    >
      <template #description>
        <p>
          With <code>archive: true</code>, the same SQL dump is piped through
          gzip and written to /tmp/dumps/dev_mydb.sql.gz. The pipeline matches
          the generator and does not enable <code>pipefail</code>.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <RestoreDatabase :items="restoreDatabase" />
    <p>
      The dump command does not pass <code>--databases</code>, so create the
      destination database first. Restore into an isolated database when
      possible: the SQL may replace existing table definitions or data. For a
      filtered dump, only the selected tables are present.
    </p>
    <p>
      Use a MariaDB client compatible with the dump's version, especially for
      dumps produced by MariaDB 11.0 or newer. See the official
      <a
        href="https://mariadb.com/docs/server/clients-and-utilities/backup-restore-and-import-clients/mariadb-dump"
      >
        mariadb-dump documentation </a
      >.
    </p>
  </div>
</template>

<script>
import BackupCommand from "@/components/BackupCommand.vue";
import RestoreDatabase from "@/components/RestoreDatabase.vue";

export default {
  components: { BackupCommand, RestoreDatabase },
  data() {
    return {
      driver: "mariadb",
      database: "MariaDB",
      utility: ["mariadb-dump"],
      backupCommandSql: String.raw`mariadb-dump -umyuser -pCHANGE_ME -h127.0.0.1 -P3306 mydb \
  > /tmp/dumps/dev_mydb.sql`,
      backupCommandGzip: String.raw`mariadb-dump -umyuser -pCHANGE_ME -h127.0.0.1 -P3306 mydb \
  | gzip > /tmp/dumps/dev_mydb.sql.gz`,
      configKeys: [
        {
          key: "title",
          value: "Human-readable database name",
          type: "string",
          required: false,
          info: { text: "", link: "" },
        },
        {
          key: "name",
          value: "Database name (by default, the key name)",
          type: "string",
          required: true,
          info: { text: "", link: "" },
        },
        {
          key: "user",
          value: "Database username",
          type: "string",
          required: true,
          info: { text: "", link: "" },
        },
        {
          key: "password",
          value: "Database user's password",
          type: "string",
          required: true,
          info: { text: "", link: "" },
        },
        {
          key: "server",
          value: "The link to the server from the servers section list",
          type: "string",
          required: true,
          info: { text: "", link: "" },
        },
        {
          key: "port",
          value: "Database connection port",
          type: "integer",
          required: true,
          info: { text: "", link: "" },
        },
        {
          key: "driver",
          value: "Driver database",
          type: "string",
          required: true,
          info: { text: "", link: "" },
        },
        {
          key: "format",
          value: "Database dump format",
          type: "string",
          required: true,
          info: { text: 'Format list: "sql"', link: "" },
        },
        {
          key: "archive",
          value:
            "Compress the SQL stream with gzip to .sql.gz; otherwise produce .sql",
          type: "boolean",
          required: false,
          info: { text: "", link: "" },
        },
        {
          key: "remove_dump",
          value:
            "Remove the final remote dump after successful retrieval according to the cleanup policy; no intermediate file is created",
          type: "boolean",
          required: false,
          info: { text: "", link: "" },
        },
        {
          key: "storages",
          value: "Storage list when the dump need to upload",
          type: "array",
          required: true,
          info: {
            text: "(Not required if storage set up in global setting)",
            link: "",
          },
        },
        {
          key: "encrypt",
          value: "Encrypt database",
          type: "object",
          required: false,
          info: { text: "", link: "#/crypt/database" },
        },
        {
          key: "shell",
          value: "Run shell scrypt",
          type: "object",
          required: false,
          info: { text: "", link: "#/shell" },
        },
        {
          key: "docker",
          value: "Create dump in docker",
          type: "object",
          required: false,
          info: { text: "", link: "#/docker" },
        },
        {
          key: "options",
          value: "Additional options for the database",
          type: "object",
          required: false,
          info: { text: "", link: "" },
          sub: [
            {
              key: "host",
              value:
                "MariaDB hostname or IP without a URI scheme or port; defaults to 127.0.0.1",
              type: "string",
              required: false,
            },
            {
              key: "source",
              value: "Path or command name for mariadb-dump",
              type: "string",
              required: false,
            },
            {
              key: "inc_tables",
              value:
                "Include only these tables; takes precedence over exc_tables",
              type: "array",
              required: false,
            },
            {
              key: "exc_tables",
              value:
                "Exclude tables using --ignore-table=database.table; used when inc_tables is omitted",
              type: "array",
              required: false,
            },
          ],
        },
        {
          key: "dir_remote",
          value: "Dir remote for dumps",
          type: "string",
          required: false,
          info: {
            text: 'default value from global settings (if the default value is not set, then "./" is used.)',
            link: "",
          },
        },
      ],
      yamlConfig: [],
      restoreDatabase: [
        {
          title: "Create the destination database if it does not already exist",
          value:
            '$ mariadb -h 127.0.0.1 -P 3306 -u myuser -p -e "CREATE DATABASE mydb;"',
        },
        {
          title: "Restore the plain SQL dump into the existing database",
          value:
            "$ mariadb -h 127.0.0.1 -P 3306 -u myuser -p mydb < /tmp/dumps/dev_mydb.sql",
        },
        {
          title: "Decompress and restore the .sql.gz dump",
          value:
            "$ gzip -dc /tmp/dumps/dev_mydb.sql.gz > /tmp/dumps/dev_mydb.restore.sql && mariadb -h 127.0.0.1 -P 3306 -u myuser -p mydb < /tmp/dumps/dev_mydb.restore.sql",
        },
      ],
    };
  },
  computed: {
    configBase() {
      return {
        title: "My DB MariaDB",
        name: "mydb",
        user: "myuser",
        password: "CHANGE_ME",
        port: 3306,
        driver: this.driver,
        server: "srv-maria-db",
        format: "sql",
        archive: false,
        dir_remote: "/tmp/dumps",
        options: {
          host: "127.0.0.1",
        },
        storages: ["sftp", "local"],
        remove_dump: true,
      };
    },
  },
  mounted() {
    this.yamlConfig = [
      {
        title: "Default",
        value: {
          databases: {
            mysql_db: {
              ...this.configBase,
            },
          },
        },
      },
      {
        title: "archive",
        value: {
          databases: {
            mysql_db: {
              ...this.configBase,
              archive: true,
            },
          },
        },
      },
      {
        title: "docker",
        value: {
          databases: {
            mysql_db: {
              ...this.configBase,
              docker: {
                enabled: true,
                command:
                  "sudo docker compose --file=/tmp/dumper-test/mariadb/compose.yaml exec -T mariadb",
              },
            },
          },
        },
      },
      {
        title: "shell",
        value: {
          databases: {
            mysql_db: {
              ...this.configBase,
              shell: {
                enabled: true,
                after: 'echo "MariaDB backup completed"',
                before: 'echo "Starting MariaDB backup"',
              },
            },
          },
        },
      },
      {
        title: "encrypt",
        value: {
          databases: {
            mysql_db: {
              ...this.configBase,
              encrypt: {
                enabled: true,
                type: "aes",
                password: "123456",
              },
            },
          },
        },
      },
      {
        title: "include tables",
        value: {
          databases: {
            mysql_db: {
              ...this.configBase,
              options: {
                ...this.configBase.options,
                inc_tables: ["table_1", "table_2"],
              },
            },
          },
        },
      },
      {
        title: "exclude tables",
        value: {
          databases: {
            mysql_db: {
              ...this.configBase,
              options: {
                ...this.configBase.options,
                exc_tables: ["table_1", "table_2"],
              },
            },
          },
        },
      },
      {
        title: "All",
        value: {
          databases: {
            mysql_db: {
              ...this.configBase,
              archive: true,
              docker: {
                enabled: true,
                command:
                  "docker compose --file /var/www/docker-compose.yaml exec -T mariadb",
              },
              shell: {
                enabled: true,
                after: 'echo "MariaDB backup completed"',
                before: 'echo "Starting MariaDB backup"',
              },
              encrypt: {
                enabled: true,
                type: "aes",
                password: "123456",
              },
            },
          },
        },
      },
      {
        title: "disabled",
        value: {
          databases: {
            mysql_db: {
              ...this.configBase,
              archive: false,
              docker: {
                enabled: false,
              },
              shell: {
                enabled: false,
              },
              encrypt: {
                enabled: false,
              },
            },
          },
        },
      },
    ];
  },
};
</script>
