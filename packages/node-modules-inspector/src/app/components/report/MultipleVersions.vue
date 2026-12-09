<script setup lang="ts">
import type { PackageNode } from 'node-modules-tools'
import DisplayNumberBadge from '@antfu/design/components/Display/DisplayNumberBadge.vue'
import { computed, nextTick } from 'vue'
import { useRouter } from '#app/composables/router'
import { selectedNode } from '../../state/current'
import { rawPayload } from '../../state/data'
import { filters } from '../../state/filters'
import { payloads } from '../../state/payload'
import { settings } from '../../state/settings'
import { compareSemver } from '../../utils/semver'
import DisplayDateBadge from '../display/DateBadge.vue'
import DisplayModuleType from '../display/ModuleType'
import UiEmptyState from '../ui/EmptyState.vue'
import UiSubTitle from '../ui/SubTitle.vue'

const router = useRouter()

const duplicated = computed(() => Array.from(payloads.filtered.versions.values())
  .filter(packages => packages.length > 1)
  .sort((a, b) => b.length - a.length))

const sorted = computed(() => duplicated.value.map((packages) => {
  return packages.sort((a, b) => compareSemver(a.version, b.version))
}))

// Only show the dedupe hint for a package manager that actually has a
// `dedupe` command. `npm-registry` is the instant-mode backend (not a CLI),
// bun has no dedupe yet (https://github.com/oven-sh/bun/issues/1343), and
// other detected managers (e.g. Yarn 1, Deno) don't provide one either.
const DEDUPE_MANAGERS = new Set(['npm', 'pnpm'])
const dedupeCommand = computed(() => {
  const packageManager = rawPayload.value?.packageManager
  if (!packageManager || !DEDUPE_MANAGERS.has(packageManager))
    return null
  return `${packageManager} dedupe`
})

function showGraph(pkgs: PackageNode[]) {
  filters.state.focus = null
  filters.state.why = pkgs.map(pkg => pkg.spec)
  selectedNode.value = pkgs[0]
  nextTick(() => {
    router.push({ path: '/graph', hash: location.hash })
  })
}
</script>

<template>
  <template v-if="sorted.length">
    <UiSubTitle>
      Multi-Versions Packages
      <DisplayNumberBadge :value="sorted.length" />
    </UiSubTitle>
    <div
      v-if="dedupeCommand"
      badge-color-primary
      flex="~ gap-2 items-center"
      rounded-lg p2 my2 px3
    >
      <div i-ph-lightbulb-duotone flex-none />
      <span>
        Run
        <code color-active bg-primary:10 rounded px1 py0.5>{{ dedupeCommand }}</code>
        to de-duplicate packages that satisfies with the ranges
      </span>
    </div>
    <div grid="~ cols-minmax-200px gap-4">
      <div
        v-for="pkgs of sorted" :key="pkgs[0]!.spec"
        border="~ base rounded-lg" bg-glass
        flex="~ col"
        :class="selectedNode && pkgs.includes(selectedNode) ? 'border-primary ring-4 ring-primary:20' : ''"
      >
        <div flex="~ items-center gap-2" border="b base" px2 py1>
          <h2 font-mono flex-auto pl2>
            {{ pkgs[0]!.name }}
          </h2>
          <button
            v-tooltip="'Compare in Graph'" p1 rounded-full op-fade hover:bg-hover hover:text-primary hover:op100
            flex="~ items-center"
            title="Compare in Graph"
            @click="showGraph(pkgs)"
          >
            <div i-ph-graph-duotone text-lg />
          </button>
        </div>
        <div flex="~ col gap-1" p2>
          <button
            v-for="pkg of pkgs" :key="pkg.version"
            px2 rounded flex="~ items-center gap-2"
            font-mono hover="bg-hover"
            :class="selectedNode === pkg ? 'bg-active' : ''"
            @click="selectedNode = pkg"
          >
            <span op75 flex-auto text-left>v{{ pkg.version }}</span>
            <DisplayDateBadge v-if="settings.showPublishTimeBadge" :pkg :badge="false" rounded-full text-xs />
            <DisplayModuleType :pkg :badge="false" text-xs />
          </button>
        </div>
      </div>
    </div>
  </template>
  <template v-else>
    <UiEmptyState
      type="checkmark"
      title="No Multiple Versions"
      message="Great! You don't have any packages with multiple versions"
    />
  </template>
</template>
