<template>
  <v-list density="compact" class="config-list" :class="{ 'config-list--nested': level > 0 }">
    <v-list-item
      v-for="(item, i) in items"
      :key="i"
      class="config-item"
    >
      <template #title>
        <div class="config-row">
          <Chip v-if="item?.key" :items="[item.key]" />
          <span class="config-description">{{ item.value }}</span>
        </div>
      </template>

      <template #subtitle>
        <div class="config-meta">
          <span v-if="item?.type">Type: <strong>{{ item.type }}</strong></span>
          <span v-if="item?.type">Required: <strong>{{ item.required }}</strong></span>
          <span v-if="item.info?.text">{{ item.info.text }}</span>
          <span v-if="item.info?.link">
            More info: <a :href="item.info.link" class="info-link">link</a>
          </span>
        </div>
      </template>

      <List
        v-if="item.sub && item.sub.length"
        :items="item.sub"
        :level="level + 1"
      />
    </v-list-item>
  </v-list>
</template>

<script>
import Chip from "@/components/Chip.vue";

export default {
  name: "List",

  components: { Chip },

  props: {
    items: {
      type: Array,
      default: () => [],
    },
    level: {
      type: Number,
      default: 0,
    }
  }
};
</script>

<style scoped>
.config-list {
  padding: 0;
  background: transparent;
}

.config-item {
  padding: 15px 0;
  border-bottom: 1px solid #e8edf3;
}

.config-item :deep(.v-list-item__content),
.config-item :deep(.v-list-item-title),
.config-item :deep(.v-list-item-subtitle) {
  overflow: visible;
  white-space: normal;
}

.config-item :deep(.v-list-item-subtitle) {
  opacity: 1;
}

.config-row,
.config-meta {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  gap: 6px 12px;
}

.config-description {
  min-width: 0;
  color: #34445a;
  font-size: 0.9375rem;
  line-height: 1.6;
  overflow-wrap: anywhere;
}

.config-meta {
  margin-top: 6px;
  color: #67788e;
  font-size: 0.78rem;
  line-height: 1.5;
}

.config-meta:empty {
  display: none;
}

.config-meta strong {
  color: #42566f;
  font-weight: 600;
}

.config-list--nested {
  margin: 12px 0 0 4px;
  padding-left: 16px;
  border-left: 2px solid #e7edf5;
}

.config-list--nested > .config-item:last-child {
  padding-bottom: 0;
  border-bottom: 0;
}

@media (max-width: 600px) {
  .config-list--nested {
    padding-left: 10px;
  }
}
</style>
