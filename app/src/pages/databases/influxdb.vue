<template>
  <div class="pb-5">
    <h2>{{ database }}</h2>
  </div>

  <div class="pb-5">
    <v-alert border="start" variant="text" density="compact">
      <p>
        For InfluxDB 2.x, Dumper uses the <Chip :items="['influx']" /> utility.
        For InfluxDB 3 Core and Enterprise, it copies files from the local
        data directory. Install a compatible influx CLI for 2.x; the 3.x
        branches use mkdir, cp and tar rather than influxdb3 backup commands.
      </p>
      <p>
        Set options.version explicitly: 2.x for InfluxDB 2, v3.x.core for
        InfluxDB 3 Core, or 3.x for InfluxDB 3 Enterprise. InfluxDB 1.x is not
        supported. Only the first two values have dedicated branches; other
        values currently select Enterprise, so do not use an actual release
        number or omit the selector.
      </p>
      <p>
        All three branches produce .tar.gz, regardless of archive. With
        remove_dump enabled, the intermediate backup directory is removed
        only after tar succeeds. The original InfluxDB data is not removed.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <v-alert variant="text" type="warning" density="compact">
      <p>
        The 3.x filesystem backup supports Core and Enterprise using the Parquet
        engine, not Enterprise's upgraded storage engine. All cluster and node
        directories must be available on the same filesystem and readable by
        the         backup user. The driver copies local files only; it does not implement
        S3, Azure or Google Cloud object-store backup. Stop writes and perform
        backups during downtime where possible: copying live files is not an
        atomic snapshot. Recovery may not include writes after the latest
        included snapshot.
      </p>
      <p>
        For 3.x, name controls the output filename, not a database filter.
        Core copies the selected node's state, including all its databases.
        Enterprise copies the configured cluster and nodes; include every
        relevant data node. Token, host, port, bucket and org are not used by
        the 3.x filesystem branches.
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
        With Docker, influx backup (2.x) or mkdir/cp (3.x) runs inside the
        container. tar and intermediate-directory cleanup run on the SSH host.
        Mount dir_remote at the same path in the container and on the host,
        and give both users appropriate access. For 3.x, data_dir is resolved
        where cp runs, and all configured node and cluster directories must
        be visible there. For 2.x, host is resolved where influx runs.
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
    <BackupCommand title="InfluxDB 2.x backup command" :command="backupCommand2">
      <template #description>
        <p>
          Native example for options.version: "2.x", bucket test_bucket and
          org test_org on http://127.0.0.1:8086. example-local-token is a
          placeholder: use a token with backup permissions and protect commands
          containing real tokens.
        </p>
      </template>
      <template #notes>
        <p>
          The CLI creates dev_test_bucket, tar creates
          /tmp/dumps/dev_test_bucket.tar.gz, then remove_dump: true removes the
          intermediate directory. Without bucket/bucket_id, the CLI backs up
          all data allowed by its configuration and credentials; name alone
          does not select a bucket.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <BackupCommand title="InfluxDB 3 Core backup command" :command="backupCommandCore">
      <template #description>
        <p>
          Native example for options.version: "v3.x.core",
          data_dir: /var/lib/influxdb3/data and node_id: node0.
          Files are copied in order: snapshots, dbs, wal, catalog, then the
          optional legacy _catalog_checkpoint.
        </p>
      </template>
      <template #notes>
        <p>
          The archive contains these directories directly under dev_influx,
          without a node0 subdirectory. table-snapshots is intentionally
          excluded because it is regenerated on restart. During restore, copy
          the extracted files into the original node's data directory.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <BackupCommand title="InfluxDB 3 Enterprise backup command (Parquet)" :command="backupCommandEnterprise">
      <template #description>
        <p>
          Native single-node example for options.version: "3.x",
          data_dir: /var/lib/influxdb3/data, cluster_id: cluster0,
          compactor_node: node0 and data_nodes: [].
          The compactor's cs, cd and c are copied before node snapshots, dbs
          and wal, then cluster catalog, configuration and optional license files.
        </p>
      </template>
      <template #notes>
        <p>
          Unlike Core, the archive preserves node0 and cluster0 subdirectories.
          For data_nodes: ["node1", "node2"], the generator additionally creates
          each node directory and copies its snapshots, dbs and wal before
          copying cluster0. Duplicate node IDs are copied once; the compactor
          is included automatically.
        </p>
      </template>
    </BackupCommand>
    <p>
      These examples use illustrative dump-template filenames and
      remove_dump: true, without Docker or encryption. Ensure /tmp/dumps
      exists and is writable. Each intermediate directory must be new;
      the 3.x mkdir deliberately fails if it already exists. The 3.x archive
      is created with restrictive permissions using umask 077.
    </p>
  </div>

  <div class="pb-5">
    <RestoreDatabase :items="restoreDatabase" />
    <p>
      Extract .tar.gz first. For 2.x, pass the extracted backup directory to
      influx restore, authenticate to the target server and use a new bucket
      name if the original bucket already exists. The example restores
      test_bucket as test_bucket_restored; it does not perform a --full
      replacement of the server.
      See the
      <a href="https://docs.influxdata.com/influxdb/v2/reference/cli/influx/restore/">
        InfluxDB 2 restore reference
      </a>.
    </p>
    <p>
      For InfluxDB 3 Enterprise with the Parquet engine, follow the
      <a
        href="https://docs.influxdata.com/influxdb3/enterprise/admin/backup-restore/#manual-restore-process"
      >
        manual restore instructions </a
      >. Restoring overwrites existing data; stop all cluster nodes before
      restoring. Use the extracted dev_influx directory as BACKUP_DIR and
      preserve the cluster and node IDs and directory structure.
    </p>
    <p>
      For Core, stop the node, use the extracted dev_influx directory as
      BACKUP_DIR and follow the
      <a href="https://docs.influxdata.com/influxdb3/core/admin/backup-restore/#manual-restore-process">
        Core manual restore instructions
      </a>. Restore into the matching node_id, in reverse backup order:
      optional checkpoint, catalog, wal, dbs, then snapshots. Set permissions
      for the InfluxDB process before restarting. Verify restoration in an
      isolated environment; filesystem restoration can overwrite existing data.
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
      driver: "influxdb",
      database: "InfluxDB",
      snackbar: false,
      backupCommand2: String.raw`influx backup --host http://127.0.0.1:8086 \
  --token example-local-token --bucket test_bucket --org test_org \
  /tmp/dumps/dev_test_bucket && \
tar -czf /tmp/dumps/dev_test_bucket.tar.gz -C /tmp/dumps dev_test_bucket && \
rm -rf /tmp/dumps/dev_test_bucket`,
      backupCommandCore: String.raw`mkdir -m 700 -- '/tmp/dumps/dev_influx' && \
cp -r -- '/var/lib/influxdb3/data/node0/snapshots' '/tmp/dumps/dev_influx/' && \
cp -r -- '/var/lib/influxdb3/data/node0/dbs' '/tmp/dumps/dev_influx/' && \
cp -r -- '/var/lib/influxdb3/data/node0/wal' '/tmp/dumps/dev_influx/' && \
cp -r -- '/var/lib/influxdb3/data/node0/catalog' '/tmp/dumps/dev_influx/' && \
if [ -f '/var/lib/influxdb3/data/node0/_catalog_checkpoint' ]; then
  cp -- '/var/lib/influxdb3/data/node0/_catalog_checkpoint' '/tmp/dumps/dev_influx/'
fi && \
(umask 077 && tar -czf '/tmp/dumps/dev_influx.tar.gz' -C '/tmp/dumps' -- 'dev_influx') && \
rm -rf -- '/tmp/dumps/dev_influx'`,
      backupCommandEnterprise: String.raw`mkdir -m 700 -- '/tmp/dumps/dev_influx' && \
mkdir -p -- '/tmp/dumps/dev_influx/node0' && \
cp -r -- '/var/lib/influxdb3/data/node0/cs' '/tmp/dumps/dev_influx/node0/' && \
cp -r -- '/var/lib/influxdb3/data/node0/cd' '/tmp/dumps/dev_influx/node0/' && \
cp -r -- '/var/lib/influxdb3/data/node0/c' '/tmp/dumps/dev_influx/node0/' && \
mkdir -p -- '/tmp/dumps/dev_influx/node0' && \
cp -r -- '/var/lib/influxdb3/data/node0/snapshots' '/tmp/dumps/dev_influx/node0/' && \
cp -r -- '/var/lib/influxdb3/data/node0/dbs' '/tmp/dumps/dev_influx/node0/' && \
cp -r -- '/var/lib/influxdb3/data/node0/wal' '/tmp/dumps/dev_influx/node0/' && \
mkdir -p -- '/tmp/dumps/dev_influx/cluster0' && \
cp -r -- '/var/lib/influxdb3/data/cluster0/catalog' '/tmp/dumps/dev_influx/cluster0/' && \
if [ -f '/var/lib/influxdb3/data/cluster0/_catalog_checkpoint' ]; then
  cp -- '/var/lib/influxdb3/data/cluster0/_catalog_checkpoint' '/tmp/dumps/dev_influx/cluster0/'
fi && \
cp -r -- '/var/lib/influxdb3/data/cluster0/enterprise' '/tmp/dumps/dev_influx/cluster0/' && \
if [ -f '/var/lib/influxdb3/data/cluster0/commercial_license' ]; then
  cp -- '/var/lib/influxdb3/data/cluster0/commercial_license' '/tmp/dumps/dev_influx/cluster0/'
fi && \
if [ -f '/var/lib/influxdb3/data/cluster0/trial_or_home_license' ]; then
  cp -- '/var/lib/influxdb3/data/cluster0/trial_or_home_license' '/tmp/dumps/dev_influx/cluster0/'
fi && \
(umask 077 && tar -czf '/tmp/dumps/dev_influx.tar.gz' -C '/tmp/dumps' -- 'dev_influx') && \
rm -rf -- '/tmp/dumps/dev_influx'`,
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
          value: "Backup name used in the dump filename; does not filter buckets or databases",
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
            text: "For 2.x, use a token with backup permissions; CLI environment/configuration may also supply it. Not used for 3.x",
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
          value: "Remove the intermediate directory after successful archiving; inherits global settings",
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
              value: "Path to influx CLI (2.x only)",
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
              key: "host",
              value: "InfluxDB URL including http:// or https://, without the port",
              type: "string",
              required: false,
              info: { text: "For 2.x; default http://127.0.0.1. port is appended separately", link: "" },
            },
            {
              key: "org",
              value: "Organization name",
              type: "string",
              required: false,
              info: { text: "For version 2.x; mutually exclusive with org_id", link: "" },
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
              info: { text: "For version 2.x; mutually exclusive with bucket_id", link: "" },
            },
            {
              key: "bucket_id",
              value: "Bucket ID",
              type: "string",
              required: false,
              info: { text: "For version 2.x", link: "" },
            },
            {
              key: "skip_verify",
              value: "Skip the TLS certificate verification",
              type: "boolean",
              required: false,
              info: { text: "For version 2.x; disables certificate verification, not recommended for production", link: "" },
            },
            {
              key: "start",
              value: "Start time range",
              type: "string",
              required: false,
              info: { text: "Forwarded as --start for 2.x; not listed in the current official backup CLI. Check influx backup --help before use", link: "" },
            },
            {
              key: "end",
              value: "End time range",
              type: "string",
              required: false,
              info: { text: "Forwarded as --end for 2.x; not listed in the current official backup CLI. Check influx backup --help before use", link: "" },
            },
            {
              key: "filter",
              value: "Filtered data",
              type: "string",
              required: false,
              info: { text: "Forwarded as --filter for 2.x; not listed in the current official backup CLI. Check influx backup --help before use" },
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
              info: { text: "Required for v3.x.core; nonempty, not . or .., and cannot contain /" },
            },
            {
              key: "cluster_id",
              value:
                "Cluster identifier; identifies the directory containing the catalog and license files",
              type: "string",
              required: false,
              info: { text: "Required for 3.x Enterprise; not used by Core or 2.x" },
            },
            {
              key: "compactor_node",
              value:
                "ID of the node that compacts data; its cs, cd and c directories are copied first",
              type: "string",
              required: false,
              info: {
                text: "Required for 3.x Enterprise only; a single node running in all mode can also be the compactor",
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
          title: "Restore an InfluxDB 2.x bucket under a new name",
          value: "$ influx restore --host http://127.0.0.1:8086 --token example-local-token --org test_org --bucket test_bucket --new-bucket test_bucket_restored /tmp/dumps/dev_test_bucket",
        },
      ],
    };
  },
  computed: {
    configBase() {
      return {
        title: "InfluxDB 2.x",
        name: "test_bucket",
        driver: this.driver,
        server: "srv-influx",
        format: "tar",
        token: "example-local-token",
        port: 8086,
        storages: ["sftp", "local"],
        remove_dump: true,
        dir_remote: "/tmp/dumps",
        options: {
          version: "2.x",
          host: "http://127.0.0.1",
          org: "test_org",
          bucket: "test_bucket",
        },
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
        dir_remote: "/tmp/dumps",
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
        dir_remote: "/tmp/dumps",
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
        title: "2.x",
        value: {
          databases: {
            influx_db: {
              ...this.configBase,
            },
          },
        },
      },
      {
        title: "2.x (archive: false still produces .tar.gz)",
        value: {
          databases: {
            influx_db: {
              ...this.configBase,
              archive: false,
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
