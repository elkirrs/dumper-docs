<template>
  <div class="yaml-heading">
    <h2>{{ title }}</h2>
  </div>

  <div class="yaml-viewer">

    <v-card v-if="safeList.length" class="yaml-card" flat>
      <div class="yaml-toolbar">
        <div class="yaml-file">
          <v-icon size="18" aria-hidden="true">mdi-code-braces</v-icon>
          <span>Configuration</span>
        </div>
        <span class="yaml-format">YAML</span>
      </div>

      <v-tabs
        v-if="hasTabs"
        v-model="tab"
        class="yaml-tabs"
        density="compact"
        color="#9bb6ff"
        show-arrows
      >
        <v-tab
          v-for="item in safeList"
          :key="item.title"
          :value="item.title"
          :text="item.title"
        />
      </v-tabs>

      <v-tabs-window v-if="hasTabs" v-model="tab">
        <v-tabs-window-item
          v-for="item in safeList"
          :key="item.title"
          :value="item.title"
        >
          <YamlBlock :item="item" @copy="showCopySuccess" @copy-error="showCopyError"/>
        </v-tabs-window-item>
      </v-tabs-window>

      <YamlBlock v-else :item="safeList[0]" @copy="showCopySuccess" @copy-error="showCopyError"/>

    </v-card>

    <v-snackbar
      v-model="snackbar"
      timeout="2000"
      location="top center"
      :color="snackbarColor"
    >
      {{ snackbarMessage }}
    </v-snackbar>
  </div>
</template>

<script setup>
import {computed, ref, watch} from "vue";
import YamlBlock from "@/components/YamlBlock.vue";

const props = defineProps({
  configObject: {
    type: Array,
    required: true
  },
  title: {
    type: String,
    default: "Example"
  },
});

const snackbar = ref(false);
const snackbarMessage = ref("");
const snackbarColor = ref("secondary");
const tab = ref(null);
const safeList = computed(() =>
  Array.isArray(props.configObject)
    ? props.configObject.filter(item => item && item.value)
    : []
);
const hasTabs = computed(() => safeList.value.length > 1);

watch(
  safeList,
  items => {
    if (!items.some(item => item.title === tab.value)) {
      tab.value = items.length ? items[0].title : null;
    }
  },
  {immediate: true}
);

function showCopySuccess() {
  snackbarMessage.value = "YAML copied!";
  snackbarColor.value = "secondary";
  snackbar.value = true;
}

function showCopyError() {
  snackbarMessage.value = "Could not copy YAML. Please copy it manually.";
  snackbarColor.value = "error";
  snackbar.value = true;
}
</script>

<style scoped>
.yaml-heading h2 {
  font-size: 1.5rem;
  letter-spacing: -0.025em;
}

.yaml-viewer {
  min-width: 0;
  max-width: 100%;
  padding: 1.25rem 0 2rem;
}

.yaml-card {
  background: #101725;
  border: 1px solid #29364b;
  border-radius: 14px;
  box-shadow: 0 14px 36px -20px rgba(8, 15, 30, 0.6);
  color: #e6edf7;
  overflow: hidden;
}

.yaml-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  min-height: 52px;
  padding: 0 1.25rem;
  background: linear-gradient(110deg, #1d2b42, #172234);
  border-bottom: 1px solid #303d51;
}

.yaml-file {
  display: flex;
  align-items: center;
  gap: 0.65rem;
  color: #d7e3f7;
  font-size: 0.8125rem;
  font-weight: 600;
  letter-spacing: 0.01em;
}

.yaml-file .v-icon {
  color: #a8c0ff;
}

.yaml-format {
  padding: 0.2rem 0.5rem;
  border: 1px solid #40516a;
  border-radius: 5px;
  color: #c9d6eb;
  font-size: 0.625rem;
  font-weight: 700;
  letter-spacing: 0.1em;
}

.yaml-tabs {
  background: #172234;
  border-bottom: 1px solid #303d51;
}

.yaml-tabs :deep(.v-tab) {
  min-width: auto;
  padding-inline: 1.25rem;
  color: #c4d2e7;
  font-size: 0.8125rem;
  font-weight: 500;
  letter-spacing: 0;
  text-transform: none;
}

@media (max-width: 600px) {
  .yaml-toolbar {
    padding-inline: 1rem;
  }

  .yaml-tabs :deep(.v-tab) {
    padding-inline: 1rem;
  }
}
</style>
