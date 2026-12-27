<template>
  <section>
    <h2>{{ title }}</h2>
    <slot name="description" />
    <pre class="backup-command"><code>{{ command }}</code></pre>
    <slot name="notes" />
  </section>
</template>

<script>
export default {
  name: "BackupCommand",
  props: {
    command: {
      type: String,
      required: true
    },
    title: {
      type: String,
      default: "Backup command example"
    }
  }
};
</script>

<style scoped>
.backup-command {
  margin: 1rem 0;
  padding: 1.5rem;
  overflow-x: auto;
  background: #101725;
  border: 1px solid #303d51;
  border-radius: 10px;
  color: #dbe6f5;
  font-family: "JetBrains Mono", "SFMono-Regular", Consolas, monospace;
  font-size: 0.8125rem;
  line-height: 1.75;
  white-space: pre;
  tab-size: 2;
}

.backup-command code {
  font: inherit;
}

@media (max-width: 600px) {
  .backup-command {
    padding: 1rem;
    font-size: 0.75rem;
  }
}
</style>
