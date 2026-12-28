<template>

  <div class="pb-5">
    <h2>Settings</h2>
  </div>

  <div class="pb-5">
    <v-alert border="start" variant="text" density="compact">
      <p>
        Configure global defaults under <code>settings</code>. Databases and
        servers can override supported settings. Object settings such as
        Docker, encryption and Shell have their own inheritance rules; see
        their linked pages.
      </p>
      <p>
        <code>dir_dump</code> is the local directory searched for older
        backups; it does not configure where a local storage saves new files.
        Set the local storage's <code>dir</code> separately. Configure any
        storage names in the top-level <code>storages</code> section.
      </p>
      <p>
        Global SSH credentials can be overridden on a server. The current
        interactive backup path does not pass a password configured only in
        <code>settings.ssh.password</code> to the final backup connection;
        specify the server's <code>password</code> for interactive password
        authentication.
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
      typeKey: ['settings'],
      snackbar: false,
      configKeys: [
        {
          key: "db_port",
          value: "Default database connection port",
          type: "integer",
          required: false,
          info: {text: '', link: ''}
        },
        {
          key: "server_port",
          value: "Default SSH server port; specify this or a port on each server",
          type: "integer",
          required: false,
          info: {text: '', link: '#/servers'}
        },
        {
          key: "driver",
          value: "Default database driver",
          type: "string",
          required: false,
          info: {text: '', link: ''}
        },
        {
          key: "ssh",
          value: "Connect to ssh",
          type: "object",
          required: false,
          info: {text: '', link: ''},
          sub: [
            {
              key: "private_key",
              value: "Path to a private SSH key on the machine running Dumper",
              type: "string",
              required: false,
              info: {text: '', link: ''},
            },
            {
              key: "passphrase",
              value: "Passphrase for the key",
              type: "string",
              required: false,
              info: {text: '', link: ''},
            },
            {
              key: "is_passphrase",
              value: "Prompt for the private-key passphrase when none is configured",
              type: "boolean",
              required: false,
              info: {text: 'Default: false', link: ''},
            },
            {
              key: "password",
              value: "Default SSH login password; a configured private key takes precedence",
              type: "string",
              required: false,
              info: {text: 'For interactive backups, specify password on the server', link: '#/servers'},
            },
          ]
        },
        {
          key: "template",
          value: "Template for name dump",
          type: "string",
          required: false,
          info: {text: '', link: '#/template'}
        },
        {
          key: "dir_remote",
          value: "Dir remote for dumps",
          type: "string",
          required: false,
          info: {text: '', link: ''}
        },
        {
          key: "archive",
          value: "Default archive setting; behavior depends on the database driver",
          type: "boolean",
          required: false,
          info: {text: 'Default: true', link: ''}
        },
        {
          key: "location",
          value: "Where backups are generated",
          type: "string",
          required: false,
          info: {text: 'Type: "server", default: "server"', link: ''}
        },
        {
          key: "format",
          value: "Default dump format",
          type: "string",
          required: false,
          info: {text: '', link: ''}
        },
        {
          key: "dir_dump",
          value: "Local source directory searched for older backups; does not set the local storage directory",
          type: "string",
          required: false,
          info: {text: 'Default: ./', link: ''}
        },
        {
          key: "dir_archived",
          value: "Local destination for older matching backups found in dir_dump",
          type: "string",
          required: false,
          info: {text: 'Default: ./archived; matches filenames beginning with server name, underscore, and database name', link: ''}
        },
        {
          key: "logging",
          value: "Create log file",
          type: "boolean",
          required: false,
          info: {text: 'Default: true; log path is set with --file-log', link: ''}
        },
        {
          key: "retry_connect",
          value: "Maximum connection attempts, including the first; retries apply to connection errors",
          type: "integer",
          required: false,
          info: {text: 'Default: 3', link: ''}
        },
        {
          key: "remove_dump",
          value: "Remove the remote dump after successful upload; drivers may also use this for intermediate cleanup",
          type: "boolean",
          required: false,
          info: {text: 'Default: true; remote encrypted-copy cleanup is separate', link: ''}
        },
        {
          key: "storages",
          value: "Default list storages",
          type: "array",
          required: false,
          info: {text: '', link: '#/storages/local'},
        },
        {
          key: "parallel_download",
          value: "Maximum number of storage transfers running concurrently",
          type: "integer",
          required: false,
          info: {text: 'Default: 2; must be at least 1', link: ''}
        },
        {
          key: "encrypt",
          value: "Default encryption for all databases",
          type: "object",
          required: false,
          info: {text: '', link: '#/crypt/database'}
        },
        {
          key: "shell",
          value: "Default shell script for all databases",
          type: "object",
          required: false,
          info: {text: '', link: '#/shell'}
        },
        {
          key: "docker",
          value: "Default docker command for all databases",
          type: "object",
          required: false,
          info: {text: '', link: '#/docker'}
        },

      ],
      yamlConfig: [],
    }
  },
  computed: {
    configBase() {
      return {
        db_port: '5432',
        server_port: '22',
        driver: 'psql',
        ssh: {
          private_key: '/path/to/private_key',
          is_passphrase: false
        },
        dir_remote: '/root/dump/',
        template: '{%srv%}_{%db%}_{%datetime%}',
        archive: true,
        location: 'server',
        format: 'plain',
        dir_dump: './dumps',
        dir_archived: './old',
        logging: true,
        retry_connect: 3,
        remove_dump: true,
        parallel_download: 1,
      }
    }
  }
  ,
  mounted() {
    this.yamlConfig = [
      {
        title: 'settings',
        value: {
          settings: {
            ...this.configBase,
          }
        }
      },
      {
        title: 'storages',
        value: {
          settings: {
            ...this.configBase,
            storages: [
              'sftp',
              'azure'
            ]
          }
        }
      },
      {
        title: 'shell',
        value: {
          settings: {
            ...this.configBase,
            shell: {
              enabled: true,
              before: 'echo "Starting backup"',
              after: 'echo "Backup step completed"',
            }
          }
        }
      },
      {
        title: 'encrypt',
        value: {
          settings: {
            ...this.configBase,
            encrypt: {
              enabled: true,
              type: 'aes',
              password: 'CHANGE_ME',
            }
          }
        }
      },
      {
        title: 'docker',
        value: {
          settings: {
            ...this.configBase,
            docker: {
              enabled: true,
              command: "docker compose --file /var/www/docker-compose.yaml exec -T postgres",
            }
          }
        }
      },
      {
        title: 'all',
        value: {
          settings: {
            ...this.configBase,
            storages: [
              'sftp',
              'azure',
            ],
            shell: {
              enabled: true,
              before: 'echo "Starting backup"',
              after: 'echo "Backup step completed"',
            },
            encrypt: {
              enabled: true,
              type: 'aes',
              password: 'CHANGE_ME',
            },
            docker: {
              enabled: true,
              command: "docker compose --file /var/www/docker-compose.yaml exec -T postgres",
            }
          }
        }
      },
    ]
  }
}
</script>
