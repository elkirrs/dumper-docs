<template>
  <div class="yaml-card-item">

    <v-btn
      size="small"
      variant="outlined"
      class="copy-btn"
      prepend-icon="mdi-content-copy"
      aria-label="Copy YAML configuration"
      @click="copy"
    >
      Copy
    </v-btn>

    <pre class="yaml-content"><code>{{ yamlText }}</code></pre>

  </div>
</template>

<script>
import { Document, isScalar, isSeq, visit } from "yaml";

export default {
  name: "YamlBlock",

  emits: ["copy", "copy-error"],

  props: {
    item: {
      type: Object,
      required: true
    }
  },

  computed: {
    yamlText() {
      if (!this.item || !this.item.value) return "";
      const document = new Document(this.item.value);
      visit(document, (key, node, path) => {
        if (key !== "key" && isScalar(node) && typeof node.value === "string" && !isSeq(path.at(-1))) {
          node.type = "QUOTE_DOUBLE";
        }
      });
      return document.toString({ indent: 2 });
    }
  },

  methods: {
    async copy() {
      try {
        await navigator.clipboard.writeText(this.yamlText);
        this.$emit("copy");
      } catch (error) {
        console.error("Could not copy YAML:", error);
        this.$emit("copy-error");
      }
    }
  }
};
</script>

<style scoped>
.yaml-card-item {
  position: relative;
  min-width: 0;
  background: #101725;
}

.yaml-content {
  margin: 0;
  padding: 3.75rem 1.5rem 1.5rem;
  overflow-x: auto;
  color: #dbe6f5;
  font-family: "JetBrains Mono", "SFMono-Regular", Consolas, monospace;
  font-size: 0.8125rem;
  white-space: pre;
  line-height: 1.75;
  tab-size: 2;
}

.copy-btn {
  position: absolute;
  z-index: 1;
  top: 0.75rem;
  right: 1rem;
  color: #d2def0;
  border-color: #52647e;
  border-radius: 7px;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0;
  text-transform: none;
}

.copy-btn:hover {
  background: #263650;
}

@media (max-width: 600px) {
  .yaml-content {
    padding-inline: 1rem;
    font-size: 0.75rem;
  }
}
</style>
