<template>
  <h2>{{ title }}</h2>

  <div v-for="(item, index) in items" :key="index" class="restore-item">
    <p class="restore-description">
      <template v-for="(part, index) in tokenize(item.title)" :key="index">
        <Chip v-if="part.type === 'chip'" :items="[part.text]" />
        <span v-else>{{ part.text }}</span>
      </template>
    </p>
    <v-alert
      border="start"
      color="dark"
      class="restore-command"
    >
      {{ item.value }}
    </v-alert>
  </div>

</template>

<script>
export default {
  props: {
    items: {
      type: Array,
      required: true
    },
    title: {
      type: String,
      default: "Restore Database"
    }
  },
  methods: {
    tokenize(value) {
      if (!value) return [];

      const result = [];
      const regex = /%([^%]+)%/g;
      let lastIndex = 0;
      let match;

      while ((match = regex.exec(value)) !== null) {
        const textBefore = value.slice(lastIndex, match.index);
        if (textBefore) {
          result.push({ type: "text", text: textBefore });
        }

        result.push({ type: "chip", text: match[1] });
        lastIndex = regex.lastIndex;
      }

      const textAfter = value.slice(lastIndex);
      if (textAfter) {
        result.push({ type: "text", text: textAfter });
      }

      return result;
    }
  }

}
</script>

<style scoped>
.restore-item {
  margin-top: 18px;
}

.restore-description {
  margin-bottom: 10px;
}

.restore-command {
  background: #172234 !important;
  border: 1px solid #303d51;
  border-radius: 10px;
  color: #e6edf7 !important;
}

.restore-command :deep(.v-alert__content) {
  white-space: pre-wrap;
  overflow-wrap: anywhere;
  font-family: "SFMono-Regular", Consolas, monospace;
  font-size: 0.8125rem;
  line-height: 1.7;
}
</style>
