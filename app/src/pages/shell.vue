<template>

  <div class="pb-5">
    <h2>Shell script</h2>
  </div>

  <div class="pb-5">
    <v-alert border="start" variant="text" density="compact">
      <p>
        Configure shell commands under <code>settings.shell</code>,
        <code>servers.&lt;name&gt;.shell</code>, or
        <code>databases.&lt;name&gt;.shell</code>. Database settings take
        precedence over server settings, which take precedence over global
        settings. Omitted settings inherit from the next level. Set
        <code>shell.enabled: false</code> to disable inherited scripts.
      </p>
      <p>
        Settings replace the inherited object rather than merging individual
        fields: specifying only <code>before</code>, for example, does not
        inherit <code>after</code>. An enabled setting with both commands empty
        falls back to the next level. <code>enabled</code> defaults to true;
        empty commands are skipped.
      </p>
      <p>
        Commands execute on the SSH server as the configured SSH user, not
        automatically inside a Docker container. Each runs in a separate
        SSH session, so environment and directory changes do not carry over
        to other commands. Invoke Docker explicitly if a script needs to run
        inside a container.
      </p>
      <p>
        <code>before</code> runs after connecting and before the backup.
        <code>after</code> runs only after the backup step succeeds, before
        upload to storage. A failed <code>before</code> stops the backup;
        a failed <code>after</code> stops the subsequent upload. Do not rely
        on <code>after</code> for cleanup after a failed backup.
      </p>
      <p>
        Command output can be logged; avoid printing secrets. Use shell syntax
        supported by the remote user and explicitly invoke Bash if needed.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <h2>Config keys</h2>
    <Chip :items="typeKey"/>
    <List :items="configKeys"/>
  </div>

  <div class="pb-5">
    <YamlViewer :configObject="yamlConfig"/>
  </div>

</template>


<script>
export default {
  data() {
    return {
      typeKey: ['shell'],
      snackbar: false,
      configKeys: [
        {
          key: "enabled",
          value: "Enable configured shell commands; defaults to true",
          type: "boolean",
          required: false,
          info: {text: '', link: ''}
        },
        {
          key: "after",
          value: "Run after the backup step succeeds and before upload",
          type: "string",
          required: false,
          info: {text: '', link: ''}
        },
        {
          key: "before",
          value: "Run after connecting and before the backup",
          type: "string",
          required: false,
          info: {text: '', link: ''}
        },
      ],
      yamlConfig: [],
    }
  },
  computed: {
    configBase() {
      return {
        shell: {
          enabled: true,
          before: 'echo "Starting backup"',
          after: 'echo "Backup step completed"',
        }
      }
    }
  },
  mounted() {
    this.yamlConfig = [
      {
        title: 'global',
        value: {
          settings: {
            ...this.configBase,
          }
        }
      },
      {
        title: 'server',
        value: {
          servers: {
            srv_one: {
              title: "Server #1",
              name: "server_one",
              host: "10.234.23.45",
              port: 22,
              user: "user_server",
              private_key: '/home/user_server/.ssh/id_rsa',
              ...this.configBase,
            }
          }
        }
      },
      {
        title: 'database',
        value: {
          databases: {
            db_one: {
              title: "My DB PSQL #1",
              name: "mydb",
              user: "myuser",
              password: "mypassword",
              port: 5432,
              driver: 'psql',
              server: "srv-psql",
              format: "plain",
              storages: ["sftp"],
              remove_dump: true,
              ...this.configBase,
            }
          }
        }
      },
      {
        title: 'disable for database',
        value: {
          databases: {
            db_one: {
              title: "My DB PSQL #1",
              name: "mydb",
              user: "myuser",
              password: "mypassword",
              port: 5432,
              driver: 'psql',
              server: "srv-psql",
              format: "plain",
              storages: ["sftp"],
              shell: { enabled: false },
            }
          }
        }
      },
    ]
  },
}
</script>
