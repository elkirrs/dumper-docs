<template>

  <div class="pb-5">
    <h2>Dumper</h2>
  </div>

  <div class="pb-5">
    <v-alert border="start" variant="text" density="compact">
      Dumper — This is a CLI utility for creating backups databases of various types with
      flexible connection and storage
    </v-alert>
  </div>

  <div class="pb-5">
    <v-img
      :width="700"
      aspect-ratio="16/9"
      cover
      :src="`${baseUrl}dumper.gif`"
    ></v-img>
  </div>


  <div class="pb-5">
    <h2>Installation</h2>

    <span>You can install Dumper using the installation script or download an archive: </span>
    <span>
        <a :href="version
          ? 'https://github.com/elkirrs/dumper/releases/tag/' + encodeURIComponent(version)
          : 'https://github.com/elkirrs/dumper/releases'"
        >Dumper</a>
      </span>
    <v-alert
      border="start"
      color="dark"
    >
      $ curl -sSL https://elkirrs.github.io/dumper/install.sh | sh
    </v-alert>
    <p>The installation script places the executable and config.yaml in the current directory.</p>
  </div>

  <div class="pb-5">
    <p>Configure your servers, databases, and storage before running Dumper.</p>
    <RestoreDatabase :items="launch" title="Quick start"/>
  </div>

  <div class="pb-5">
    <h2>Dumper flags</h2>
    <List :items="flags"/>
  </div>

  <div class="pb-5">
    <h2>Opportunities</h2>
    <List :items="features"/>
  </div>

</template>

<script>
export default {
  data() {
    return {
      baseUrl: import.meta.env.BASE_URL,
      version: "",
      launch: [
        {
          title: 'Dumper start with a choice of database from config file (Manual select database)',
          value: '$ ./dumper --config ./cfg.yaml'
        },
        {
          title: 'Dumper start with a choice database from flag --db',
          value: '$ ./dumper --db my_db1,my_db2'
        },
        {
          title: 'Dumper start with a choice all database from flag --all',
          value: '$ ./dumper --all'
        },
        {
          title: 'Back up all databases using a user crontab (replace the paths with your own):',
          value: '0 3 * * * /opt/dumper/dumper --config /opt/dumper/config.yaml --all'
        },
      ],

      flags: [
        {
          key: '--config',
          value: 'Path to config file',
          info: {text: 'Example: --config ./cfg.yaml', link: ''},
        },
        {
          key: '--db',
          value: 'Database list for dump',
          info: {text: 'Example: --db my_db1,my_db2 (configuration database keys, separated by commas without spaces)', link: ''},
        },
        {
          key: '--all',
          value: 'Run backup all databases from config file',
          info: {text: 'Example: --all', link: ''},
        },
        {
          key: '--file-log',
          value: 'File name log file (if settings.logging == true)',
          info: {text: 'Example: --file-log dumper.log', link: ''},
        },
        {
          key: '--crypt',
          value: 'Encrypt or decrypt a configuration file or backup',
          info: {text: 'Example: --crypt config, Type: "config", "backup"', link: ''},
        },
        {
          key: '--input',
          value: 'Input file for encryption, decryption, or configuration recovery',
          info: {text: 'Example: --input /var/www/dumps/dump.sql.gz.enc', link: ''},
        },
        {
          key: '--mode',
          value: 'Crypt operation',
          info: {text: 'Modes: "encrypt", "decrypt", or "recovery" (config only)', link: ''},
        },
        {
          key: '--password',
          value: 'Password for encryption or decryption (optional)',
          info: {text: 'If omitted, Dumper prompts for the password. Command-line passwords may be visible in shell history and process listings.', link: ''},
        },
        {
          key: '--token',
          value: 'Recovery token for configuration recovery',
          info: {text: 'Example: --token YOUR_RECOVERY_TOKEN', link: ''},
        },
        {
          key: '--scope',
          value: 'The method of encrypting the config file',
          info: {text: 'Example: --scope device; values: "app", "device", "both" (default)', link: ''},
        },
        {
          key: '--version',
          value: 'Print version information',
          info: {text: 'Example: --version', link: ''},
        },
      ],

      features: [
        {value: 'Multiple database systems can be managed.'},
        {value: 'Support PostgreSQL, MySQL, MongoDB and etc.'},
        {value: 'Work with SSH-Keys (include passphrase).'},
        {value: 'Custom dump name templates.'},
        {value: 'Encrypting and Decrypting backup and config file'},
        {value: 'Different storages'},
        {value: 'Backup from docker'},
        {value: 'Shell script after and before backup'},
      ],
    }
  },
  async mounted() {
    try {
      const response = await fetch(
        'https://api.github.com/repos/elkirrs/dumper/releases/latest'
      )
      if (!response.ok) throw new Error(`GitHub returned ${response.status}`)
      const data = await response.json()
      if (typeof data.tag_name !== 'string' || !data.tag_name) {
        throw new Error('GitHub response did not contain a release tag')
      }
      this.version = data.tag_name
    } catch (e) {
      console.error('Error loading version:', e)
    }
  }
}

</script>
