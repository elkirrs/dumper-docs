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
        Install a compatible pg_dump client where the command runs. pg_dump
        creates a consistent logical snapshot of one database while it is in
        use; it does not include cluster-wide roles or tablespaces.
      </p>
      <p>
        format: plain creates SQL (.sql), or .sql.gz when archive: true.
        format: dump creates a pg_dump custom archive (.dump), and format: tar
        creates a pg_dump tar archive (.tar). archive only adds gzip to plain
        SQL; it does not gzip the custom or tar formats. Custom archives are
        compressed by PostgreSQL by default.
      </p>
      <p>
        The generator always connects to 127.0.0.1 and does not use
        options.host. For Docker, pg_dump runs inside the container; output
        redirection to the backup file runs on the SSH host. The database
        endpoint must be reachable at 127.0.0.1:port from the command's
        execution environment.
      </p>
      <p>
        The password is embedded unescaped in the PostgreSQL connection URI
        and may be visible in process listings. URI-reserved characters in
        credentials can also break the connection. Do not expose generated
        commands containing real passwords.
      </p>
      <p>
        The command always passes --clean --if-exists --no-owner. For plain
        SQL, the dump contains DROP statements for dumped objects. For archive
        formats pg_dump ignores --clean; use the corresponding pg_restore
        options when restoring. No database --create option is emitted.
      </p>
      <p>
        When archive: true for plain SQL, pg_dump is piped to gzip without
        pipefail. A successful gzip status can hide a pg_dump failure; inspect
        stderr and verify the resulting dump by restoring it.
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
      inc_tables takes precedence over exc_tables, including when set to an
      empty list. Both options are emitted as public.table_name; the generator
      currently hard-codes the public schema. No effective table filters means
      the entire selected database is dumped.
    </p>
  </div>

  <div class="pb-5">
    <BackupCommand title="PostgreSQL plain SQL backup command" :command="backupCommandPlain">
      <template #description>
        <p>
          Native example for mydb on 127.0.0.1:5432, format: plain and
          archive: false. The myuser/mypassword credentials are placeholders.
        </p>
      </template>
      <template #notes>
        <p>
          The SQL dump is written directly to /tmp/dumps/dev_mydb.sql.
          Ensure that directory exists and is writable.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <BackupCommand title="PostgreSQL gzipped plain SQL backup command" :command="backupCommandGzip">
      <template #description>
        <p>
          This is format: plain with archive: true. It creates
          /tmp/dumps/dev_mydb.sql.gz; this is gzip, not a pg_dump archive
          format.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <BackupCommand title="PostgreSQL custom archive backup command" :command="backupCommandCustom">
      <template #description>
        <p>
          format: dump selects pg_dump -Fc and writes
          /tmp/dumps/dev_mydb.dump. PostgreSQL compresses this custom format by
          default; archive does not add another gzip layer.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <BackupCommand title="PostgreSQL tar archive backup command" :command="backupCommandTar">
      <template #description>
        <p>
          format: tar selects pg_dump -Ft and writes
          /tmp/dumps/dev_mydb.tar. This is a pg_dump tar-format archive, not a
          gzip-compressed tarball.
        </p>
      </template>
    </BackupCommand>
  </div>


  <div class="pb-5">
    <RestoreDatabase :items="restoreDatabase"/>
    <p>
      The plain dump includes DROP statements for objects it contains. The
      examples restore into a separately created, empty mydb_restore database;
      plain-format SQL has no CREATE DATABASE command. For filtered dumps,
      the same selected tables are dropped and recreated in the target.
    </p>
    <p>
      pg_restore archives are loaded with pg_restore, not psql. The generator
      omits ownership commands, so restored objects belong to the restore user.
      Run the commands against a compatible PostgreSQL server, create required
      roles/extensions beforehand, and verify recovery on an isolated target.
      pg_dump does not back up cluster-wide roles or tablespaces; use pg_dumpall
      separately if those must be preserved. Only restore trusted dump files:
      SQL and archive restores can execute source-superuser-selected commands.
      See the official
      <a href="https://www.postgresql.org/docs/current/app-pgdump.html">pg_dump reference</a>,
      <a href="https://www.postgresql.org/docs/current/app-pgrestore.html">pg_restore reference</a>
      and
      <a href="https://www.postgresql.org/docs/current/backup-dump.html">SQL dump guide</a>.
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
      driver: "psql",
      database: "Postgres",
      utility: ['pg_dump', 'pg_restore'],
      snackbar: false,
      backupCommandPlain: String.raw`pg_dump --dbname=postgresql://myuser:mypassword@127.0.0.1:5432/mydb \
  --clean --if-exists --no-owner -Fp > /tmp/dumps/dev_mydb.sql`,
      backupCommandGzip: String.raw`pg_dump --dbname=postgresql://myuser:mypassword@127.0.0.1:5432/mydb \
  --clean --if-exists --no-owner -Fp | gzip > /tmp/dumps/dev_mydb.sql.gz`,
      backupCommandCustom: String.raw`pg_dump --dbname=postgresql://myuser:mypassword@127.0.0.1:5432/mydb \
  --clean --if-exists --no-owner -Fc > /tmp/dumps/dev_mydb.dump`,
      backupCommandTar: String.raw`pg_dump --dbname=postgresql://myuser:mypassword@127.0.0.1:5432/mydb \
  --clean --if-exists --no-owner -Ft > /tmp/dumps/dev_mydb.tar`,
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
          info: {text: 'Format list: "plain", "dump", "tar"', link: ''}
        },
        {
          key: "archive",
          value: "For plain format only, gzip the SQL output to .sql.gz; dump and tar formats are not additionally compressed",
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
            {
              key: 'inc_tables',
              value: "Include only these tables in the public schema; takes precedence over exc_tables",
              type: "array",
              required: false
            },
            {
              key: 'exc_tables',
              value: "Exclude these tables from the public schema, only when inc_tables is omitted",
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
          title: 'Create a new target database for plain SQL',
          value: '$ createdb -h 127.0.0.1 -p 5432 -U myuser mydb_restore'
        },
        {
          title: 'Restore plain SQL into the target database',
          value: '$ psql -X --set ON_ERROR_STOP=on -h 127.0.0.1 -p 5432 -U myuser -d mydb_restore -f /tmp/dumps/dev_mydb.sql'
        },
        {
          title: 'Decompress and restore plain SQL',
          value: '$ set -o pipefail && gzip -dc /tmp/dumps/dev_mydb.sql.gz | psql -X --set ON_ERROR_STOP=on -h 127.0.0.1 -p 5432 -U myuser -d mydb_restore'
        },
        {
          title: 'Create target and restore custom-format archive',
          value: '$ createdb -h 127.0.0.1 -p 5432 -U myuser mydb_restore && pg_restore --clean --if-exists --no-owner -h 127.0.0.1 -p 5432 -U myuser -d mydb_restore /tmp/dumps/dev_mydb.dump'
        },
        {
          title: 'Restore tar-format archive into the target database',
          value: '$ pg_restore --clean --if-exists --no-owner -h 127.0.0.1 -p 5432 -U myuser -d mydb_restore /tmp/dumps/dev_mydb.tar'
        },
      ],
    }
  },
  computed: {
    configBase() {
      return {
        title: "My DB PSQL",
        name: "mydb",
        user: "myuser",
        password: "mypassword",
        port: 5432,
        driver: this.driver,
        server: "srv-psql",
        format: "plain",
        archive: false,
        dir_remote: "/tmp/dumps",
        storages: ["sftp"],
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
            psql_db: {
              ...this.configBase,
            }
          }
        }
      },
      {
        title: 'archive',
        value: {
          databases: {
            psql_db: {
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
            psql_db: {
              ...this.configBase,
              docker: {
                enabled: true,
                command: "docker compose --file /var/www/docker-compose.yaml exec -T postgres"
              }
            }
          }
        }
      },
      {
        title: 'shell',
        value: {
          databases: {
            psql_db: {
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
            psql_db: {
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
            psql_db: {
              ...this.configBase,
              options: {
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
            psql_db: {
              ...this.configBase,
              options: {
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
            psql_db: {
              ...this.configBase,
              archive: true,
              docker: {
                enabled: true,
                command: "docker compose --file /var/www/docker-compose.yaml exec -T postgres"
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
            psql_db: {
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
