<template>
  <div class="pb-5">
    <h2>Template</h2>
  </div>

  <div class="pb-5">
    <v-alert border="start" variant="text" density="compact">
      <p>
        Set <code>settings.template</code> to control the base name of a backup.
        Dumper replaces the placeholders below before the database driver
        determines the final file name and extension.
      </p>
      <p>
        Date and time use the local time of the machine running Dumper, not
        necessarily the SSH server. Spaces in the result are replaced by
        underscores; unknown placeholders remain unchanged. Other special
        characters are not generally escaped, so use simple names without
        spaces, path separators, or shell metacharacters.
      </p>
      <p>
        Choose a template that avoids collisions. Time placeholders have
        one-second resolution; the default contains no date and can repeat at
        the same time on different days. For repeated or concurrent runs, even a
        date and time may not be sufficiently unique.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <h2>Placeholders</h2>
    <List :items="template" />
  </div>

  <div class="pb-5">
    <RestoreDatabase :items="defaults" title="Default" />
  </div>

  <div class="pb-5">
    <YamlViewer :configObject="examples" />
    <p>
      For server name <code>web</code>, database name <code>app</code> and local
      time 2024-10-28 11:39:48, this example produces the base name
      <code>web_app_2024.10.28_11-39-48</code>. The driver adds the appropriate
      extension, for example <code>.sql</code>.
    </p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      template: [
        {
          key: "{%srv%}",
          value: "Server name, or host when name is not set",
        },
        {
          key: "{%db%}",
          value: "Database name, or database user when name is not set",
        },
        {
          key: "{%datetime%}",
          value: "Local date and time: YYYY.MM.DD_HH-MM-SS",
        },
        {
          key: "{%date%}",
          value: "Local date: YYYY.MM.DD",
        },
        {
          key: "{%time%}",
          value: "Local time: HH-MM-SS (24-hour clock)",
        },
        {
          key: "{%ts%}",
          value: "Unix timestamp in seconds",
        },
      ],
      defaults: [
        {
          title:
            "When template is omitted from the configuration, Dumper uses:",
          value: '"{%srv%}_{%db%}_{%time%}"',
        },
      ],
      examples: [
        {
          title: "Date and time",
          value: {
            settings: {
              template: "{%srv%}_{%db%}_{%datetime%}",
            },
          },
        },
      ],
    };
  },
};
</script>
