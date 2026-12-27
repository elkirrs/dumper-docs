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
        Install a compatible mysqldump client where the command runs and use
        an account with the required backup privileges. The driver creates a
        logical SQL dump, not a copy of the server's data files.
      </p>
      <p>
        With archive: false, the result is .sql. With archive: true, the SQL
        stream is compressed by gzip to .sql.gz; there is no tar archive or
        intermediate dump directory.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <v-alert variant="text" type="warning" density="compact">
      <p>
        The generator does not add --single-transaction, --routines or --events.
        Do not assume a nonblocking transactional snapshot or that stored
        routines and scheduled events are included. Client defaults and option
        files still apply; mysqldump normally enables table locking through
        --opt. Plan backup permissions and write downtime accordingly.
      </p>
      <p>
        The compressed command uses a pipeline without pipefail, so gzip may
        succeed even if mysqldump fails. A successful command status alone does
        not prove the backup is complete. Review errors and verify restoration.
      </p>
      <p>
        With Docker, mysqldump and, if enabled, gzip run inside the container.
        Output redirection runs on the SSH host, so dir_remote must exist and
        be writable there; a shared dump-directory mount is not required for
        this driver. options.host is resolved where mysqldump runs.
      </p>
      <p>
        Credentials below are test placeholders. The current generator passes
        the password as -pPASSWORD, without a separating space. Protect
        configuration and generated commands containing real credentials.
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
    <p>
      inc_tables takes precedence over exc_tables, even when explicitly set
      to an empty list. Omit inc_tables when excluding tables. With no
      effective filter, the command uses --databases name and includes
      CREATE DATABASE and USE statements. With a filter, it uses name followed
      by table names or --ignore-table=name.table, without --databases;
      restoration then requires an existing target database.
    </p>
  </div>

  <div class="pb-5">
    <BackupCommand title="MySQL SQL backup command" :command="backupCommandSql">
      <template #description>
        <p>
          Native example for mydb on 127.0.0.1:3306, format: sql and
          archive: false, without table filters. dev_mydb is an illustrative
          filename generated from the dump template.
        </p>
      </template>
      <template #notes>
        <p>
          The SSH shell writes /tmp/dumps/dev_mydb.sql directly. Ensure
          /tmp/dumps exists and is writable. The generator does not append
          an intermediate-file cleanup command.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <BackupCommand title="MySQL compressed SQL backup command" :command="backupCommandGzip">
      <template #description>
        <p>
          With archive: true, the same dump is piped through gzip and written
          as /tmp/dumps/dev_mydb.sql.gz. It contains compressed SQL, not a
          tar directory. The command below matches the current generator,
          including its pipeline exit-status limitation.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <RestoreDatabase :items="restoreDatabase"/>
    <p>
      Run restoration against an isolated MySQL instance first, using an
      account allowed to execute the dump's SQL statements. The full-database
      examples restore the original name mydb because the dump contains USE
      statements; passing another database name to mysql does not rename it.
      SQL dumps can contain DROP TABLE statements and overwrite existing data.
    </p>
    <p>
      For filtered dumps, create the target database first with the appropriate
      character set and collation, then pass its name to mysql. The filtered
      example assumes mydb_restored already exists. Decompress .sql.gz before
      importing, and protect or remove the temporary uncompressed SQL afterward.
      Verify restored tables and data and check client/server compatibility.
      See the official
      <a href="https://docs.oracle.com/cd/E17952_01/mysql-8.4-en/mysqldump.html">mysqldump reference</a>
      and
      <a href="https://docs.oracle.com/cd/E17952_01/mysql-8.4-en/reloading-sql-format-dumps.html">SQL restore instructions</a>.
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
      driver: "mysql",
      database: "MySQL",
      utility: ['mysqldump'],
      snackbar: false,
      backupCommandSql: String.raw`mysqldump -h 127.0.0.1 -P 3306 -u myuser -pmypassword \
  --databases mydb > /tmp/dumps/dev_mydb.sql`,
      backupCommandGzip: String.raw`mysqldump -h 127.0.0.1 -P 3306 -u myuser -pmypassword \
  --databases mydb | gzip > /tmp/dumps/dev_mydb.sql.gz`,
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
          value: "Database selected for backup",
          type: "string",
          required: true,
          info: {text: '', link: ''}
        },
        {key: "user", value: "Database username", type: "string", required: true, info: {text: '', link: ''}},
        {
          key: "password",
          value: "Database user's password",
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
        {key: "port", value: "Database connection port", type: "integer", required: true, info: {text: '', link: ''}},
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
          value: "Compress the SQL stream with gzip to .sql.gz; otherwise produce .sql",
          type: "boolean",
          required: false,
          info: {text: '', link: ''}
        },
        {
          key: "remove_dump",
          value: "Inherits the global remote-dump cleanup policy; no intermediate directory is created",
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
            {key: 'host', value: "MySQL hostname or IP without a URI scheme or port; defaults to 127.0.0.1", type: "string", required: false},
            {key: 'source', value: "Full path to dump util", type: "string", required: false},
            {
              key: 'inc_tables',
              value: "Include only these tables, passed after the database name",
              type: "array",
              required: false
            },
            {
              key: 'exc_tables',
              value: "Exclude tables using --ignore-table=database.table; used only when inc_tables is omitted",
              type: "array",
              required: false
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
            link: ''
          }
        },
      ],
      yamlConfig: [],
      restoreDatabase: [
        {
          title: 'Restore the full-database SQL dump (password prompt)',
          value: '$ mysql -h 127.0.0.1 -P 3306 -u myuser -p < /tmp/dumps/dev_mydb.sql'
        },
        {
          title: 'Decompress and restore the full-database .sql.gz',
          value: '$ gzip -dc /tmp/dumps/dev_mydb.sql.gz > /tmp/dumps/dev_mydb.restore.sql && mysql -h 127.0.0.1 -P 3306 -u myuser -p < /tmp/dumps/dev_mydb.restore.sql'
        },
        {
          title: 'Restore a filtered SQL dump into an existing empty database',
          value: '$ mysql -h 127.0.0.1 -P 3306 -u myuser -p mydb_restored < /tmp/dumps/dev_mydb.sql'
        },
      ],
    }
  },
  computed: {
    configBase() {
      return {
        title: "My DB MySQL",
        name: "mydb",
        user: "myuser",
        password: "mypassword",
        port: 3306,
        driver: this.driver,
        server: "srv-mysql",
        format: "sql",
        archive: false,
        dir_remote: "/tmp/dumps",
        options: {
          host: "127.0.0.1",
        },
        storages: ["sftp", 'local'],
        remove_dump: true,
      }
    }
  },
  mounted() {
    this.yamlConfig = [
      {
        title: 'Default',
        value: {
          databases: {
            mysql_db: {
              ...this.configBase,
            }
          }
        }
      },
      {
        title: 'archive',
        value: {
          databases: {
            mysql_db: {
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
            mysql_db: {
              ...this.configBase,
              docker: {
                enabled: true,
                command: "docker compose --file /var/www/docker-compose.yaml exec -T mysql"
              }
            }
          }
        }
      },
      {
        title: 'shell',
        value: {
          databases: {
            mysql_db: {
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
            mysql_db: {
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
        title: 'include tables',
        value: {
          databases: {
            mysql_db: {
              ...this.configBase,
              options: {
                ...this.configBase.options,
                inc_tables: [
                  'table_1',
                  'table_2',
                ]
              }
            }
          }
        }
      },
      {
        title: 'exclude tables',
        value: {
          databases: {
            mysql_db: {
              ...this.configBase,
              options: {
                ...this.configBase.options,
                exc_tables: [
                  'table_1',
                  'table_2',
                ]
              }
            }
          }
        }
      },
      {
        title: 'All',
        value: {
          databases: {
            mysql_db: {
              ...this.configBase,
              archive: true,
              docker: {
                enabled: true,
                command: "docker compose --file /var/www/docker-compose.yaml exec -T mysql"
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
              }
            }
          }
        }
      }
    ]
  },
}
</script>
