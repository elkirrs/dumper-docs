<template>

  <div class="pb-5">
    <h2>Encrypt database backups</h2>
  </div>

  <div class="pb-5">
    <v-alert border="start" variant="text" density="compact">
      <p>
        Configure backup-file encryption under <code>settings.encrypt</code>
        or <code>databases.&lt;name&gt;.encrypt</code>. A database without
        its own setting inherits the global one; set
        <code>encrypt.enabled: false</code> to disable it for that database.
        Database settings replace the global object rather than merging
        individual fields. An enabled database setting with both
        <code>type</code> and <code>password</code> empty falls back to the
        global setting.
      </p>
      <p>
        Dumper creates the backup first, then runs OpenSSL on the SSH server
        to create a file with the <code>.enc</code> suffix. The encrypted
        file is uploaded to the configured storages. Install OpenSSL on the
        SSH server; the CLI operations below also need OpenSSL on the machine
        where the CLI runs. This encrypts the backup file, not the database.
      </p>
      <p>
        The original unencrypted backup exists on the SSH server before
        encryption. After successful uploads, its removal is controlled by
        <code>remove_dump</code>; the remote encrypted copy is also removed.
        Failures before cleanup can leave files on the server.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <v-alert variant="text" type="warning" density="compact">
      <p>
        Set <code>type: aes</code> and a non-empty password in the effective
        configuration. If either is missing, the current backup workflow
        skips encryption and may upload the unencrypted file. A partially
        specified database setting does not inherit the missing field.
        Verify encryption in your own setup before relying on it.
      </p>
      <p>
        The password is stored in configuration and passed to OpenSSL as a
        command argument, including when Dumper prompts for it; it can be
        visible in process listings. Protect configuration and command logs,
        and store the recovery password separately from the backup. Paths
        and passwords are not safely escaped by the current implementation;
        avoid whitespace and shell metacharacters in these values.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <h2>Config keys</h2>
    <Chip :items="typeKey"/>
    <List :items="configKeys"/>
  </div>

  <div class="pb-5">
    <YamlViewer :configObject="yamlConfig"/>
  </div>

  <div class="pb-5">
    <RestoreDatabase :items="decryptDatabase" title="Encrypt and decrypt backup files"/>
    <p>
      The Dumper commands prompt for a password when <code>--password</code>
      is omitted. The OpenSSL example also prompts for the password. Use the
      same password as the backup configuration. Encryption creates
      <code>dump.sql.gz.enc</code>; decryption removes the <code>.enc</code>
      suffix for the output name. These commands can overwrite an existing
      output file; use a separate directory or rename existing files first.
    </p>
  </div>

</template>


<script>
import RestoreDatabase from "@/components/RestoreDatabase.vue";

export default {
  components: {RestoreDatabase},
  data() {
    return {
      typeKey: ['encrypt'],
      snackbar: false,
      configKeys: [
        {
          key: "enabled",
          value: "Enable backup-file encryption; defaults to true",
          type: "boolean",
          required: false,
          info: {text: '', link: ''}
        },
        {
          key: "type",
          value: "Encryption type; aes is supported",
          type: "string",
          required: true,
          info: {text: 'Type: "aes"', link: ''}
        },
        {
          key: "password",
          value: "Non-empty password for encryption and later decryption",
          type: "string",
          required: true,
          info: {text: '', link: ''}
        },
      ],
      yamlConfig: [],
      decryptDatabase: [
        {
          title: 'Encrypt an existing backup with Dumper:',
          value: './dumper --crypt backup --mode encrypt --input ./dump.sql.gz'
        },
        {
          title: 'Decrypt a backup with Dumper:',
          value: './dumper --crypt backup --mode decrypt --input ./dump.sql.gz.enc'
        },
        {
          title: 'Alternatively, decrypt this backup with OpenSSL:',
          value: 'openssl enc -d -aes-256-cbc -pbkdf2 -iter 100000 -in dump.sql.gz.enc -out dump.sql.gz'
        },
      ],
    }
  },
  computed: {
    configBase() {
      return {
        encrypt: {
          enabled: true,
          type: 'aes',
          password: 'CHANGE_ME',
        }
      }
    }
  },
  mounted() {
    this.yamlConfig = [
      {
        title: 'global',
        value: {
          settings: {
            ...this.configBase,
          }
        }
      },
      {
        title: 'database',
        value: {
          databases: {
            db_one: {
              title: "My DB PSQL #1",
              name: "mydb",
              user: "myuser",
              password: "mypassword",
              port: 5432,
              driver: 'psql',
              server: "srv-psql",
              format: "plain",
              storages: ["sftp"],
              remove_dump: true,
              ...this.configBase,
            }
          }
        }
      },
      {
        title: 'disable for database',
        value: {
          databases: {
            db_one: {
              title: "My DB PSQL #1",
              name: "mydb",
              user: "myuser",
              password: "mypassword",
              port: 5432,
              driver: 'psql',
              server: "srv-psql",
              format: "plain",
              storages: ["sftp"],
              encrypt: { enabled: false },
            }
          }
        }
      },
    ]
  },
}
</script>
