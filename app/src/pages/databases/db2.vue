<template>
  <div class="pb-5">
    <h2>{{ database }}</h2>
  </div>

  <div class="pb-5">
    <v-alert border="start" variant="text" density="compact">
      <p>
        Dumper uses <Chip :items="utility" /> to back up an IBM Db2 database.
        The Db2 instance environment and permissions must be configured where
        the command runs. Dumper creates a directory for the Db2 backup image
        and always packages it as a <code>.tar.gz</code> archive.
      </p>
      <p>
        The default is an offline backup, which requires other connections to
        be closed. Set <code>options.backup_mode: online</code> for an online
        backup; it requires archive logging and recovery planning. Other values
        do not add the <code>online</code> keyword. The generated command does
        not explicitly request <code>INCLUDE LOGS</code>; verify that the
        necessary logs are available for recovery.
      </p>
      <p>
        The generator does not pass <code>user</code>, <code>password</code>,
        <code>port</code>, or a host to Db2. It relies on the execution user
        and Db2 instance configuration. Names and paths are inserted without
        shell quoting; use simple values without spaces or shell metacharacters.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <v-alert variant="text" type="warning" density="compact">
      <p>
        With Docker enabled, only the Db2 command runs inside the container;
        directory creation, tar, and cleanup run on the SSH host. Mount
        <code>dir_remote</code> at the same path in both environments, with
        read/write permissions for the SSH and Db2 instance users.
      </p>
      <p>
        With <code>remove_dump: true</code>, the generated command recursively
        removes the intermediate backup directory after tar succeeds. Use a
        unique dump name and do not reuse a directory containing other data.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <h2>Config keys</h2>
    <Chip :items="['driver: ' + driver]" />
    <List :items="configKeys" />
  </div>

  <div class="pb-5">
    <YamlViewer :configObject="yamlConfig" />
  </div>

  <div class="pb-5">
    <BackupCommand title="Db2 offline backup command" :command="backupCommand">
      <template #description>
        <p>
          Native example for DUMPER, format: 0.db2, dir_remote: /tmp/dumps,
          and remove_dump: true. The generated dump name is illustrative.
        </p>
      </template>
      <template #notes>
        <p>
          Db2 creates its timestamped backup image in the dump directory.
          After archiving, the intermediate directory is removed; the
          resulting archive remains for Dumper to process.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <BackupCommand title="Db2 online backup command" :command="backupCommandOnline">
      <template #description>
        <p>
          With options.backup_mode: online, Dumper adds ONLINE. The same
          permissions, archive-logging and recovery requirements apply.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <RestoreDatabase :items="restoreDatabase" />
    <p>
      Run the commands in a prepared Db2 instance with suitable permissions.
      Use the timestamp reported by Db2 or visible in the extracted image name.
      The restore example targets a separate database; resolve any existing
      target and storage-path conflicts before proceeding. Online images
      require rollforward recovery and the relevant logs. Follow IBM's
      procedure for your Db2 version and topology, and test recovery first.
      See the
      <a href="https://www.ibm.com/docs/en/db2/11.5.x?topic=commands-backup-database">BACKUP DATABASE</a>
      and
      <a href="https://www.ibm.com/docs/en/db2/11.5.x?topic=commands-restore-database">RESTORE DATABASE</a>
      references.
    </p>
  </div>
</template>

<script>
import BackupCommand from "@/components/BackupCommand.vue";
import RestoreDatabase from "@/components/RestoreDatabase.vue";

export default {
  components: { BackupCommand, RestoreDatabase },
  data() {
    const configBase = {
      title: "IBM Db2",
      name: "DUMPER",
      driver: "db2",
      server: "srv-db2",
      format: "0.db2",
      dir_remote: "/tmp/dumps",
      storages: ["local"],
      remove_dump: true,
    };

    return {
      driver: "db2",
      database: "IBM Db2",
      utility: ["db2"],
      backupCommand: String.raw`mkdir -p /tmp/dumps/db2_DUMPER && \
db2 backup database DUMPER to /tmp/dumps/db2_DUMPER && \
tar -czf /tmp/dumps/db2_DUMPER.tar.gz -C /tmp/dumps db2_DUMPER && \
rm -rf /tmp/dumps/db2_DUMPER`,
      backupCommandOnline: String.raw`mkdir -p /tmp/dumps/db2_DUMPER && \
db2 backup database DUMPER online to /tmp/dumps/db2_DUMPER && \
tar -czf /tmp/dumps/db2_DUMPER.tar.gz -C /tmp/dumps db2_DUMPER && \
rm -rf /tmp/dumps/db2_DUMPER`,
      restoreDatabase: [
        {
          title: "Extract the archive to a staging directory:",
          value: "mkdir -p /tmp/db2-restore && tar -xzf /tmp/dumps/db2_DUMPER.tar.gz -C /tmp/db2-restore",
        },
        {
          title: "Restore the offline image as a new database; replace the example timestamp with the image timestamp:",
          value: "db2 restore database DUMPER from /tmp/db2-restore/db2_DUMPER taken at 20261228100000 into RESTORED",
        },
      ],
      configKeys: [
        { key: "title", value: "Human-readable database name", type: "string", required: false },
        { key: "name", value: "Db2 database name or locally cataloged alias", type: "string", required: true },
        { key: "server", value: "SSH server key from the servers section", type: "string", required: true },
        { key: "driver", value: "Set to db2", type: "string", required: true },
        { key: "format", value: "Set to 0.db2; the result is a .tar.gz archive", type: "string", required: true },
        { key: "dir_remote", value: "Directory for backup files on the SSH host; inherits global settings", type: "string", required: false },
        { key: "storages", value: "Storage keys; inherits global settings when omitted", type: "array", required: false },
        { key: "remove_dump", value: "Remove the intermediate backup directory after archiving and remove the final dump after processing, according to global settings", type: "boolean", required: false },
        { key: "archive", value: "Db2 backup is always archived regardless of this setting", type: "boolean", required: false },
        { key: "docker", value: "Run the Db2 command through Docker", type: "object", required: false, info: { link: "#/docker" } },
        { key: "shell", value: "Run shell commands before or after backup", type: "object", required: false, info: { link: "#/shell" } },
        { key: "encrypt", value: "Encrypt the archive", type: "object", required: false, info: { link: "#/crypt/database" } },
        {
          key: "options", value: "Db2 backup settings", type: "object", required: false,
          sub: [
            { key: "source", value: "Db2 command or path; defaults to db2", type: "string", required: false },
            { key: "backup_mode", value: "online adds ONLINE; otherwise an offline backup is requested", type: "string", required: false },
          ],
        },
      ],
      yamlConfig: [
        { title: "Default", value: { databases: { db2: { ...configBase } } } },
        { title: "Online", value: { databases: { db2: { ...configBase, options: { backup_mode: "online" } } } } },
        {
          title: "Docker",
          value: {
            databases: {
              db2: {
                ...configBase,
                docker: {
                  enabled: true,
                  command: 'docker exec --user db2inst1 db2 bash -c "source /home/db2inst1/sqllib/db2profile && {%cmd%}"',
                },
              },
            },
          },
        },
        { title: "Archive", value: { databases: { db2: { ...configBase, archive: true } } } },
        {
          title: "Shell",
          value: { databases: { db2: { ...configBase, shell: { enabled: true, before: 'echo "Starting Db2 backup"', after: 'echo "Db2 backup completed"' } } } },
        },
        {
          title: "Encrypt",
          value: { databases: { db2: { ...configBase, encrypt: { enabled: true, type: "aes", password: "CHANGE_ME" } } } },
        },
      ],
    };
  },
};
</script>
