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
        Use a compatible neo4j-admin installation with access to the database
        files and configuration. The current driver uses the Neo4j 5-style
        database dump command, not Enterprise online backup. Database
        connection credentials, host and port are not used.
      </p>
      <p>
        neo4j-admin creates name.dump in dir_remote, then the SSH host renames
        it to the dump-template filename. With archive enabled, gzip compresses
        that file. The current generator names the result .dump.tar.gz, but it
        is a gzip-compressed .dump, not a tar archive.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <v-alert variant="text" type="warning" density="compact">
      <p>
        The selected database must be offline. For Community Edition, stop
        the whole DBMS before dumping. The driver does not stop or restart
        Neo4j automatically; arrange downtime explicitly or use suitable
        shell hooks, and ensure the service is restarted if backup fails.
      </p>
      <p>
        Run neo4j-admin as the Neo4j service user, using the installation's
        configuration. Create dir_remote beforehand with restrictive
        permissions. Both that user and the SSH user need appropriate access:
        mv, gzip and intermediate-file removal run on the SSH host.
        A leftover name.dump can make a subsequent dump fail because the
        generator does not request overwrite.
      </p>
      <p>
        For Docker Community deployments, stop the database container and run
        neo4j-admin in a separate temporary container using the same data volume
        and a compatible image. Do not use docker compose exec on a stopped
        container. Mount dir_remote at the same path inside the helper and on
        the host so the SSH-side mv and gzip can access its output.
      </p>
      <p>
        A dump contains the selected database's contents, not a complete DBMS
        installation or users/roles metadata. Plan system database and
        security metadata recovery separately. See the
        <a href="https://neo4j.com/docs/operations-manual/current/backup-restore/offline-backup/">
          Neo4j offline backup documentation
        </a>.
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
    <BackupCommand title="Neo4j native dump command" :command="backupCommandDump">
      <template #description>
        <p>
          Example for a stopped native Neo4j installation with configuration
          in /etc/neo4j, name: neo4j, format: dump and archive: false.
          options.source includes the service-user and configuration prefix.
          dev_neo4j is an illustrative dump-template filename.
        </p>
      </template>
      <template #notes>
        <p>
          Ensure /tmp/dumper-neo4j/native already exists with suitable
          permissions. neo4j-admin creates neo4j.dump, then the SSH user
          renames it to dev_neo4j.dump. This command does not stop the service.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <BackupCommand title="Neo4j compressed dump command" :command="backupCommandGzip">
      <template #description>
        <p>
          With archive: true and remove_dump: true, the driver compresses
          dev_neo4j.dump to dev_neo4j.dump.tar.gz and removes the intermediate
          .dump only after gzip succeeds. The source database is not deleted.
          Use gzip, not tar, to decompress the result.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <RestoreDatabase :items="restoreDatabase"/>
    <p>
      Use an isolated target installation and a compatible Neo4j version.
      Choose one preparation command matching your backup format; it creates
      a new restore directory and places the archive there as neo4j.dump,
      the filename expected when loading the database named neo4j.
      Inspect it with --info before loading.
    </p>
    <p>
      The target database must be offline; stop the entire Community DBMS.
      The load example does not overwrite an existing database. Replacing
      one requires an explicit --overwrite-destination=true and destroys
      the existing database contents. Back up the target before doing so.
      Run load as the Neo4j service user and restore its configuration and
      filesystem permissions as needed.
    </p>
    <p>
      In Enterprise Edition, a newly loaded database must also be registered
      with CREATE DATABASE against the system database after loading.
      Cluster recovery needs the separate Neo4j seeding procedure.
      Verify the loaded database before returning it to service. See the
      <a href="https://neo4j.com/docs/operations-manual/current/backup-restore/restore-dump/">
        Neo4j dump restore instructions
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
      driver: "neo4j",
      database: "Neo4j",
      utility: ['neo4j-admin'],
      snackbar: false,
      backupCommandDump: String.raw`sudo -A -u neo4j env NEO4J_CONF=/etc/neo4j neo4j-admin \
  database dump neo4j --to-path=/tmp/dumper-neo4j/native && \
mv /tmp/dumper-neo4j/native/neo4j.dump /tmp/dumper-neo4j/native/dev_neo4j.dump`,
      backupCommandGzip: String.raw`sudo -A -u neo4j env NEO4J_CONF=/etc/neo4j neo4j-admin \
  database dump neo4j --to-path=/tmp/dumper-neo4j/native && \
mv /tmp/dumper-neo4j/native/neo4j.dump /tmp/dumper-neo4j/native/dev_neo4j.dump && \
gzip -c /tmp/dumper-neo4j/native/dev_neo4j.dump > /tmp/dumper-neo4j/native/dev_neo4j.dump.tar.gz && \
rm /tmp/dumper-neo4j/native/dev_neo4j.dump`,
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
          value: "Name of the offline database to dump",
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
        {key: "driver", value: "Driver database", type: "string", required: true, info: {text: '', link: ''}},
        {
          key: "format",
          value: "Database dump format",
          type: "string",
          required: true,
          info: {text: 'Format list: "dump"', link: ''}
        },
        {
          key: "archive",
          value: "Compress the native .dump with gzip; current output extension is .dump.tar.gz, not a tar format",
          type: "boolean",
          required: false,
          info: {text: '', link: ''}
        },
        {
          key: "remove_dump",
          value: "Remove the intermediate .dump after successful gzip compression; inherits global settings",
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
            {key: 'source', value: "neo4j-admin command or path; may include a service-user/configuration prefix as shown in the native example", type: "string", required: false},
          ],
        },
        {
          key: "dir_remote",
          value: "Existing local output directory visible to neo4j-admin and the SSH user",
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
          title: 'Prepare an uncompressed .dump (choose one preparation variant)',
          value: '$ sudo -A -u neo4j mkdir -m 700 /tmp/dumper-neo4j/restore && sudo -A -u neo4j cp /tmp/dumper-neo4j/native/dev_neo4j.dump /tmp/dumper-neo4j/restore/neo4j.dump'
        },
        {
          title: 'Prepare a gzip-compressed .dump.tar.gz',
          value: '$ sudo -A -u neo4j mkdir -m 700 /tmp/dumper-neo4j/restore && sudo -A -u neo4j cp /tmp/dumper-neo4j/native/dev_neo4j.dump.tar.gz /tmp/dumper-neo4j/restore/neo4j.dump.gz && sudo -A -u neo4j gzip -d /tmp/dumper-neo4j/restore/neo4j.dump.gz'
        },
        {
          title: 'Inspect the prepared dump without loading it',
          value: '$ sudo -A -u neo4j env NEO4J_CONF=/etc/neo4j neo4j-admin database load neo4j --from-path=/tmp/dumper-neo4j/restore --info'
        },
        {
          title: 'Load into an offline target without overwriting existing data',
          value: '$ sudo -A -u neo4j env NEO4J_CONF=/etc/neo4j neo4j-admin database load neo4j --from-path=/tmp/dumper-neo4j/restore'
        },
      ],
    }
  },
  computed: {
    configBase() {
      return {
        title: "My Neo4j DB",
        name: "neo4j",
        driver: this.driver,
        server: "srv-neo4j",
        format: "dump",
        archive: false,
        dir_remote: "/tmp/dumper-neo4j/native",
        options: {
          source: "sudo -A -u neo4j env NEO4J_CONF=/etc/neo4j neo4j-admin",
        },
        storages: ["sftp", 'local'],
        remove_dump: true,
      }
    },
    configDocker() {
      return {
        ...this.configBase,
        dir_remote: "/tmp/dumper-neo4j/container",
        options: {
          source: "sudo -A docker run --rm -v dumper-test-neo4jdata-v2:/data -v /tmp/dumper-neo4j/container:/tmp/dumper-neo4j/container neo4j:5.26 neo4j-admin",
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
            neo4j_db: {
              ...this.configBase,
            }
          }
        }
      },
      {
        title: 'archive',
        value: {
          databases: {
            neo4j_db: {
              ...this.configBase,
              archive: true
            }
          }
        }
      },
      {
        title: 'offline Docker volume (adjust image and volume)',
        value: {
          databases: {
            neo4j_db: {
              ...this.configDocker,
            }
          }
        }
      },
      {
        title: 'native service stop/start hooks',
        value: {
          databases: {
            neo4j_db: {
              ...this.configBase,
              shell: {
                enabled: true,
                after: 'sudo -A systemctl start neo4j',
                before: 'sudo -A systemctl stop neo4j',
              }
            }
          }
        }
      },
      {
        title: 'encrypt',
        value: {
          databases: {
            neo4j_db: {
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
        title: 'native (archive, shell and encryption)',
        value:
          {
            databases: {
              neo4j_db: {
                ...
                  this.configBase,
                archive:
                  true,
                shell: {
                  enabled: true,
                  after:
                    'sudo -A systemctl start neo4j',
                  before:
                    'sudo -A systemctl stop neo4j',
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
              neo4j_db: {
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
