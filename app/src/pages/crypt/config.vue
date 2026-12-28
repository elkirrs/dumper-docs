<template>

  <div class="pb-5">
    <h2>Encrypt and decrypt config file</h2>
  </div>

  <div class="pb-5">
    <v-alert border="start" variant="text" density="compact">
      <p>
        Encrypt a configuration file with a password and select its scope
        using <code>--scope app</code>, <code>device</code>, or
        <code>both</code> (the default). Compatibility depends on the selected
        scope, application key, device identity, and file-format support—not
        simply the Dumper version.
      </p>
      <p>
        Encryption prints a recovery token. Store it securely and separately
        from the encrypted file: anyone with the token and file can recover
        the configuration without the password. Recovery replaces the file
        with its decrypted contents. The token is passed on the command line
        and can be visible in process listings.
      </p>
      <p>
        When <code>--password</code> is omitted, encryption and password
        decryption prompt for it. Normal execution reads a compatible encrypted
        configuration without prompting for the password. The recovery command
        requires the complete token, not the example placeholder.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <v-alert variant="text" type="warning" density="compact">
      <p>
        Encryption, decryption, and recovery overwrite the input file in
        place. Work on a copy and protect any plaintext copies. If
        <code>--input</code> is omitted, these operations use
        <code>config.yaml</code> in the current directory.
      </p>
      <p>
        Some operation errors are printed even though the CLI returns a
        successful exit code. Check the output and verify the resulting file
        rather than relying only on the exit status. Test recovery on a copy
        before depending on an encrypted configuration.
      </p>
    </v-alert>
  </div>

  <div class="pb-5">
    <RestoreDatabase :items="items" title="How it works"/>
  </div>

  <div class="pb-5">
    <RestoreDatabase :items="flagScope" title="Encrypt flag --scope"/>
  </div>

</template>

<script>
export default {
  data() {
    return {
      items: [
        {
          title: 'Encrypt a configuration copy and save the printed recovery token securely:',
          value: './dumper --crypt config --mode encrypt --input config.yaml',
        },
        {
          title: 'Run Dumper with a compatible encrypted configuration:',
          value: './dumper --config config.yaml',
        },
        {
          title: 'Decrypt in a compatible environment using the password:',
          value: './dumper --crypt config --mode decrypt --input config.yaml',
        },
        {
          title: 'Recover a configuration copy using its complete recovery token; replace the placeholder:',
          value: './dumper --crypt config --mode recovery --token YOUR_RECOVERY_TOKEN --input config.yaml',
        },
      ],
      flagScope: [
        {
          title: '%--scope app% uses the application key, without device binding. A compatible build with the same application key is required.',
          value: './dumper --crypt config --mode encrypt --input config.yaml --scope app',
        },
        {
          title: '%--scope device% uses the device identity, without application-key binding. A compatible environment must provide the same device identity.',
          value: './dumper --crypt config --mode encrypt --input config.yaml --scope device',
        },
        {
          title: '%--scope both% uses both the application key and device identity; this is the default when --scope is omitted.',
          value: './dumper --crypt config --mode encrypt --input config.yaml --scope both',
        },
      ],
    }
  },
}
</script>
