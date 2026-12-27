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
        Install curl where the OpenSearch REST API is reachable. Dumper creates
        a filesystem snapshot repository, requests a snapshot, then packages
        the repository directory as .tar.gz. The repository name and snapshot
        directory use the generated dump name, not database.name.
      </p>
      <p>
        The snapshot ID is a Unix timestamp generated at runtime. indices
        defaults to *; include_global_state and ignore_unavailable are passed
        to the snapshot API.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <v-alert variant="text" type="warning" density="compact">
      <p>
        Configure path.repo in opensearch.yml to include snap_path, then
        restart every cluster-manager and data node. The same filesystem path
        must be mounted and writable by OpenSearch on every relevant node.
      </p>
      <p>
        With Docker, curl runs in the container; tar and cleanup run on the SSH
        host. Mount snap_path at the same path inside OpenSearch and on the
        host. Ensure both the OpenSearch and SSH users have appropriate access.
      </p>
      <p>
        The generator uses curl -k when no authentication or certificate
        options are configured, disabling TLS certificate verification.
        Configure trusted TLS and authentication for production. Credentials
        passed on a command line may be visible to local process inspection.
      </p>
      <p>
        The current command does not check the snapshot's final state, and
        unregisters the temporary repository and removes its directory after
        archiving regardless of remove_dump. Verify the archive before relying
        on it.
      </p>
      <p>
        Use a dedicated temporary repository name for each backup configuration.
        If a repository with that name already exists, the generator reuses it
        without checking its location, then unregisters it after the archive.
        Do not point this job at a persistent repository registration.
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
    <BackupCommand title="OpenSearch filesystem snapshot backup command" :command="backupCommand">
      <template #description>
        <p>
          Example for OpenSearch at http://127.0.0.1:9202, repository
          opensearch_native, snapshot ID 1797877957 and indices
          filler_data_*. This is an unauthenticated localhost test example.
        </p>
      </template>
      <template #notes>
        <p>
          Registering a filesystem repository requires snap_path to be listed
          in path.repo and accessible at that path from every relevant node.
          tar creates /tmp/dumps/opensearch_native.tar.gz containing the
          repository directory, then the generator unregisters the repository
          and removes its temporary directory.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <RestoreDatabase :items="restoreDatabase"/>
    <p>
      Extract the archive so the repository contents are under
      /tmp/dumper-opensearch-restore/opensearch_native. Add
      /tmp/dumper-opensearch-restore to path.repo on every relevant target
      node, restart nodes if the setting changes, and register the extracted
      repository as read-only. List its snapshots, then restore only intended
      indices. Use a new index name or remove/close conflicting target indices
      first; avoid restoring global state unless explicitly required.
    </p>
    <p>
      Test the procedure on a separate cluster and verify the restored indices.
      See the official
      <a href="https://docs.opensearch.org/latest/tuning-your-cluster/availability-and-recovery/snapshots/snapshot-restore/">
        snapshot and restore guide
      </a>,
      <a href="https://docs.opensearch.org/latest/api-reference/snapshots/create-repository/">
        repository API
      </a>
      and
      <a href="https://docs.opensearch.org/latest/api-reference/snapshots/restore-snapshot/">
        restore API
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
      driver: "opensearch",
      database: "OpenSearch",
      utility: ['curl'],
      snackbar: false,
      backupCommand: String.raw`curl -f -X GET http://127.0.0.1:9202/_snapshot/opensearch_native -k || \
curl -f -X PUT http://127.0.0.1:9202/_snapshot/opensearch_native \
  -H "Content-Type: application/json" \
  -d '{"settings":{"location":"/tmp/dumper-opensearch-native/opensearch_native"},"type":"fs"}' -k && \
curl -f -X PUT "http://127.0.0.1:9202/_snapshot/opensearch_native/1797877957?wait_for_completion=true" \
  -H "Content-Type: application/json" \
  -d '{"ignore_unavailable":false,"include_global_state":false,"indices":"filler_data_*"}' -k && \
tar -czf /tmp/dumps/opensearch_native.tar.gz \
  -C /tmp/dumper-opensearch-native opensearch_native && \
curl -f -X DELETE http://127.0.0.1:9202/_snapshot/opensearch_native \
  -H "Content-Type: application/json" -k && \
rm -Rf /tmp/dumper-opensearch-native/opensearch_native`,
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
          value: "Human-readable DB name; repository name and snapshot directory use the generated dump name",
          type: "string",
          required: true,
          info: {text: '', link: ''}
        },
        {
          key: "user",
          value: "Database user's name (for auth)",
          type: "string",
          required: false,
          info: {text: 'Used with password for HTTP Basic authentication', link: ''}
        },
        {
          key: "password",
          value: "Database user's password (for auth)",
          type: "string",
          required: false,
          info: {text: 'Used with user for HTTP Basic authentication', link: ''}
        },
        {
          key: "token",
          value: "Raw Authorization header value (for example: Bearer <token>)",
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
          key: "format",
          value: "Database dump format",
          type: "string",
          required: true,
          info: {text: 'Format list: "tar"', link: ''}
        },
        {
          key: "remove_dump",
          value: "Not consulted by this generator: temporary snapshot repository data is removed after archiving",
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
            {key: 'source', value: "curl command or path", type: "string", required: false},
            {key: 'host', value: "OpenSearch URL scheme and hostname without the port; defaults to http://127.0.0.1", type: "string", required: false},
            {key: 'ca_crt_path', value: "CA certificate path passed to curl --cacert", type: "string", required: false},
            {key: 'cert_path', value: "Client certificate path passed to curl --cert", type: "string", required: false},
            {key: 'key_path', value: "Client private key path passed to curl --key", type: "string", required: false},
            {key: 'key_pass', value: "Client certificate passphrase appended to --cert; not the private-key password", type: "string", required: false},
            {key: 'snap_path', value: "Filesystem snapshot root; must be included in path.repo and shared by every cluster-manager/data node", type: "string", required: false, info: {text: "Defaults from dir_remote"}},
            {key: 'indices', value: "Array joined into a comma-separated selection; defaults to all indices (*)", type: "array", required: false},
            {
              key: 'ignore_unavailable',
              value: "Allow snapshot creation if selected indices are missing or unavailable.",
              type: "bool", 
              required: false,
              info: {text: "Default value: false"}
            },
            {
              key: 'include_global_state', 
              value: "Include cluster global state; defaults to false",
              type: "bool", 
              required: false,
              info: {text: "Default value: false"}
            },
          ],
        },
        {
          key: "dir_remote",
          value: "Existing host directory for the .tar.gz output; snap_path is configured separately",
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
          title: 'Extract the archive on the target cluster host',
          value: '$ mkdir -p /tmp/dumper-opensearch-restore && tar -xzf /tmp/dumps/opensearch_native.tar.gz -C /tmp/dumper-opensearch-restore'
        },
        {
          title: 'Register the extracted repository as read-only',
          value: '$ curl -f -X PUT "http://127.0.0.1:9202/_snapshot/opensearch_native_restore" -H "Content-Type: application/json" -d \'{"type":"fs","settings":{"location":"/tmp/dumper-opensearch-restore/opensearch_native","readonly":true}}\' -k'
        },
        {
          title: 'List snapshots in the repository',
          value: '$ curl -f "http://127.0.0.1:9202/_snapshot/opensearch_native_restore/_all" -k'
        },
        {
          title: 'Restore selected indices with new names (replace the example snapshot ID)',
          value: '$ curl -f -X POST "http://127.0.0.1:9202/_snapshot/opensearch_native_restore/1797877957/_restore?wait_for_completion=true" -H "Content-Type: application/json" -d \'{"indices":"filler_data_*","include_global_state":false,"ignore_unavailable":false,"rename_pattern":"(.+)","rename_replacement":"restored_$1"}\' -k'
        },
      ],
    }
  },
  computed: {
    configBase() {
      return {
        title: "OpenSearch",
        name: "opensearch_native",
        driver: this.driver,
        server: "srv-opensearch",
        format: "tar",
        archive: false,
        storages: ["sftp", 'local'],
        remove_dump: true,
        dir_remote: "/tmp/dumps",
        port: 9202,
        options: {
          host: "http://127.0.0.1",
          snap_path: "/tmp/dumper-opensearch-native",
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
            opensearch_db: {
              ...this.configBase,
            }
          }
        }
      },
      {
        title: 'docker',
        value: {
          databases: {
            opensearch_db: {
              ...this.configBase,
              port: 9200,
              options: {
                ...this.configBase.options,
                snap_path: "/tmp/dumper-opensearch-container",
              },
              docker: {
                enabled: true,
                command: "docker compose --file /var/www/docker-compose.yaml exec -T opensearch"
              }
            }
          }
        }
      },
      {
        title: 'shell',
        value: {
          databases: {
            opensearch_db: {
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
            opensearch_db: {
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
              opensearch_db: {
                ...
                  this.configBase,
                archive:
                  true,
                docker:
                  {
                    enabled: true,
                    command:
                      "docker compose --file /var/www/docker-compose.yaml exec -T opensearch"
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
              opensearch_db: {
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
