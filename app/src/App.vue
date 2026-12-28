<template>
  <v-app :theme="theme">
    <v-app-bar app elevation="0" height="72" class="docs-header">
      <v-app-bar-nav-icon
        v-if="isMobile"
        aria-label="Toggle navigation"
        :aria-expanded="drawer"
        aria-controls="docs-navigation"
        @click="drawer = !drawer"
      />
      <router-link to="/" class="docs-brand" aria-label="Dumper documentation home">
        <img :src="`${baseUrl}dumper.svg`" alt="Dumper" />
        <span>Documentation</span>
      </router-link>
      <v-spacer />
      <a
        href="https://github.com/elkirrs/dumper"
        class="docs-github"
        rel="noopener"
        :aria-label="stars === null ? 'Dumper on GitHub' : `Dumper on GitHub, ${stars.toLocaleString('en-US')} stars`"
      >
        <v-icon size="20" aria-hidden="true">mdi-github</v-icon>
        <span>GitHub</span>
        <strong v-if="stars !== null" class="docs-github-stars">
          <v-icon size="16" aria-hidden="true">mdi-star</v-icon>
          {{ compactStarsFormatter.format(stars) }}
        </strong>
        <v-icon size="15" aria-hidden="true">mdi-arrow-top-right</v-icon>
      </a>
    </v-app-bar>

    <v-navigation-drawer
      v-model="drawer"
      id="docs-navigation"
      app
      width="288"
      class="docs-navigation"
      :temporary="isMobile"
    >
      <div class="docs-navigation-label">Explore</div>
      <v-list nav density="compact">
        <v-list-item title="Home" to="/"/>
      </v-list>

      <v-divider class="my-2"/>

      <v-list nav v-model:opened="open" density="compact">
        <!-- CONFIGURATION GROUP -->
        <v-list-group value="Configuration">
          <template #activator="{ props }">
            <v-list-item v-bind="props" title="Configuration"/>
          </template>

          <v-list-item title="Overview" to="/overview"/>
          <v-list-item title="Settings" to="/settings"/>

          <!-- STORAGES SUBGROUP -->
          <v-list-group value="Storages">
            <template #activator="{ props }">
              <v-list-item v-bind="props" title="Storages"/>
            </template>
            <v-list-item
              v-for="([title, url], i) in storages"
              :key="i"
              :title="title"
              :to="url"
            />
          </v-list-group>

          <v-list-item title="Servers" to="/servers"/>

          <!-- DATABASES SUBGROUP -->
          <v-list-group value="Databases">
            <template #activator="{ props }">
              <v-list-item v-bind="props" title="Databases"/>
            </template>
            <v-list-item
              v-for="([title, url], i) in databases"
              :key="i"
              :title="title"
              :to="url"
            />
          </v-list-group>

          <v-list-item title="Template" to="/template"/>

          <!-- CRYPT SUBGROUP -->
          <v-list-group value="Crypt">
            <template #activator="{ props }">
              <v-list-item v-bind="props" title="Crypt"/>
            </template>
            <v-list-item
              v-for="([title, url], i) in crypt"
              :key="i"
              :title="title"
              :to="url"
            />
          </v-list-group>

          <v-list-item title="Shell" to="/shell"/>
          <v-list-item title="Docker" to="/docker"/>

        </v-list-group>
      </v-list>


      <v-divider class="my-2"/>

      <v-list nav density="compact" v-if="version">
        <v-list-item :title="'Version: ' + version"/>
      </v-list>

    </v-navigation-drawer>

    <v-main class="docs-main">
      <v-container class="docs-content">
        <router-view/>
      </v-container>
    </v-main>

    <AppFooter/>
  </v-app>
</template>

<script setup>
import {ref, watch, onMounted} from "vue"
import {useRoute} from "vue-router"
import {useDisplay} from "vuetify"

const theme = ref("light")
const baseUrl = import.meta.env.BASE_URL
const open = ref([])
const route = useRoute()

const version = ref(null)
const stars = ref(null)
const compactStarsFormatter = new Intl.NumberFormat('en-US', {
  notation: 'compact',
  maximumFractionDigits: 1,
})

const {smAndDown} = useDisplay()
const isMobile = smAndDown
const drawer = ref(!isMobile.value)

watch(isMobile, (mobile) => {
  drawer.value = !mobile
})

const storages = [
  ["Local", "/storages/local"],
  ["SFTP", "/storages/sftp"],
  ["FTP", "/storages/ftp"],
  ["Azure", "/storages/azure"],
  ["Amazon S3", "/storages/s3"],
  ["MinIO", "/storages/minio"],
  ["Cloudflare R2", "/storages/cloudflare"],
  ["Backblaze B2", "/storages/backblaze"],
  ["DigitalOcean Spaces", "/storages/digital-ocean"],
  ["Google Cloud Storage", "/storages/google"],
  ["Yandex Cloud", "/storages/yandex"],
].sort((a, b) => a[0].localeCompare(b[0]))

const databases = [
  ["Postgres", "/databases/psql"],
  ["MySQL", "/databases/mysql"],
  ["MongoDB", "/databases/mongodb"],
  ["MariaDB", "/databases/mariadb"],
  ["Microsoft SQL", "/databases/mssql"],
  ["SQLite", "/databases/sqlite"],
  ["Redis", "/databases/redis"],
  ["Neo4j Graph", "/databases/neo4j"],
  ["Amazon DynamoDB", "/databases/dynamodb"],
  ["Influx DB", "/databases/influxdb"],
  ["IBM Db2", "/databases/db2"],
  ["Firebird", "/databases/firebird"],
  ["Apache Cassandra", "/databases/cassandra"],
  ["CockroachDB", "/databases/cockroachdb"],
  ["ScyllaDB", "/databases/scylladb"],
  ["Open Search", "/databases/opensearch"],
  ["Elastic Search", "/databases/elasticsearch"],
].sort((a, b) => a[0].localeCompare(b[0]))

const crypt = [
  ["Config", "/crypt/config"],
  ["Database", "/crypt/database"],
].sort((a, b) => a[0].localeCompare(b[0]))

watch(
  () => route.path,
  (path) => {
    open.value = []

    if (storages.some(([_, url]) => url === path)) {
      open.value.push("Configuration", "Storages")
    } else if (databases.some(([_, url]) => url === path)) {
      open.value.push("Configuration", "Databases")
    } else if (crypt.some(([_, url]) => url === path)) {
      open.value.push("Configuration", "Crypt")
    } else if (["/overview", "/settings", "/servers", "/template", "/shell", "/docker"].includes(path)) {
      open.value.push("Configuration")
    }
  },
  {immediate: true}
)
async function loadStars() {
  try {
    const response = await fetch('https://api.github.com/repos/elkirrs/dumper')
    if (!response.ok) throw new Error(`GitHub returned ${response.status}`)
    const data = await response.json()
    if (!Number.isSafeInteger(data.stargazers_count) || data.stargazers_count < 0) {
      throw new Error('GitHub response did not contain a valid star count')
    }
    stars.value = data.stargazers_count
  } catch (e) {
    console.error('Error loading GitHub stars:', e)
  }
}

onMounted(async () => {
  loadStars()
  try {
    const response = await fetch(
      'https://api.github.com/repos/elkirrs/dumper/releases/latest'
    )
    if (!response.ok) throw new Error(`GitHub returned ${response.status}`)
    const data = await response.json()
    if (typeof data.tag_name !== 'string' || !data.tag_name) {
      throw new Error('GitHub response did not contain a release tag')
    }
    version.value = data.tag_name
  } catch (e) {
    console.error('Error loading version:', e)
  }
})
</script>
