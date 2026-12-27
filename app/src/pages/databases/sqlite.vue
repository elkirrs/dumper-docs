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
      <p>
        Install sqlite3 where the configured database file is accessible. The
        driver runs sqlite3 options.path .dump and creates a logical SQL export
        containing schema and data; it does not copy the SQLite database file.
      </p>
      <p>
        With archive: false, output is .sql. With archive: true, gzip
        compresses stdout to .sql.gz. The source path must already exist and
        be readable: sqlite3 creates a new empty database if the configured
        path is missing, which can otherwise produce a misleading empty dump.
      </p>
      <p>
        For Docker, sqlite3 runs in the container; stdout redirection and gzip
        run on the SSH host. Mount the source database at the same path inside
        the container, and ensure the host output directory exists and is
        writable. If the SQLite database uses WAL mode, access it through
        sqlite3 rather than copying only its main file. For a binary copy or
        live application backup workflow, use SQLite's backup API or CLI
        .backup command instead.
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
    <BackupCommand title="SQLite SQL backup command" :command="backupCommand">
      <template #description>
        <p>
          Native example for the existing database file
          /tmp/dumper-test/sqlite/native.db, format: sql and archive: false.
          dev_sqlite_native is an illustrative dump-template filename.
        </p>
      </template>
      <template #notes>
        <p>
          The command writes /tmp/dumps/dev_sqlite_native.sql. Set archive:
          true to gzip the SQL stream into dev_sqlite_native.sql.gz.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <RestoreDatabase :items="restoreDatabase"/>
    <p>
      Restore into a new, empty file because the SQL dump recreates objects
      and does not replace an existing database file. Keep the .sql.gz suffix
      compressed on disk if desired; the pipeline example streams it directly
      into sqlite3. Verify with PRAGMA integrity_check and inspect expected
      tables and rows before using the restored file.
    </p>
    <p>
      See the official
      <a href="https://www.sqlite.org/cli.html#converting_an_entire_database_to_a_text_file">
        SQLite CLI .dump documentation
      </a>
      and
      <a href="https://www.sqlite.org/backup.html">
        SQLite backup API documentation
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
      driver: "sqlite",
      database: "SQLite",
      utility: ['sqlite3'],
      snackbar: false,
      backupCommand: String.raw`sqlite3 /tmp/dumper-test/sqlite/native.db .dump \
  > /tmp/dumps/dev_sqlite_native.sql`,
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
          value: "Backup name used in output filename; source file is options.path",
          type: "string",
          required: true,
          info: {text: '', link: ''}
        },
        {key: "user", value: "Not used by the SQLite file-based driver", type: "string", required: false, info: {text: '', link: ''}},
        {
          key: "password",
          value: "Not used by the SQLite file-based driver",
          type: "string",
          required: false,
          info: {text: '', link: ''}
        },
        {
          key: "server",
          value: "The link to the server from the servers section list",
          type: "string",
          required: true,
          info: {text: '', link: ''}
        },
        {key: "port", value: "Not used by the SQLite file-based driver", type: "integer", required: false, info: {text: '', link: ''}},
        {key: "driver", value: "Driver database", type: "string", required: true, info: {text: '', link: ''}},
        {
          key: "format",
          value: "Database dump format",
          type: "string",
          required: true,
          info: {text: 'Format list: "sql"', link: ''}
        },
        {
          key: "archive",
          value: "Gzip SQL output to .sql.gz",
          type: "boolean",
          required: false,
          info: {text: '', link: ''}
        },
        {
          key: "remove_dump",
          value: "No intermediate dump is created by this command",
          type: "boolean",
          required: false,
          info: {text: '', link: ''}
        },
        {
          key: "options",
          value: "Additional options for the database",
          type: "object",
          required: true,
          info: {text: '', link: ''},
          sub: [
            {key: 'path', value: "Existing SQLite database file path, accessible where sqlite3 runs", type: "string", required: true},
            {key: 'source', value: "sqlite3 command or full path", type: "string", required: false},
          ],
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
          key: "dir_remote",
          value: "Dir remote for dumps",
          type: "string",
          required: false,
          info: {text: 'default value from global settings (if the default value is not set, then "./" is used.)', link: ''}
        },
      ],
      yamlConfig: [],
      restoreDatabase: [
        {
          title: 'Restore SQL into a new database file',
          value: '$ sqlite3 -bail /tmp/dumps/sqlite_restored.db < /tmp/dumps/dev_sqlite_native.sql'
        },
        {
          title: 'Restore compressed SQL into a new database file',
          value: '$ set -o pipefail && gzip -dc /tmp/dumps/dev_sqlite_native.sql.gz | sqlite3 -bail /tmp/dumps/sqlite_restored.db'
        },
        {
          title: 'Check the restored database integrity',
          value: '$ sqlite3 /tmp/dumps/sqlite_restored.db "PRAGMA integrity_check;"'
        },
      ],
    }
  },
  computed: {
    configBase() {
      return {
        title: "SQLite",
        name: "sqlite_native",
        user: "",
        password: "",
        driver: this.driver,
        server: "srv-sqlite",
        format: "sql",
        archive: false,
        storages: ["sftp", 'local'],
        remove_dump: true,
        dir_remote: "/tmp/dumps",
        options: {
          path: "/tmp/dumper-test/sqlite/native.db",
        }
      }
    }
  },
  mounted() {
    this.yamlConfig = [
      {
        title: 'Default',
        value: {
          databases: {
            sqlite_db: {
              ...this.configBase,
            }
          }
        }
      },
      {
        title: 'archive',
        value: {
          databases: {
            sqlite_db: {
              ...this.configBase,
              archive: true
            }
          }
        }
      },
      {
        title: 'docker',
        value: {
          databases: {
            sqlite_db: {
              ...this.configBase,
              docker: {
                enabled: true,
                command: "docker compose --file /var/www/docker-compose.yaml exec -T sqlite"
              }
            }
          }
        }
      },
      {
        title: 'shell',
        value: {
          databases: {
            sqlite_db: {
              ...this.configBase,
              shell: {
                enabled: true,
                after: 'echo "run script after create dump"',
                before: 'echo "run script before create dump"',
              }
            }
          }
        }
      },
      {
        title: 'encrypt',
        value: {
          databases: {
            sqlite_db: {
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
        value: {
          databases: {
            sqlite_db: {
              ...this.configBase,
              archive: true,
              docker: {
                enabled: true,
                command: "docker compose --file /var/www/docker-compose.yaml exec -T sqlite"
              },
              shell: {
                enabled: true,
                after: 'echo "run script after create dump"',
                before: 'echo "run script before create dump"',
              },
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
        title: 'disabled',
        value: {
          databases: {
            sqlite_db: {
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
              }
            }
          }
        }
      }
    ]
  },
}
</script>
