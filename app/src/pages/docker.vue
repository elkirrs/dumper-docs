<template>
  <div class="pb-5">
    <h2>Docker</h2>
  </div>

  <div class="pb-5">
    <v-alert border="start" variant="text" density="compact">
      <p>
        Configure Docker globally under <code>settings.docker</code> or for an
        individual database under <code>databases.&lt;name&gt;.docker</code>.
        Server-level Docker settings are not supported. If the database setting
        is omitted, the global setting is used. To override an enabled global
        setting for one database, set <code>docker.enabled: false</code>.
      </p>
      <p>
        A database setting with <code>enabled: true</code> but no
        <code>command</code> falls back to the entire global Docker setting,
        including its enabled state. Otherwise the database setting replaces the
        global setting rather than merging individual fields. Docker is disabled
        by default.
      </p>
      <p>
        Without <code>{%cmd%}</code>, Dumper appends <code>exec</code> and
        passes the generated command as one shell argument. For example, a
        Compose command ending in <code>exec -T postgres</code> with the default
        <code>exec: bash -c</code> runs the generated command in Bash inside
        that container. The container must be running, and the SSH user must
        have permission to run Docker.
      </p>
      <p>
        If <code>command</code> contains <code>{%cmd%}</code>, every occurrence
        is replaced with the generated command, and <code>exec</code> is not
        appended. This is direct substitution, not shell escaping: ensure the
        surrounding quoting is appropriate and use trusted configuration values.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <v-alert variant="text" type="warning" density="compact">
      The commands wrapped by Docker depend on the database driver. Output
      redirection, archiving, and cleanup can run on the SSH host or in the
      container. For example, PostgreSQL writes redirected output on the host;
      Db2 runs the backup utility in the container but creates and archives its
      backup directory on the host. For file-based backups, ensure paths and
      permissions are valid in every environment that uses them. See the
      documentation for the selected database.
    </v-alert>
  </div>

  <div class="pb-5">
    <h2>Config keys</h2>
    <Chip :items="typeKey" />
    <List :items="configKeys" />
  </div>

  <div class="pb-5">
    <YamlViewer :configObject="yamlConfig" />
  </div>
</template>

<script>
export default {
  data() {
    return {
      typeKey: ["docker"],
      snackbar: false,
      configKeys: [
        {
          key: "enabled",
          value:
            "Run supported database commands through Docker; defaults to false",
          type: "boolean",
          required: false,
          info: { text: "", link: "" },
        },
        {
          key: "command",
          value:
            "Docker command prefix or command containing {%cmd%}; use a running container",
          type: "string",
          required: false,
          info: { text: "", link: "" },
          sub: [
            {
              key: "{%cmd%}",
              value:
                "Placeholder replaced directly by the generated command; exec is not appended",
              type: "string",
              required: false,
              info: {
                text: 'Example: docker exec --user db2inst1 db2 bash -c "source /home/db2inst1/sqllib/db2profile && {%cmd%}"',
                link: "",
              },
            },
          ],
        },
        {
          key: "exec",
          value:
            "Shell and arguments appended to command when {%cmd%} is absent",
          type: "string",
          required: false,
          info: { text: "Defaults to bash -c; for example, sh -c", link: "" },
        },
      ],
      yamlConfig: [],
    };
  },
  computed: {
    configBase() {
      return {
        docker: {
          enabled: true,
          command:
            "docker compose --file /var/www/docker-compose.yaml exec -T postgres",
          exec: "bash -c",
        },
      };
    },
    configCustom() {
      return {
        docker: {
          enabled: true,
          command:
            'docker exec --user db2inst1 db2 bash -c "source /home/db2inst1/sqllib/db2profile && {%cmd%}"',
        },
      };
    },
  },
  mounted() {
    this.yamlConfig = [
      {
        title: "global",
        value: {
          settings: {
            ...this.configBase,
          },
        },
      },
      {
        title: "database",
        value: {
          databases: {
            db_one: {
              title: "My DB PSQL #1",
              name: "mydb",
              user: "myuser",
              password: "mypassword",
              port: 5432,
              driver: "psql",
              server: "srv-psql",
              format: "plain",
              storages: ["sftp"],
              remove_dump: true,
              ...this.configBase,
            },
          },
        },
      },
      {
        title: "with profile",
        value: {
          databases: {
            db_two: {
              title: "My DB IBM Db2 #1",
              name: "DUMPER",
              driver: "db2",
              server: "srv-db2",
              format: "0.db2",
              storages: ["sftp"],
              remove_dump: true,
              dir_remote: "/tmp/dumps",
              ...this.configCustom,
            },
          },
        },
      },
      {
        title: "Disable for database",
        value: {
          databases: {
            db_one: {
              title: "My DB PSQL #1",
              name: "mydb",
              user: "myuser",
              password: "mypassword",
              port: 5432,
              driver: "psql",
              server: "srv-psql",
              format: "plain",
              storages: ["sftp"],
              docker: { enabled: false },
            },
          },
        },
      },
    ];
  },
};
</script>
