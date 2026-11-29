<script setup lang="ts">
export interface TocItem {
  id: string
  text: string
  level: number
  children: TocItem[]
}

defineProps<{
  items: TocItem[]
  activeId: string
  activePath: string[]
  expanded: Set<string>
  depth?: number
}>()

const emit = defineEmits<{
  (e: 'navigate', id: string): void
  (e: 'toggle', id: string): void
}>()
</script>

<template>
  <ul :class="depth ? 'ml-3 border-l border-gray-200 dark:border-slate-700' : ''">
    <li v-for="item in items" :key="item.id">
      <div class="flex items-start">
        <button
          v-if="item.children.length"
          type="button"
          class="shrink-0 w-5 h-6 flex items-center justify-center text-gray-400 hover:text-gray-700 dark:hover:text-gray-200"
          :aria-expanded="expanded.has(item.id)"
          :aria-label="(expanded.has(item.id) ? 'Collapse ' : 'Expand ') + item.text"
          @click="emit('toggle', item.id)"
        >
          <svg
            class="w-3 h-3 transition-transform"
            :class="expanded.has(item.id) ? 'rotate-90' : ''"
            viewBox="0 0 20 20"
            fill="currentColor"
            aria-hidden="true"
          >
            <path d="M7 4l6 6-6 6V4z" />
          </svg>
        </button>
        <span v-else class="shrink-0 w-5"></span>
        <a
          :href="'#' + item.id"
          :data-toc-id="item.id"
          class="block py-0.5 pr-2 leading-5 hover:text-gray-900 dark:hover:text-white"
          :class="[
            item.id === activeId
              ? 'link font-semibold'
              : activePath.includes(item.id)
                ? 'text-gray-900 dark:text-gray-100 font-medium'
                : 'text-gray-600 dark:text-gray-400',
            item.level === 1 ? 'font-semibold' : ''
          ]"
          @click="emit('navigate', item.id)"
        >
          {{ item.text }}
        </a>
      </div>
      <TocTree
        v-if="item.children.length && expanded.has(item.id)"
        :items="item.children"
        :active-id="activeId"
        :active-path="activePath"
        :expanded="expanded"
        :depth="(depth ?? 0) + 1"
        @navigate="(id: string) => emit('navigate', id)"
        @toggle="(id: string) => emit('toggle', id)"
      />
    </li>
  </ul>
</template>
