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
      <p>The final backup file is always .tar.gz, regardless of the archive flag.</p>
      <p>
        Dumper registers an fs snapshot repository, requests a snapshot with
        wait_for_completion=true, and archives the repository directory.
        Repository names come from the generated dump filename; snapshot names
        are Unix timestamps. With indices omitted, all indices are selected.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <v-alert variant="text" type="warning" density="compact">
      <p>
        Configure path.repo in Elasticsearch to allow snap_path. The repository
        directory must be accessible to all relevant master and data nodes.
        Elasticsearch needs write access; the SSH user needs read access and
        permission to create archives in dir_remote and remove the repository.
      </p>
      <p>
        With Docker, the configured Docker command wraps the initial repository
        lookup and registration commands. Other snapshot calls, tar, and final
        cleanup run on the SSH host. The endpoint must be reachable from both
        environments, and snap_path must refer to the same bind-mounted location.
      </p>
      <p>
        Use a new, dedicated repository name and directory on every run.
        The current generator unregisters the repository and recursively deletes
        its directory regardless of remove_dump. Never reuse valuable repository
        data. Prevent concurrent writes while archiving the repository.
      </p>
      <p>
        Only the initial GET uses curl -f. Later HTTP error responses and failed
        snapshot states are not explicitly validated by the generator; a zero
        shell exit status alone does not prove the backup is valid. Validate
        snapshots and test restoration. Without authentication or certificate
        options the generator adds -k; use that only in a disposable test setup.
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
          This example runs on the SSH server against an unauthenticated test
          instance at 127.0.0.1:9200. It snapshots filler_data_* into a dedicated
          repository under /tmp/dumper-elastic-native. The dump name and Unix
          timestamp shown here are examples; they change for each backup.
        </p>
      </template>
      <template #notes>
        <p>
          The result is /tmp/dumps/dev_elastic_native.tar.gz. The repeated
          repository PUT requests reflect the current generator. The final
          DELETE unregisters the repository, and rm removes its files after
          archiving. The archive remains for subsequent processing.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <RestoreDatabase :items="restoreDatabase"/>
    <p>
      Extract the complete repository archive into an allowed path.repo location
      before registering it. The example registers a read-only repository,
      lists its snapshots, and restores the selected snapshot with global state
      excluded. Replace the example timestamp with a snapshot returned by GET.
      Check Elasticsearch and index-version compatibility; resolve conflicts
      with existing open indices before restoring. Apply authentication and TLS
      settings appropriate to the target cluster.
    </p>
    <p>
      See the
      <a href="https://www.elastic.co/docs/deploy-manage/tools/snapshot-and-restore">
        Elasticsearch snapshot and restore documentation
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
      driver: "elastic",
      database: "Elasticsearch",
      utility: ['curl'],
      backupCommand: String.raw`curl -f -X GET http://127.0.0.1:9200/_snapshot/dev_elastic_native -k || \
curl -X PUT http://127.0.0.1:9200/_snapshot/dev_elastic_native \
  -H "Content-Type: application/json" \
  -d '{"settings":{"location":"/tmp/dumper-elastic-native/dev_elastic_native"},"type":"fs"}' -k && \
curl -X PUT 'http://127.0.0.1:9200/_snapshot/dev_elastic_native/1798097941?wait_for_completion=true' \
  -H "Content-Type: application/json" \
  -d '{"ignore_unavailable":false,"include_global_state":false,"indices":"filler_data_*"}' -k && \
curl -X PUT http://127.0.0.1:9200/_snapshot/dev_elastic_native \
  -H "Content-Type: application/json" \
  -d '{"settings":{"location":"/tmp/dumper-elastic-native/dev_elastic_native"},"type":"fs"}' -k && \
tar -czf /tmp/dumps/dev_elastic_native.tar.gz \
  -C /tmp/dumper-elastic-native dev_elastic_native && \
curl -X PUT http://127.0.0.1:9200/_snapshot/dev_elastic_native \
  -H "Content-Type: application/json" \
  -d '{"settings":{"location":"/tmp/dumper-elastic-native/dev_elastic_native"},"type":"fs"}' -k && \
curl -X DELETE http://127.0.0.1:9200/_snapshot/dev_elastic_native \
  -H "Content-Type: application/json" -k && \
rm -Rf /tmp/dumper-elastic-native/dev_elastic_native`,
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
          value: "Logical backup name used in the dump filename template; the generated filename becomes the repository name",
          type: "string",
          required: true,
          info: {text: '', link: ''}
        },
        {
          key: "user",
          value: "Database user's name (for auth)",
          type: "string",
          required: false,
          info: {text: 'required if set password', link: ''}
        },
        {
          key: "password",
          value: "Database user's password (for auth)",
          type: "string",
          required: false,
          info: {text: 'required if set user', link: ''}
        },
        {
          key: "token",
          value: "Complete Authorization header value, for example ApiKey TOKEN or Bearer TOKEN",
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
        {
          key: "driver",
          value: "Driver database",
          type: "string",
          required: true,
          info: {text: '', link: ''}
        },
        {
          key: "port",
          value: "Elasticsearch HTTP API port; default 9200",
          type: "string",
          required: false,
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
          value: "Remote archive cleanup after processing; does not control the generator's repository deletion",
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
            {key: 'host', value: "Elasticsearch URL including http:// or https://, without the port", type: "string", required: false, info: {text: "Default http://127.0.0.1"}},
            {key: 'ca_crt_path', value: "Path to file a CA that elasticsearch trusts", type: "string", required: false},
            {key: 'cert_path', value: "Path to file client certificate", type: "string", required: false},
            {key: 'key_path', value: "Path to file private key", type: "string", required: false},
            {key: 'key_pass', value: "Password supplied with the client certificate to curl --cert", type: "string", required: false},
            {key: 'snap_path', value: "Path to snapshot dir", type: "string", required: false, info: {text: "Default set from dir_remote"}},
            {key: 'indices', value: "Create the dump include only indexes from this list", type: "array", required: false},
            {
              key: 'ignore_unavailable',
              value: "Allows you to take a snapshot, even if some indexes are missing or unavailable.", 
              type: "bool", 
              required: false,
              info: {text: "Default value: false"}
            },
            {
              key: 'include_global_state', 
              value: "Determines whether to include the global cluster state in the snapshot", 
              type: "bool", 
              required: false,
              info: {text: "Default value: false"}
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
          title: 'Use this command to restore database',
          value: String.raw`curl -f -X PUT http://127.0.0.1:9200/_snapshot/restored_repository \
  -H "Content-Type: application/json" \
  -d '{"type":"fs","settings":{"location":"/tmp/dumper-elastic-native/dev_elastic_native","readonly":true}}' && \
curl -f http://127.0.0.1:9200/_snapshot/restored_repository/_all && \
curl -f -X POST http://127.0.0.1:9200/_snapshot/restored_repository/1798097941/_restore \
  -H "Content-Type: application/json" -d '{"include_global_state":false}'`
        },
      ],
    }
  },
  computed: {
    configBase() {
      return {
        title: "Elasticsearch",
        name: "elastic_native",
        driver: this.driver,
        server: "srv-elasticsearch",
        format: "tar",
        port: 9200,
        storages: ["sftp", 'local'],
        remove_dump: true,
        dir_remote: "/tmp/dumps",
        options: {
          host: "http://127.0.0.1",
          snap_path: "/tmp/dumper-elastic-native",
          indices: ["filler_data_*"],
          ignore_unavailable: false,
          include_global_state: false,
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
            elasticsearch_db: {
              ...this.configBase,
            }
          }
        }
      },
      {
        title: 'archive',
        value: {
          databases: {
            elasticsearch_db: {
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
            elasticsearch_db: {
              ...this.configBase,
              docker: {
                enabled: true,
                command: "docker compose --file /var/www/docker-compose.yaml exec -T elasticsearch"
              }
            }
          }
        }
      },
      {
        title: 'shell',
        value: {
          databases: {
            elasticsearch_db: {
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
            elasticsearch_db: {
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
              elasticsearch_db: {
                ...
                  this.configBase,
                archive:
                  true,
                docker:
                  {
                    enabled: true,
                    command:
                      "docker compose --file /var/www/docker-compose.yaml exec -T elasticsearch"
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
              elasticsearch_db: {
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
