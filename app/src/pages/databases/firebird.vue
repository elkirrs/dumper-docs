<template>

    <div class="pb-5">
      <h2>{{ database }}</h2>
    </div>
  
    <div class="pb-5">
      <v-alert border="start" variant="text" density="compact">
        <p>
          Dumper uses
          <Chip :items="utility"/>
          utility to backup {{ database }} database.
        </p>
        <p>The first step is to install the utility to create a database dump for your env.</p>
        <p>
          The driver creates a logical .fbk backup using gbak -b. With archive
          enabled, tar compresses it to .tar.gz; remove_dump then removes the
          intermediate .fbk only after successful archiving. The original
          database is not deleted.
        </p>
      </v-alert>
    </div>
  
    <div class="pb-5">
      <v-alert variant="text" type="warning" density="compact">
        <p>
          The default connection is localhost/port:options.path. The path must
          identify a database accessible to the Firebird server. Install gbak
          where it runs and use a compatible Firebird version and a database
          account with backup permissions.
        </p>
        <p>
          With Docker, gbak runs inside the container; tar and intermediate-file
          cleanup run on the SSH host. Mount dir_remote at the same path inside
          the container so both can access the .fbk. The container user needs
          write access, and the SSH user needs read and write access.
        </p>
        <p>
          Credentials below are test placeholders. The current driver places
          the password in the command line. Do not reuse these values for
          production or expose commands containing real credentials.
        </p>
        <p>
          fast_and_stable selects the service manager, but the current generator
          places the backup filename before the source database path in that
          branch. Keep it disabled until the generated command is verified for
          your installation.
        </p>
      </v-alert>
    </div>
  
    <div class="pb-5">
      <h2>Config keys</h2>
      <Chip :items='["driver: " + driver]'/>
      <List :items="configKeys"/>
    </div>
  
    <div class="pb-5">
      <YamlViewer :configObject="yamlConfig"/>
  
    </div>
  
  
    <div class="pb-5">
      <BackupCommand :command="backupCommand">
        <template #description>
          <p>
            This native example connects to Firebird on localhost:3050 and
            backs up /var/lib/firebird/data/dumper.fdb. The filename is an
            example generated from the dump template. The password change_me
            is a test placeholder; fast_and_stable and archive are disabled.
          </p>
        </template>
        <template #notes>
          <p>
            Ensure /tmp/dumps exists and is writable by the gbak user. The
            result is /tmp/dumps/dev_firebird_native.fbk. With archive enabled,
            the driver adds tar -czf /tmp/dumps/dev_firebird_native.tar.gz -C
            /tmp/dumps dev_firebird_native.fbk, then removes the .fbk if
            remove_dump is enabled.
          </p>
        </template>
      </BackupCommand>
    </div>

    <div class="pb-5">
      <RestoreDatabase :items="restoreDatabase"/>
      <p>
        Extract .tar.gz first to obtain the .fbk. The example uses gbak -c to
        create a new database, not overwrite an existing one. Use a new target
        path, compatible Firebird version, and appropriate credentials and
        filesystem permissions. Restore and verify a backup in an isolated
        environment before relying on it.
      </p>
      <p>
        See the
        <a href="https://firebirdsql.org/file/documentation/html/en/firebirddocs/gbak/firebird-gbak.html">
          Firebird gbak documentation
        </a>.
      </p>
    </div>
  
  </template>
  
  
  <script>
  import BackupCommand from "@/components/BackupCommand.vue";
  import RestoreDatabase from "@/components/RestoreDatabase.vue";
  
  export default {
    components: {BackupCommand, RestoreDatabase},
    data() {
      return {
        driver: "firebird",
        database: "Firebird",
        utility: ['gbak'],
        backupCommand: String.raw`gbak -b localhost/3050:/var/lib/firebird/data/dumper.fdb \
  /tmp/dumps/dev_firebird_native.fbk -user SYSDBA -password change_me`,
        snackbar: false,
        configKeys: [
          {
            key: "title",
            value: "Human-readable database name",
            type: "string",
            required: false,
            info: {text: '', link: ''}
          },
          {
            key: "name",
            value: "Logical backup name used in the dump filename; the database path is options.path",
            type: "string",
            required: true,
            info: {text: '', link: ''}
          },
          {
            key: "server",
            value: "The link to the server from the servers section list",
            type: "string",
            required: true,
            info: {text: '', link: ''}
          },
          {
            key: "driver",
            value: "Driver database",
            type: "string",
            required: true,
            info: {text: '', link: ''}
          },
          {
            key: "format",
            value: "Database dump format",
            type: "string",
            required: true,
            info: {text: 'Format list: "fbk"', link: ''}
          },
          {
            key: "port",
            value: "Database connection port",
            type: "integer",
            required: true,
            info: {text: 'Default port 3050', link: ''}
          },
          {
            key: "user",
            value: "Firebird account used by gbak",
            type: "string",
            required: false,
            info: {text: '', link: ''}
          },
          {
            key: "password",
            value: "Password passed to gbak -password",
            type: "string",
            required: false,
            info: {text: '', link: ''}
          },
          {
            key: "archive",
            value: "Compress the .fbk to .tar.gz",
            type: "boolean",
            required: false,
            info: {text: 'Inherits global settings', link: ''}
          },
          {
            key: "remove_dump",
            value: "Remove the intermediate .fbk after archiving and the remote output after processing; inherits global settings",
            type: "boolean",
            required: false,
            info: {text: '', link: ''}
          },
          {
            key: "storages",
            value: "Storage list when the dump need to upload",
            type: "array",
            required: true,
            info: {text: '(Not required if storage set up in global setting)', link: ''}
          },
          {
            key: "encrypt",
            value: "Encrypt database",
            type: "object",
            required: false,
            info: {text: '', link: '#/crypt/database'}
          },
          {key: "shell", value: "Run shell scrypt", type: "object", required: false, info: {text: '', link: '#/shell'}},
          {
            key: "docker",
            value: "Create dump in docker",
            type: "object",
            required: false,
            info: {text: '', link: '#/docker'}
          },
          {
            key: "options",
            value: "Additional options for the database",
            type: "object",
            required: false,
            info: {text: '', link: ''},
            sub: [
              {key: 'source', value: "Full path to dump util", type: "string", required: false},
              {key: 'path', value: "Database file path on the Firebird server", type: "string", required: true},
              {key: 'skip_issue', value: "Pass -ignore to ignore bad checksums; this does not guarantee a valid backup", type: "boolean", required: false},
              {key: 'fast_and_stable', value: "Use -se service_mgr; current command ordering must be verified before enabling", type: "boolean", required: false},
              {key: 'skip_garbage', value: "Pass -g to inhibit garbage collection during backup", type: "boolean", required: false},
            ],
          },
          {
            key: "dir_remote",
            value: "Dir remote for dumps",
            type: "string",
            required: false,
            info: {
              text: 'default value from global settings (if the default value is not set, then "./" is used.)',
              link: ''
            }
          },
        ],
        yamlConfig: [],
        restoreDatabase: [
          {
            title: 'Use this command to restore database:',
            value: '$ gbak -c -v /tmp/dumps/dev_firebird_native.fbk localhost/3050:/var/lib/firebird/data/dumper_restored.fdb -user SYSDBA -password change_me'
          },
        
        ],
      }
    },
    computed: {
      configBase() {
        return {
          title: "Firebird",
          name: "firebird_native",
          user: "SYSDBA",
          password: "change_me",
          port: 3050,
          driver: this.driver,
          server: "srv-firebird",
          format: "fbk",
          archive: false,
          storages: ["sftp", 'local', 's3'],
          remove_dump: true,
          dir_remote: "/tmp/dumps",
          options: {
            path: "/var/lib/firebird/data/dumper.fdb",
          },
        }
      }
    },
    mounted() {
      this.yamlConfig = [
        {
          title: 'Default',
          value: {
            databases: {
              firebird_db: {
                ...this.configBase,
              }
            }
          }
        },
        {
          title: 'archive',
          value: {
            databases: {
              firebird_db: {
                ...this.configBase,
                archive: true
              }
            }
          }
        },
        {
          title: 'options',
          value: {
            databases: {
              firebird_db: {
                ...this.configBase,
                options: {
                  ...this.configBase.options,
                  skip_issue: true,
                  fast_and_stable: false,
                  skip_garbage: true,
                }
              }
            }
          }
        },
        {
          title: 'docker',
          value: {
            databases: {
              firebird_db: {
                ...this.configBase,
                docker: {
                  enabled: true,
                  command: "docker compose --file /var/www/docker-compose.yaml exec -T firebird"
                }
              }
            }
          }
        },
        {
          title: 'shell',
          value: {
            databases: {
              firebird_db: {
                ...this.configBase,
                shell: {
                  enabled: true,
                  after: 'command runs after create dump',
                  before: 'command runs before create dump',
                }
              }
            }
          }
        },
        {
          title: 'encrypt',
          value: {
            databases: {
              firebird_db: {
                ...this.configBase,
                encrypt: {
                  enabled: true,
                  type: 'aes',
                  password: '123456',
                }
              }
            }
          }
        },
        {
          title: 'All',
          value:
            {
              databases: {
                firebird_db: {
                  ...
                    this.configBase,
                  archive:
                    true,
                  docker:
                    {
                      enabled: true,
                      command:
                        "docker compose --file /var/www/docker-compose.yaml exec -T firebird"
                    }
                  ,
                  shell: {
                    enabled: true,
                    after:
                      'command runs after create dump',
                    before:
                      'command runs before create dump',
                  }
                  ,
                  encrypt: {
                    enabled: true,
                    type:
                      'aes',
                    password:
                      '123456',
                  }
                }
              }
            }
        }
        ,
        {
          title: 'disabled',
          value:
            {
              databases: {
                firebird_db: {
                  ...
                    this.configBase,
                  archive:
                    false,
                  docker:
                    {
                      enabled: false,
                    }
                  ,
                  shell: {
                    enabled: false,
                  }
                  ,
                  encrypt: {
                    enabled: false,
                  }
                }
              }
            }
        }
      ]
    },
  }
  </script>
  