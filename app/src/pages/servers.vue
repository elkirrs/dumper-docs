<template>

  <div class="pb-5">
    <h2>Servers</h2>
  </div>

  <div class="pb-5">
    <v-alert border="start" variant="text" density="compact">
      <p>
        Define SSH servers under <code>servers</code> and reference a server's
        configuration key from a database's <code>server</code> field. The SSH
        user must have the permissions needed by the selected backup commands.
        Use distinct server titles for interactive selection.
      </p>
      <p>
        The server port falls back to <code>settings.server_port</code>;
        specify one of them. A server's <code>private_key</code>,
        <code>password</code>, and <code>passphrase</code> can fall back to
        their corresponding <code>settings.ssh</code> values. If a private
        key and password are both available, the SSH client uses the key.
        Provide at least one authentication method, set the desired method
        explicitly, and avoid an unintended global private key when using a
        server password.
      </p>
      <p>
        In the current interactive backup path, a password configured only in
        <code>settings.ssh.password</code> is not passed to the final backup
        connection. Set <code>password</code> on the server when using
        password authentication in interactive mode.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <v-alert variant="text" type="warning" density="compact">
      The current SSH client does not verify the server's host key. Protect
      the connection environment accordingly. SSH private key paths refer to
      the machine running Dumper, not to the remote server.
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

</template>


<script>
export default {
  data() {
    return {
      typeKey: ['servers'],
      snackbar: false,
      configKeys: [
        {
          key: "title",
          value: "Human-readable server name for selection; use a distinct title for each server",
          type: "string",
          required: false,
          info: {text: '', link: ''}
        },
        {
          key: "name",
          value: "Server name used in backup file templates; defaults to host",
          type: "string",
          required: false,
          info: {text: '', link: ''}
        },
        {
          key: "host",
          value: "The IP address server or domain name",
          type: "string",
          required: true,
          info: {text: '', link: ''}
        },
        {
          key: "port",
          value: "SSH port; falls back to settings.server_port",
          type: "integer",
          required: false,
          info: {text: '', link: ''}
        },
        {
          key: "user",
          value: "Username for connection server",
          type: "string",
          required: true,
          info: {text: '', link: ''}
        },
        {
          key: "password",
          value: "SSH login password; use the server field for interactive password authentication",
          type: "string",
          required: false,
          info: {text: 'A configured private key takes precedence', link: ''}
        },
        {
          key: "private_key",
          value: "Path to a private SSH key on the machine running Dumper",
          type: "string",
          required: false,
          info: {text: 'Falls back to settings.ssh.private_key', link: ''}
        },
        {
          key: "passphrase",
          value: "Passphrase for an encrypted private key; falls back to settings.ssh.passphrase",
          type: "string",
          required: false,
          info: {text: 'settings.ssh.is_passphrase enables a prompt when no passphrase is set', link: ''}
        },
        {
          key: "conf_path",
          value: "Path to a remote YAML configuration loaded during interactive server selection",
          type: "string",
          required: false,
          info: {text: 'Use a path without spaces or shell metacharacters', link: ''}
        },
        {
          key: "shell",
          value: "Shell commands run on the SSH server before and after the backup step",
          type: "object",
          required: false,
          info: {text: 'Database settings can override server settings', link: '#/shell'}
        },
      ],
      yamlConfig: [],
    }
  },
  computed: {
    configBase() {
      return {
        title: "Server #1",
        name: "server_one",
        host: "10.234.23.45",
        port: 22,
        user: "user_server",
      }
    }
  },
  mounted() {
    this.yamlConfig = [
      {
        title: 'default',
        value: {
          servers: {
            server_one: {
              ...this.configBase,
              private_key: '/path/to/private_key'
            },
            server_two: {
              ...this.configBase,
              title: "Server #2",
              name: "server_two",
              host: "10.234.23.46",
              password: 'CHANGE_ME'
            }
          }
        }
      },
      {
        title: 'remote cfg',
        value: {
          servers: {
            server_one: {
              ...this.configBase,
              private_key: '/path/to/private_key',
              conf_path: '/root/conf/rem.yaml',
            }
          }
        }
      },
      {
        title: 'shell',
        value: {
          servers: {
            server_one: {
              ...this.configBase,
              private_key: '/path/to/private_key',
              shell: {
                enabled: true,
                before: 'echo "Starting backup"',
                after: 'echo "Backup step completed"',
              }
            }
          }
        }
      },
      {
        title: 'without shell',
        value: {
          servers: {
            server_one: {
              ...this.configBase,
              private_key: '/path/to/private_key',
              shell: {
                enabled: false,
              }
            }
          }
        }
      },
    ]
  },
}
</script>
