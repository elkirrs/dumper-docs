<script>
export default {
  props: {
    items: {
      type: Array,
      default: () => [],
    },
  },
};
</script>

<template>
  <span v-for="(item, i) in items" :key="i">
    <v-chip label class="docs-chip">
      <strong>{{ item }}</strong>
    </v-chip>

    <span v-if="i < items.length - 1">, </span>
  </span>
</template>

<style scoped>
.docs-chip {
  height: auto;
  min-height: 25px;
  padding: 3px 8px;
  background: #fff3ea;
  border: 1px solid #ffdfc8;
  border-radius: 6px;
  color: #a63e08;
  font-family: "SFMono-Regular", Consolas, monospace;
  font-size: 0.78rem;
  line-height: 1.4;
  vertical-align: baseline;
}
</style>
