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
        The driver runs aws dynamodb scan for one table and saves its response
        as .json, or .json.gz when archive is enabled. Configure AWS CLI output
        as JSON (for example AWS_DEFAULT_OUTPUT=json); the driver does not pass
        --output. Keep automatic pagination enabled to export the entire table.
      </p>
      <p>
        This is an item export, not a native DynamoDB backup. It does not include
        table definitions, indexes, or other table settings. Scan uses eventually
        consistent reads and does not provide snapshot isolation; concurrent
        writes may make the export inconsistent.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <v-alert variant="text" type="warning" density="compact">
      <p>
        For AWS, configure credentials or an IAM role where the CLI runs, with
        dynamodb:Scan permission on the table. With Docker, the container must
        include AWS CLI and its configuration. Output redirection and gzip run
        on the SSH host, which needs write access to dir_remote.
      </p>
      <p>
        The examples use DynamoDB Local. For AWS, use source: aws, omit endpoint,
        and configure the appropriate region and optional profile. Do not use
        the examples' local credentials with AWS.
      </p>
      <p>
        The compressed command uses a pipeline without enabling pipefail.
        A gzip exit status alone does not prove that scan succeeded. Check
        command errors and validate the export before using it for restoration.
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
          This example matches the DynamoDB Local configuration below. It runs
          on the SSH server and exports filler_data_1 from 127.0.0.1:8000.
          The local credentials are placeholders, not AWS credentials.
          The filename is an example generated from the dump template.
        </p>
      </template>
      <template #notes>
        <p>
          Ensure /tmp/dumps exists and is writable. With archive enabled, the
          driver replaces the final redirection with
          | gzip &gt; /tmp/dumps/dev_filler_data_1_2026.12.20_22-11-34.json.gz.
          No table data is deleted by this backup command.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <RestoreDatabase :items="restoreDatabase"/>
    <p>
      Decompress .json.gz first and create the target table with the correct
      key schema and settings. Convert Items from the scan response to
      {"filler_data_1": [{"PutRequest": {"Item": ...}}]} before running
      batch-write-item. Split requests into at most 25 operations and 16 MB,
      and retry UnprocessedItems with exponential backoff. Existing items with
      the same keys are overwritten. Configure the restore CLI with the same
      local credentials and JSON output as the backup example.
    </p>
    <p>
      restore-table-from-backup cannot restore this JSON export; it requires
      an AWS-managed backup ARN. See the
      <a href="https://docs.aws.amazon.com/cli/latest/reference/dynamodb/batch-write-item.html">
        AWS batch-write-item documentation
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
      driver: "dynamodb",
      database: "Amazon DynamoDB",
      utility: ['aws'],
      backupCommand: String.raw`env AWS_ACCESS_KEY_ID=local AWS_SECRET_ACCESS_KEY=local \
  AWS_EC2_METADATA_DISABLED=true AWS_CONFIG_FILE=/dev/null \
  AWS_SHARED_CREDENTIALS_FILE=/dev/null AWS_DEFAULT_OUTPUT=json aws dynamodb scan \
  --table-name filler_data_1 --region us-east-1 \
  --endpoint-url http://127.0.0.1:8000 \
  > /tmp/dumps/dev_filler_data_1_2026.12.20_22-11-34.json`,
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
          value: "Database name (DynamoDB table name)",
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
          info: {text: 'Format list: "json"', link: ''}
        },
        {
          key: "archive",
          value: "Compress the scan response with gzip; output is .json.gz",
          type: "boolean",
          required: false,
          info: {text: '', link: ''}
        },
        {
          key: "remove_dump",
          value: "Remove the remote export after processing; inherits global settings",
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
            {key: 'source', value: "AWS CLI command; defaults to aws", type: "string", required: false},
            {key: 'region', value: "AWS region", type: "string", required: false},
            {key: 'profile', value: "AWS profile name", type: "string", required: false},
            {key: 'endpoint', value: "Custom endpoint (for local DynamoDB)", type: "string", required: false},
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
          title: 'Write one prepared batch to the existing DynamoDB Local table',
          value: '$ aws dynamodb batch-write-item' +
            '  --request-items file:///tmp/dumps/prepared-batch.json' +
            '  --region us-east-1 --endpoint-url http://127.0.0.1:8000'
        }
      ],
    }
  },
  computed: {
    configBase() {
      return {
        title: "DynamoDB Local",
        name: "filler_data_1",
        driver: this.driver,
        server: "srv-dynamo",
        format: "json",
        dir_remote: "/tmp/dumps",
        options: {
          source: "env AWS_ACCESS_KEY_ID=local AWS_SECRET_ACCESS_KEY=local AWS_EC2_METADATA_DISABLED=true AWS_CONFIG_FILE=/dev/null AWS_SHARED_CREDENTIALS_FILE=/dev/null AWS_DEFAULT_OUTPUT=json aws",
          region: "us-east-1",
          endpoint: "http://127.0.0.1:8000",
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
            dynamodb_db: {
              ...this.configBase,
            }
          }
        }
      },
      {
        title: 'archive',
        value: {
          databases: {
            dynamodb_db: {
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
            dynamodb_db: {
              ...this.configBase,
              docker: {
                enabled: true,
                command: "docker compose --file /var/www/docker-compose.yaml exec -T dynamodb"
              }
            }
          }
        }
      },
      {
        title: 'shell',
        value: {
          databases: {
            dynamodb_db: {
              ...this.configBase,
              shell: {
                enabled: true,
                after: 'echo "DynamoDB export completed"',
                before: 'echo "Starting DynamoDB export"',
              }
            }
          }
        }
      },
      {
        title: 'encrypt',
        value: {
          databases: {
            dynamodb_db: {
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
              dynamodb_db: {
                ...
                  this.configBase,
                archive:
                  true,
                docker:
                  {
                    enabled: true,
                    command:
                      "docker compose --file /var/www/docker-compose.yaml exec -T dynamodb"
                  }
                ,
                shell: {
                  enabled: true,
                  after:
                    'echo "DynamoDB export completed"',
                  before:
                    'echo "Starting DynamoDB export"',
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
              dynamodb_db: {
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
