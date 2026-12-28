<template>
  <div class="pb-5">
    <h2>{{ database }}</h2>
  </div>

  <div class="pb-5">
    <v-alert border="start" variant="text" density="compact">
      <p>
        Dumper uses <Chip :items="utility" /> for SQL Server backups.
        <code>format: bac</code> uses <code>sqlcmd</code> to create a native
        <code>.bak</code> backup; <code>format: bacpac</code> uses
        <code>sqlpackage</code> to export schema and data to a
        <code>.bacpac</code> file. Install the selected utility where the
        command runs.
      </p>
      <p>
        The generator connects to <code>localhost</code> at the configured
        port, not the SSH host or <code>options.host</code>. Set the port
        explicitly: the current driver fallback is 27015, not SQL Server's
        usual 1433. With Docker enabled, localhost is relative to the
        container running the utility.
      </p>
      <p>
        The native backup file is written by SQL Server itself, while the
        BACPAC is written by sqlpackage. The output path must be accessible
        to the writer and to Dumper on the SSH host. For containerized SQL
        Server or tools, mount the output directory at the same path wherever
        it is used. When Docker wrapping is enabled, optional tar compression
        also runs inside the utility container.
      </p>
      <p>
        The generated commands place credentials directly in command
        arguments and interpolate values without safe shell quoting. Use
        simple test placeholders, protect logs and process listings, and
        avoid spaces or shell metacharacters in these values.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <v-alert variant="text" type="warning" density="compact">
      <p>
        The native backup uses <code>WITH FORMAT, INIT</code>, which can
        overwrite an existing backup at the target path. Use unique dump
        names. <code>sqlcmd -C</code> trusts the server certificate. For
        BACPAC, <code>options.ssl: false</code> adds
        <code>/SourceTrustServerCertificate:True</code>; it does not mean
        encryption is disabled. Set it to true to omit that trust override
        and configure a trusted certificate.
      </p>
      <p>
        A BACPAC export is not automatically transactionally consistent under
        concurrent writes. Stop writes or export from a transactionally
        consistent database copy, and test imports before relying on it.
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
    <p>
      For BACPAC, <code>inc_tables</code> limits which tables' data is exported;
      the generator prefixes every listed table with <code>dbo.</code>.
      It has no effect on a native <code>bac</code> backup.
    </p>
  </div>

  <div class="pb-5">
    <BackupCommand title="SQL Server native backup command" :command="backupCommandBak">
      <template #description>
        <p>
          Example for mydb on localhost:1433, format: bac and archive: false.
          Credentials and dump names are placeholders.
        </p>
      </template>
      <template #notes>
        <p>
          SQL Server writes /tmp/dumps/mssql_mydb.bak. The SQL Server service
          must be allowed to write there, and the SSH user must be able to
          access the same file.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <BackupCommand title="SQL Server BACPAC export command" :command="backupCommandBacpac">
      <template #description>
        <p>
          Example for the same database with format: bacpac, archive: false
          and options.ssl: false. SqlPackage writes the BACPAC itself.
        </p>
      </template>
      <template #notes>
        <p>
          With archive: true, the generator appends tar -czf and produces a
          .bak.tar.gz or .bacpac.tar.gz file; the original .bak or .bacpac is
          not removed by the generator's tar command. Extract the archive
          before restoring.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <BackupCommand title="SQL Server archived native backup command" :command="backupCommandArchive">
      <template #description>
        <p>
          With format: bac and archive: true, tar packages the native backup.
          The intermediate .bak remains on disk after this command.
        </p>
      </template>
    </BackupCommand>
  </div>

  <div class="pb-5">
    <RestoreDatabase :items="restoreDatabase" />
    <p>
      The native example restores to a separate database. Inspect the logical
      file names with FILELISTONLY and adjust every MOVE and destination path
      for the actual backup and SQL Server instance. Do not use REPLACE unless
      you intentionally want to overwrite a target database. For BACPAC,
      import into a new database or an existing empty database. Credentials
      in the examples are placeholders. Restore only trusted backups and
      verify recovery on an isolated instance.
      See Microsoft's
      <a href="https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-export">SqlPackage export</a>,
      <a href="https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-import">import</a>,
      and
      <a href="https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-filelistonly-transact-sql">FILELISTONLY</a>
      documentation.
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
      title: "SQL Server",
      name: "mydb",
      user: "sa",
      password: "CHANGE_ME",
      port: 1433,
      driver: "mssql",
      server: "srv-mssql",
      format: "bacpac",
      dir_remote: "/tmp/dumps",
      storages: ["local"],
      archive: false,
      remove_dump: true,
    };

    return {
      driver: "mssql",
      database: "Microsoft SQL Server",
      utility: ["sqlcmd", "sqlpackage"],
      backupCommandBak: String.raw`sqlcmd -S localhost,1433 -C -b -U sa -P CHANGE_ME \
  -Q "BACKUP DATABASE [mydb] TO DISK=\"/tmp/dumps/mssql_mydb.bak\" WITH FORMAT, INIT"`,
      backupCommandBacpac: String.raw`sqlpackage /Action:Export /SourceServerName:localhost,1433 \
  /SourceDatabaseName:mydb /SourceUser:sa /SourcePassword:CHANGE_ME \
  /TargetFile:/tmp/dumps/mssql_mydb.bacpac /SourceTrustServerCertificate:True`,
      backupCommandArchive: String.raw`sqlcmd -S localhost,1433 -C -b -U sa -P CHANGE_ME \
  -Q "BACKUP DATABASE [mydb] TO DISK=\"/tmp/dumps/mssql_mydb.bak\" WITH FORMAT, INIT" && \
tar -czf /tmp/dumps/mssql_mydb.bak.tar.gz /tmp/dumps/mssql_mydb.bak`,
      restoreDatabase: [
        {
          title: "Import a BACPAC into a new or empty database:",
          value: 'sqlpackage /Action:Import /SourceFile:/tmp/dumps/mssql_mydb.bacpac /TargetServerName:localhost,1433 /TargetDatabaseName:mydb_restore /TargetUser:sa /TargetPassword:CHANGE_ME /TargetTrustServerCertificate:True',
        },
        {
          title: "Inspect the logical file names in the native backup:",
          value: `sqlcmd -S localhost,1433 -C -b -U sa -P CHANGE_ME -Q "RESTORE FILELISTONLY FROM DISK = '/tmp/dumps/mssql_mydb.bak'"`,
        },
        {
          title: "Restore the native backup to a separate database; replace the example logical names and paths:",
          value: `sqlcmd -S localhost,1433 -C -b -U sa -P CHANGE_ME -Q "RESTORE DATABASE [mydb_restore] FROM DISK = '/tmp/dumps/mssql_mydb.bak' WITH MOVE 'mydb' TO '/var/opt/mssql/data/mydb_restore.mdf', MOVE 'mydb_log' TO '/var/opt/mssql/data/mydb_restore_log.ldf'"`,
        },
      ],
      configKeys: [
        { key: "title", value: "Human-readable database name", type: "string", required: false },
        { key: "name", value: "Database to back up", type: "string", required: true },
        { key: "user", value: "SQL Server username", type: "string", required: true },
        { key: "password", value: "SQL Server password", type: "string", required: true },
        { key: "server", value: "SSH server key from the servers section", type: "string", required: true },
        { key: "port", value: "SQL Server port on localhost; explicitly set 1433 or your configured port", type: "integer", required: true },
        { key: "driver", value: "Set to mssql", type: "string", required: true },
        { key: "format", value: "bac for a native .bak file; bacpac for a .bacpac export", type: "string", required: true },
        { key: "dir_remote", value: "Output directory visible at the same path to the writer and SSH host", type: "string", required: false },
        { key: "storages", value: "Storage keys; inherits global settings when omitted", type: "array", required: false },
        { key: "archive", value: "Wrap the output file in a .tar.gz archive", type: "boolean", required: false },
        { key: "remove_dump", value: "Remove the final remote dump after processing, according to global settings; an uncompressed intermediate file may remain when archiving", type: "boolean", required: false },
        { key: "docker", value: "Run the command and optional tar through Docker", type: "object", required: false, info: { link: "#/docker" } },
        { key: "shell", value: "Run shell commands before or after backup", type: "object", required: false, info: { link: "#/shell" } },
        { key: "encrypt", value: "Encrypt the output file", type: "object", required: false, info: { link: "#/crypt/database" } },
        {
          key: "options", value: "SQL Server backup settings", type: "object", required: false,
          sub: [
            { key: "source", value: "Command or path; defaults to sqlcmd for bac and sqlpackage for bacpac", type: "string", required: false },
            { key: "ssl", value: "For bacpac, false adds SourceTrustServerCertificate:True; true omits it. bac always uses sqlcmd -C", type: "boolean", required: false },
            { key: "inc_tables", value: "BACPAC table data selection; table names are prefixed with dbo.", type: "array", required: false },
          ],
        },
      ],
      yamlConfig: [
        { title: "BACPAC", value: { databases: { mssql: { ...configBase } } } },
        { title: "Native backup", value: { databases: { mssql: { ...configBase, format: "bac" } } } },
        { title: "Include table data", value: { databases: { mssql: { ...configBase, options: { inc_tables: ["table_1", "table_2"] } } } } },
        { title: "Archive", value: { databases: { mssql: { ...configBase, archive: true } } } },
        {
          title: "Docker",
          value: {
            databases: {
              mssql: {
                ...configBase,
                format: "bac",
                options: { source: "/opt/mssql-tools18/bin/sqlcmd" },
                docker: { enabled: true, command: "docker exec mssql" },
              },
            },
          },
        },
        {
          title: "Shell",
          value: { databases: { mssql: { ...configBase, shell: { enabled: true, before: 'echo "Starting SQL Server backup"', after: 'echo "SQL Server backup completed"' } } } },
        },
        {
          title: "Encrypt",
          value: { databases: { mssql: { ...configBase, encrypt: { enabled: true, type: "aes", password: "CHANGE_ME" } } } },
        },
      ],
    };
  },
};
</script>
