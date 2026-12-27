<template>
  <div class="pb-5">
    <h2>{{ database }}</h2>
  </div>

  <div class="pb-5">
    <v-alert border="start" variant="text" density="compact">
      <p>
        For InfluxDB 2.x, Dumper uses the <Chip :items="['influx']" /> utility.
        For InfluxDB 3 Core and Enterprise, it copies files from the local
        data directory.
      </p>
      <p>The final backup file will always be archived.</p>
    </v-alert>
  </div>

  <div class="pb-5">
    <v-alert variant="text" type="warning" density="compact">
      <p>
        The 3.x filesystem backup supports Core and Enterprise using the Parquet
        engine, not Enterprise's upgraded storage engine. All cluster and node
        directories must be available on the same filesystem and readable by
        the backup user. Back up during downtime or low load; recovery may not
        include writes after the latest included snapshot.
      </p>
      <p>
        The archive may contain license files; protect it accordingly. See the
        <a
          href="https://docs.influxdata.com/influxdb3/enterprise/admin/backup-restore/"
        >
          InfluxDB Enterprise backup documentation
        </a>
        for storage-engine requirements and backup consistency, or see the
        <a href="https://docs.influxdata.com/influxdb3/core/admin/backup-restore/">
          InfluxDB Core backup documentation
        </a>.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <v-alert variant="text" type="warning" density="compact">
      <p>
        If you are using docker, you must have a backup path similar to the path
        to the server.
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
      For InfluxDB 3 Enterprise with the Parquet engine, follow the
      <a
        href="https://docs.influxdata.com/influxdb3/enterprise/admin/backup-restore/#manual-restore-process"
      >
        manual restore instructions </a
      >. Restoring overwrites existing data; stop all cluster nodes before
      restoring.
    </p>
    <p>
      For Core, use the extracted backup directory as BACKUP_DIR and follow the
      <a href="https://docs.influxdata.com/influxdb3/core/admin/backup-restore/#manual-restore-process">
        Core manual restore instructions
      </a>.
    </p>
  </div>
</template>

<script>
import RestoreDatabase from "@/components/RestoreDatabase.vue";

export default {
  components: { RestoreDatabase },
  data() {
    return {
      driver: "influxdb",
      database: "Influx DB",
      snackbar: false,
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
          value: "Database name",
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
          info: { text: 'Format list: "tar"', link: "" },
        },
        {
          key: "token",
          value: "Token auth to database",
          type: "string",
          required: false,
          info: {
            text: "Required for version 2.x; not used for the 3.x filesystem backup",
            link: "",
          },
        },
        {
          key: "port",
          value: "Database connection port",
          type: "integer",
          required: false,
          info: { text: "For version 2.x", link: "" },
        },
        {
          key: "remove_dump",
          value: "Remove dump file after created (default true)",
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
              key: "source",
              value: "Full path to dump util",
              type: "string",
              required: false,
            },
            {
              key: "version",
              value: "InfluxDB version",
              type: "string",
              required: true,
              info: {
                text: "Use 2.x, v3.x.core for Core, or 3.x for Enterprise with the Parquet engine",
              },
            },
            {
              key: "org",
              value: "Organization name",
              type: "string",
              required: false,
              info: { text: "For version 2.x", link: "" },
            },
            {
              key: "org_id",
              value: "Organization ID",
              type: "string",
              required: false,
              info: { text: "For version 2.x", link: "" },
            },
            {
              key: "bucket",
              value: "Bucket name",
              type: "string",
              required: false,
              info: { text: "For version 2.x", link: "" },
            },
            {
              key: "bucket_id",
              value: "Bucket ID",
              type: "string",
              required: false,
              info: { text: "For version 2.x", link: "" },
            },
            {
              key: "skip-verify",
              value: "Skip the TLS certificate verification",
              type: "boolean",
              required: false,
              info: { text: "For version 2.x", link: "" },
            },
            {
              key: "start",
              value: "Start time range",
              type: "string",
              required: false,
              info: { text: "For version 2.x", link: "" },
            },
            {
              key: "end",
              value: "End time range",
              type: "string",
              required: false,
              info: { text: "For version 2.x", link: "" },
            },
            {
              key: "filter",
              value: "Filtered data",
              type: "string",
              required: false,
              info: { text: "For version 2.x" },
            },
            {
              key: "data_dir",
              value: "Root of the InfluxDB 3 data directory",
              type: "string",
              required: false,
              info: { text: "For version 3.x; defaults to ./ if omitted" },
            },
            {
              key: "node_id",
              value: "ID of the Core node whose files are copied",
              type: "string",
              required: false,
              info: { text: "Required for version 3.x Core" },
            },
            {
              key: "cluster_id",
              value:
                "Cluster identifier; identifies the directory containing the catalog and license files",
              type: "string",
              required: true,
              info: { text: "For version 3.x Enterprise" },
            },
            {
              key: "compactor_node",
              value:
                "ID of the node that compacts data; its cs, cd and c directories are copied first",
              type: "string",
              required: true,
              info: {
                text: "For version 3.x Enterprise; a single node running in all mode can also be the compactor",
              },
            },
            {
              key: "data_nodes",
              value:
                "IDs of additional data nodes whose snapshots, dbs and wal directories are copied",
              type: "array",
              required: false,
              info: {
                text: "For version 3.x Enterprise; the compactor is included automatically. Use [] for a single-node deployment",
              },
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
          title: "Use this command to restore database for version 2.x",
          value: "$ influx restore /backups/2020-01-20_12-00/",
        },
      ],
    };
  },
  computed: {
    configBase() {
      return {
        title: "Influx DB",
        name: "influx",
        driver: this.driver,
        server: "srv-influx",
        format: "tar",
        token: "your_token",
        port: 8086,
        storages: ["sftp", "local"],
        remove_dump: true,
        options: { version: "2.x" },
      };
    },
    configCore() {
      return {
        title: "InfluxDB 3 Core",
        name: "influx",
        driver: this.driver,
        server: "srv-influx",
        format: "tar",
        storages: ["sftp", "local"],
        remove_dump: true,
        options: {
          version: "v3.x.core",
          data_dir: "/var/lib/influxdb3/data",
          node_id: "node0",
        },
      };
    },
    configEnterprise() {
      return {
        title: "InfluxDB 3 Enterprise",
        name: "influx",
        driver: this.driver,
        server: "srv-influx",
        format: "tar",
        storages: ["sftp", "local"],
        remove_dump: true,
        options: {
          version: "3.x",
          data_dir: "/var/lib/influxdb3/data",
          cluster_id: "cluster0",
          compactor_node: "node0",
          data_nodes: [],
        },
      };
    },
  },
  mounted() {
    this.yamlConfig = [
      {
        title: "Default",
        value: {
          databases: {
            influx_db: {
              ...this.configBase,
            },
          },
        },
      },
      {
        title: "archive",
        value: {
          databases: {
            influx_db: {
              ...this.configBase,
              archive: true,
            },
          },
        },
      },
      {
        title: "3.x Core",
        value: {
          databases: {
            influx_db: {
              ...this.configCore,
            },
          },
        },
      },
      {
        title: "3.x Enterprise (single node)",
        value: {
          databases: {
            influx_db: {
              ...this.configEnterprise,
            },
          },
        },
      },
      {
        title: "3.x Enterprise (multiple nodes)",
        value: {
          databases: {
            influx_db: {
              ...this.configEnterprise,
              options: {
                ...this.configEnterprise.options,
                data_nodes: ["node1", "node2"],
              },
            },
          },
        },
      },
      {
        title: "docker",
        value: {
          databases: {
            influx_db: {
              ...this.configBase,
              docker: {
                enabled: true,
                command:
                  "docker compose --file /var/www/docker-compose.yaml exec -T influxdb",
              },
            },
          },
        },
      },
      {
        title: "shell",
        value: {
          databases: {
            influx_db: {
              ...this.configBase,
              shell: {
                enabled: true,
                after: "command runs after create dump",
                before: "command runs before create dump",
              },
            },
          },
        },
      },
      {
        title: "encrypt",
        value: {
          databases: {
            influx_db: {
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
        title: "All",
        value: {
          databases: {
            influx_db: {
              ...this.configBase,
              archive: true,
              docker: {
                enabled: true,
                command:
                  "docker compose --file /var/www/docker-compose.yaml exec -T influxdb",
              },
              shell: {
                enabled: true,
                after: "command runs after create dump",
                before: "command runs before create dump",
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
            influx_db: {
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
