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
      <p>The final backup file is always a .tar.gz archive, regardless of the archive flag.</p>
      <p>
        Dumper creates a tagged snapshot with nodetool, then archives only files
        from that tag. With options.inc_tables, only the listed tables are
        included. Older snapshots are excluded. The archive preserves paths
        such as keyspace/table-id/snapshots/tag/file.
      </p>
      <p>
        The remote shell must support Bash process substitution. Archiving uses
        tar --null --files-from &lt;(cd ... &amp;&amp; find ... -print0) to preserve
        filenames. Both tar and find exit statuses are checked; a failed run
        may leave a partial archive that must not be used for restoration.
      </p>
      <p>Snapshots are local to a Cassandra node; back up each required cluster node.</p>
    </v-alert>
  </div>

  <div class="pb-5">
    <v-alert variant="text" type="warning" density="compact">
      <p>
        With Docker, nodetool runs inside the container, but tar and find run
        on the SSH host. Bind-mount the Cassandra data directory to the host
        and set dir_remote to that host directory. The SSH user needs read
        access to snapshot files and write access to the archive directory.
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
          This native example runs in Bash on the SSH server. It backs up the
          dumper_test keyspace from /var/lib/cassandra/data using the example tag
          dev_vm-2_srv_dumper_test. Dumper generates the tag from the configured
          filename template; use a unique tag for each backup.
        </p>
      </template>
      <template #notes>
        <p>
          The output is /var/lib/cassandra/data/dev_vm-2_srv_dumper_test.tar.gz.
          With remove_dump enabled, clearsnapshot runs only after successful
          archiving and file discovery; it removes the snapshot, not the archive.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <RestoreDatabase :items="restoreDatabase"/>
    <p>
      The example below is a destructive, single-table restore outline:
      TRUNCATE removes existing table data. Extract the archive first, restore
      the required schema, and replace the snapshot and destination paths with
      the actual table directories. Restore permissions for the Cassandra user.
      Follow the
      <a href="https://cassandra.apache.org/doc/stable/cassandra/managing/operating/backups.html">
        Apache Cassandra backup and restore documentation
      </a>
      for your version and deployment.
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
      driver: "cassandra",
      database: "Apache Cassandra",
      utility: ['nodetool'],
      backupCommand: String.raw`nodetool snapshot -t 'dev_vm-2_srv_dumper_test' 'dumper_test' && \
(
  tar -czf '/var/lib/cassandra/data/dev_vm-2_srv_dumper_test.tar.gz' \
    -C '/var/lib/cassandra/data' --null \
    --files-from <(cd '/var/lib/cassandra/data' && \
      find 'dumper_test' -type f \
        -path '*/snapshots/dev_vm-2_srv_dumper_test/*' -print0)
  archive_status=$?
  wait "$!"
  find_status=$?
  [ "$find_status" -eq 0 ] || exit "$find_status"
  exit "$archive_status"
) && nodetool clearsnapshot -t 'dev_vm-2_srv_dumper_test'`,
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
          value: "Database name (keyspace name)",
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
          info: {text: 'Format list: "tar"', link: ''}
        },
        {
          key: "remove_dump",
          value: "Clear the tagged snapshot after successful archiving (default true)",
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
            {key: 'inc_tables', value: "Table names within the configured keyspace to snapshot and archive; omitted means all tables", type: "array", required: false},
          ],
        },
        {
          key: "dir_remote",
          value: "Host Cassandra data directory containing the keyspace directories; archives are written here",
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
          title: 'Use this command to restore database',
          value: '$ nodetool disableautocompaction testks events \\\n'
           + ' && cqlsh --execute "TRUNCATE testks.events;" \\\n'
           + ' && cp extracted/testks/events-table-id/snapshots/tag/*.db table-dir/ \\\n'
           + ' && nodetool refresh testks events \\\n'
           + ' && nodetool enableautocompaction testks events'
        },
      ],
    }
  },
  computed: {
    configBase() {
      return {
        title: "Cassandra DB",
        name: "testks",
        driver: this.driver,
        server: "srv-cassandra",
        format: "tar",
        storages: ["sftp", 'local'],
        remove_dump: true,
        dir_remote: "/opt/cassandra/data/data",
      }
    }
  },
  mounted() {
    this.yamlConfig = [
      {
        title: 'Default',
        value: {
          databases: {
            cassandra_db: {
              ...this.configBase,
            }
          }
        }
      },
      {
        title: 'Selected tables',
        value: {
          databases: {
            cassandra_db: {
              ...this.configBase,
              options: {
                inc_tables: ["events", "users"],
              }
            }
          }
        }
      },
      {
        title: 'archive',
        value: {
          databases: {
            cassandra_db: {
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
            cassandra_db: {
              ...this.configBase,
              dir_remote: "/srv/cassandra/data",
              docker: {
                enabled: true,
                command: "docker compose --file /var/www/docker-compose.yaml exec -T cassandra"
              }
            }
          }
        }
      },
      {
        title: 'shell',
        value: {
          databases: {
            cassandra_db: {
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
            cassandra_db: {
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
              cassandra_db: {
                ...
                  this.configBase,
                archive:
                  true,
                docker:
                  {
                    enabled: true,
                    command:
                      "docker compose --file /var/www/docker-compose.yaml exec -T cassandra"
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
              cassandra_db: {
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
