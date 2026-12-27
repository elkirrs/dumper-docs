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
        Install compatible MongoDB Database Tools where mongodump runs and use
        an account with read/backup permissions for the selected database.
      </p>
      <p>
        With format: bson, the driver writes BSON and metadata files to
        options.data_dir/name, then creates a .tar.gz even if archive is false.
        With format: archive, mongodump writes a single native MongoDB archive:
        .gz with archive: true, or uncompressed .archive with archive: false.
        A native archive is not a tar file.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <v-alert variant="text" type="warning" density="compact">
      <p>
        The driver always selects name with --db. It does not add --oplog,
        so a dump taken during writes is not a consistent point-in-time
        snapshot. Pause writes when consistency is required.
      </p>
      <p>
        Use a dedicated, clean staging directory for options.data_dir, not
        MongoDB's live data directory. Existing files under data_dir/name
        are not cleared before dumping and may enter a BSON tar archive.
        With remove_dump enabled, that staging database directory is deleted
        only after tar succeeds; the source database is not deleted.
      </p>
      <p>
        With Docker, mongodump runs in the container, while tar and staging
        cleanup run on the SSH host. Mount dir_remote and, for BSON, data_dir
        at the same paths in both environments and grant the container and
        SSH users appropriate access. The current format: archive,
        archive: false branch does not apply the Docker wrapper; use it
        natively until this limitation is resolved.
      </p>
      <p>
        Credentials in these examples are placeholders. The current generator
        includes the password in the URI, which may be visible in process
        listings. Do not publish generated commands containing real credentials.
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
      inc_tables takes precedence over exc_tables even when explicitly set to
      an empty list. The generator repeats --collection for multiple included
      names, but mongodump documents a single collection selector, not a union
      of collections. Use one included collection per backup entry. Omit
      inc_tables entirely when using exc_tables.
    </p>
  </div>


  <div class="pb-5">
    <BackupCommand title="MongoDB BSON backup command" :command="backupCommandBson">
      <template #description>
        <p>
          Native example for mydb on 127.0.0.1:27017, with
          auth_source: admin, ssl: false, format: bson and remove_dump: true.
          The filename dev_mydb is an illustrative dump-template result.
        </p>
      </template>
      <template #notes>
        <p>
          mongodump writes mydb's BSON files and collection metadata under
          /tmp/dumps/mongo-data/mydb. tar creates /tmp/dumps/dev_mydb.tar.gz
          with mydb as its top-level directory, then the intermediate mydb
          directory is removed.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <BackupCommand title="MongoDB compressed native archive command" :command="backupCommandGzip">
      <template #description>
        <p>
          With format: archive and archive: true, mongodump creates
          /tmp/dumps/dev_mydb.gz directly using --archive and --gzip.
          There is no intermediate BSON directory or tar step.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <BackupCommand title="MongoDB uncompressed native archive command" :command="backupCommandArchive">
      <template #description>
        <p>
          With format: archive and archive: false, mongodump creates
          /tmp/dumps/dev_mydb.archive without --gzip. This example is native,
          not Docker-wrapped. Ensure /tmp/dumps exists and is writable for
          all examples.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <RestoreDatabase :items="restoreDatabase"/>
    <p>
      Extract BSON .tar.gz before using mongorestore. For native archives,
      pass --archive directly and add --gzip only for the compressed .gz.
      The examples map mydb.* to mydb_restored.*; use an empty target database
      and an account with restore permissions. They do not drop existing
      collections. --drop is destructive and is not needed for these examples.
    </p>
    <p>
      Use a target with the same MongoDB major version or compatible feature
      compatibility version as the source. Verify restored documents, indexes
      and collection options in an isolated environment. See the official
      <a href="https://www.mongodb.com/docs/database-tools/mongodump/">mongodump</a>
      and
      <a href="https://www.mongodb.com/docs/database-tools/mongorestore/">mongorestore</a>
      references.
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
      driver: "mongo",
      database: "MongoDB",
      utility: ['mongodump'],
      snackbar: false,
      backupCommandBson: String.raw`mongodump --uri "mongodb://myuser:change_me@127.0.0.1:27017/?authSource=admin" \
  --db mydb --out /tmp/dumps/mongo-data && \
tar -czf /tmp/dumps/dev_mydb.tar.gz -C /tmp/dumps/mongo-data mydb && \
rm -rf -- '/tmp/dumps/mongo-data/mydb'`,
      backupCommandGzip: String.raw`mongodump --uri "mongodb://myuser:change_me@127.0.0.1:27017/?authSource=admin" \
  --db mydb --archive=/tmp/dumps/dev_mydb.gz --gzip`,
      backupCommandArchive: String.raw`mongodump --uri "mongodb://myuser:change_me@127.0.0.1:27017/?authSource=admin" \
  --db mydb --archive=/tmp/dumps/dev_mydb.archive`,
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
          value: "Database selected by --db",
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
          info: {text: 'Format list: "bson", "archive"', link: ''}
        },
        {
          key: "archive",
          value: "Enable --gzip for format: archive; BSON output is always packed as .tar.gz",
          type: "boolean",
          required: false,
          info: {text: '', link: ''}
        },
        {
          key: "remove_dump",
          value: "Remove the BSON staging database directory after successful tar; inherits global settings",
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
          key: "options",
          value: "Additional options for the database",
          type: "object",
          required: false,
          info: {text: '', link: ''},
          sub: [
            {key: 'host', value: "MongoDB hostname or IP, without a URI scheme or port; defaults to 127.0.0.1", type: "string", required: false},
            {key: 'auth_source', value: "Authentication database where the user is defined (for example admin)", type: "string", required: false},
            {key: 'ssl', value: "Add ssl=true to the URI to enable TLS; defaults to false", type: "boolean", required: false},
            {key: 'source', value: "Full path to dump util", type: "string", required: false},
            {key: 'data_dir', value: "Dedicated staging root for BSON output; not MongoDB's live data directory. Defaults to ./", type: "string", required: false},
            {
              key: 'inc_tables',
              value: "Collection selection, forwarded as --collection; use one collection per backup entry",
              type: "array",
              required: false
            },
            {
              key: 'exc_tables',
              value: "Exclude collections using repeated --excludeCollection; used only when inc_tables is omitted",
              type: "array",
              required: false
            },
          ],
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
          info: {
            text: 'default value from global settings (if the default value is not set, then "./" is used.)',
            link: ''
          }
        },
      ],
      yamlConfig: [],
      restoreDatabase: [
        {
          title: 'Extract and restore BSON .tar.gz into a new database',
          value: '$ mkdir -p /tmp/restore-mongo && tar -xzf /tmp/dumps/dev_mydb.tar.gz -C /tmp/restore-mongo && mongorestore --uri "mongodb://myuser:change_me@127.0.0.1:27017/?authSource=admin" --nsInclude="mydb.*" --nsFrom="mydb.*" --nsTo="mydb_restored.*" /tmp/restore-mongo'
        },
        {
          title: 'Restore a compressed native archive into a new database',
          value: '$ mongorestore --uri "mongodb://myuser:change_me@127.0.0.1:27017/?authSource=admin" --archive=/tmp/dumps/dev_mydb.gz --gzip --nsInclude="mydb.*" --nsFrom="mydb.*" --nsTo="mydb_restored.*"'
        },
        {
          title: 'Restore an uncompressed native archive into a new database',
          value: '$ mongorestore --uri "mongodb://myuser:change_me@127.0.0.1:27017/?authSource=admin" --archive=/tmp/dumps/dev_mydb.archive --nsInclude="mydb.*" --nsFrom="mydb.*" --nsTo="mydb_restored.*"'
        },
      ],
    }
  },
  computed: {
    configBase() {
      return {
        title: "My DB MongoDB",
        name: "mydb",
        user: "myuser",
        password: "change_me",
        port: 27017,
        driver: this.driver,
        server: "srv-mongo-db",
        format: "bson",
        archive: true,
        dir_remote: "/tmp/dumps",
        options: {
          host: "127.0.0.1",
          auth_source: "admin",
          ssl: false,
          data_dir: "/tmp/dumps/mongo-data",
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
            mongo_db: {
              ...this.configBase,
            }
          }
        }
      },
      {
        title: 'options',
        value: {
          databases: {
            mongo_db: {
              ...this.configBase,
              options: {
                ...this.configBase.options,
                auth_source: 'admin',
                ssl: true
              }
            }
          }
        }
      },
      {
        title: 'compressed native archive',
        value: {
          databases: {
            mongo_db: {
              ...this.configBase,
              format: 'archive',
              archive: true
            }
          }
        }
      },
      {
        title: 'uncompressed native archive (native only)',
        value: {
          databases: {
            mongo_db: {
              ...this.configBase,
              format: 'archive',
              archive: false
            }
          }
        }
      },
      {
        title: 'docker',
        value: {
          databases: {
            mongo_db: {
              ...this.configBase,
              docker: {
                enabled: true,
                command: "docker compose --file /var/www/docker-compose.yaml exec -T mongo"
              }
            }
          }
        }
      },
      {
        title: 'shell',
        value: {
          databases: {
            mongo_db: {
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
            mongo_db: {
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
        title: 'include one collection',
        value: {
          databases: {
            mongo_db: {
              ...this.configBase,
              options: {
                ...this.configBase.options,
                inc_tables: [
                  'collection_1',
                ]
              }
            }
          }
        }
      },
      {
        title: 'exclude collections',
        value: {
          databases: {
            mongo_db: {
              ...this.configBase,
              options: {
                ...this.configBase.options,
                exc_tables: [
                  'collection_1',
                  'collection_2',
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
            mongo_db: {
              ...this.configBase,
              archive: true,
              options: {
                ...this.configBase.options,
                auth_source: 'admin',
                ssl: true
              },
              docker: {
                enabled: true,
                command: "docker compose --file /var/www/docker-compose.yaml exec -T mongo"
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
            mongo_db: {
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
