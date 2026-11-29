<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onMounted, reactive, ref, watch } from 'vue'
import { useData, useRoute } from 'vitepress'
import TocTree, { type TocItem } from './TocTree.vue'

interface SavedPosition {
  id: string
  title: string
  offset: number
  savedAt: number
}

const { frontmatter: data } = useData()
const route = useRoute()

const contentRef = ref<HTMLElement | null>(null)
const sidebarRef = ref<HTMLElement | null>(null)

const toc = ref<TocItem[]>([])
const activeId = ref('')
const expanded = reactive(new Set<string>())
const drawerOpen = ref(false)

const progress = ref(0)
const progressMarks = [25, 50, 75, 100]

const resumePosition = ref<SavedPosition | null>(null)
const trackingEnabled = ref(false)

const ACTIVE_THRESHOLD = 120
const MIN_SCROLL_TO_SAVE = 300

const storageKey = computed(() => `book-position:${route.path}`)

let headings: HTMLElement[] = []
const parentOf = new Map<string, string>()

function headingText(el: HTMLElement): string {
  const clone = el.cloneNode(true) as HTMLElement
  clone.querySelectorAll('.header-anchor').forEach((a) => a.remove())
  return (clone.textContent ?? '').replace(/​/g, '').trim()
}

function buildToc() {
  const root = contentRef.value
  if (!root) return

  headings = Array.from(root.querySelectorAll<HTMLElement>('h1[id], h2[id], h3[id], h4[id]'))
  parentOf.clear()

  const items: TocItem[] = []
  const stack: TocItem[] = []

  for (const el of headings) {
    const item: TocItem = {
      id: el.id,
      text: headingText(el),
      level: Number(el.tagName.substring(1)),
      children: []
    }

    while (stack.length && stack[stack.length - 1].level >= item.level) stack.pop()

    const parent = stack[stack.length - 1]
    if (parent) {
      parent.children.push(item)
      parentOf.set(item.id, parent.id)
    } else {
      items.push(item)
    }

    stack.push(item)
  }

  toc.value = items
}

const activePath = computed(() => {
  const path: string[] = []
  let id: string | undefined = activeId.value
  while (id) {
    path.push(id)
    id = parentOf.get(id)
  }
  return path
})

function absoluteTop(el: HTMLElement) {
  return el.getBoundingClientRect().top + window.scrollY
}

function currentHeading(): HTMLElement | undefined {
  let current: HTMLElement | undefined
  for (const el of headings) {
    if (el.getBoundingClientRect().top <= ACTIVE_THRESHOLD) current = el
    else break
  }
  return current
}

function readSaved(): SavedPosition | null {
  try {
    const raw = localStorage.getItem(storageKey.value)
    return raw ? (JSON.parse(raw) as SavedPosition) : null
  } catch {
    return null
  }
}

function savePosition(heading: HTMLElement | undefined) {
  try {
    if (!heading || window.scrollY < MIN_SCROLL_TO_SAVE) {
      localStorage.removeItem(storageKey.value)
      return
    }

    const position: SavedPosition = {
      id: heading.id,
      title: headingText(heading),
      offset: Math.round(window.scrollY - absoluteTop(heading)),
      savedAt: Date.now()
    }

    localStorage.setItem(storageKey.value, JSON.stringify(position))
  } catch {
    // storage unavailable (private mode, quota) - ignore
  }
}

function updateProgress() {
  const content = contentRef.value
  if (!content) return

  const rect = content.getBoundingClientRect()
  const scrollable = rect.height - window.innerHeight
  const fraction = scrollable > 0 ? -rect.top / scrollable : rect.bottom <= window.innerHeight ? 1 : 0

  progress.value = Math.round(Math.min(1, Math.max(0, fraction)) * 100)
}

let ticking = false
let saveTimer: ReturnType<typeof setTimeout> | undefined

function onScroll() {
  if (ticking) return
  ticking = true

  requestAnimationFrame(() => {
    ticking = false

    updateProgress()

    const heading = currentHeading()
    activeId.value = heading?.id ?? ''

    if (trackingEnabled.value) {
      clearTimeout(saveTimer)
      saveTimer = setTimeout(() => savePosition(heading), 250)
    }
  })
}

watch(activeId, (id) => {
  if (id) {
    // Keep only the branch containing the active heading open: any previously
    // expanded section on the same level (and its descendants) collapses.
    expanded.clear()
    activePath.value.forEach((p) => expanded.add(p))
  }

  nextTick(() => {
    const sidebar = sidebarRef.value
    const link = sidebar?.querySelector<HTMLElement>(`[data-toc-id="${CSS.escape(id)}"]`)
    if (!sidebar || !link) return

    const linkTop = link.getBoundingClientRect().top - sidebar.getBoundingClientRect().top + sidebar.scrollTop
    if (linkTop < sidebar.scrollTop + 40 || linkTop > sidebar.scrollTop + sidebar.clientHeight - 60) {
      sidebar.scrollTo({ top: Math.max(0, linkTop - sidebar.clientHeight / 3) })
    }
  })
})

function toggle(id: string) {
  if (expanded.has(id)) expanded.delete(id)
  else expanded.add(id)
}

function onNavigate() {
  drawerOpen.value = false
}

function continueReading() {
  const position = resumePosition.value
  resumePosition.value = null

  if (position) {
    const el = document.getElementById(position.id)
    if (el) window.scrollTo({ top: absoluteTop(el) + position.offset })
  }

  trackingEnabled.value = true
}

function startFromBeginning() {
  resumePosition.value = null
  window.scrollTo({ top: 0 })
  trackingEnabled.value = true
}

function onKeydown(e: KeyboardEvent) {
  if (e.key !== 'Escape') return
  if (resumePosition.value) startFromBeginning()
  else drawerOpen.value = false
}

onMounted(() => {
  buildToc()

  window.addEventListener('scroll', onScroll, { passive: true })
  window.addEventListener('resize', onScroll, { passive: true })
  window.addEventListener('keydown', onKeydown)

  requestAnimationFrame(() => {
    onScroll()

    const saved = readSaved()
    const hasTarget = !!window.location.hash
    const alreadyScrolled = window.scrollY > MIN_SCROLL_TO_SAVE

    if (saved && !hasTarget && !alreadyScrolled && document.getElementById(saved.id)) {
      resumePosition.value = saved
    } else {
      trackingEnabled.value = true
    }
  })
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', onScroll)
  window.removeEventListener('resize', onScroll)
  window.removeEventListener('keydown', onKeydown)
  clearTimeout(saveTimer)
})
</script>

<template>
  <article class="xl:divide-y xl:divide-gray-200 dark:xl:divide-slate-200/5">
    <header class="pt-6 xl:pb-10 space-y-1 text-center">
      <h1
        class="text-3xl leading-9 font-extrabold text-gray-900 dark:text-white tracking-tight sm:text-4xl sm:leading-10 md:text-5xl md:leading-14"
      >
        {{ data.title }}
      </h1>
      <h2 v-if="data.subtitle" class="text-xl leading-9 font-extrabold text-gray-700 dark:text-gray-500 tracking-tight sm:text-2xl sm:leading-10 md:text-3xl md:leading-14">
        {{ data.subtitle }}
      </h2>
    </header>

    <div class="xl:grid xl:grid-cols-4 xl:gap-x-10 pb-16 xl:pb-20">
      <!-- Desktop table of contents -->
      <aside class="hidden xl:block xl:col-span-1" aria-label="Table of contents">
        <div
          ref="sidebarRef"
          class="sticky top-4 max-h-[calc(100vh-2rem)] overflow-y-auto pt-10 pb-8 text-sm"
        >
          <h2 class="text-xs tracking-wide uppercase text-gray-500 dark:text-white mb-3 pl-5">Contents</h2>
          <TocTree
            :items="toc"
            :active-id="activeId"
            :active-path="activePath"
            :expanded="expanded"
            @navigate="onNavigate"
            @toggle="toggle"
          />
        </div>
      </aside>

      <div class="xl:col-span-3">
        <div ref="contentRef">
          <Content class="prose dark:prose-invert max-w-none pt-10 pb-8" />
        </div>

        <footer class="text-sm font-medium leading-5 border-t border-gray-200 dark:border-slate-200/5">
          <div class="pt-8">
            <a class="link" href="/">← Back to the blog</a>
          </div>
        </footer>
      </div>
    </div>

    <!-- Reading progress indicator -->
    <div
      class="fixed z-20 top-3 bottom-3 left-1 xl:left-[calc(50%-32rem-1.5rem)] pointer-events-none"
      role="progressbar"
      aria-label="Reading progress"
      aria-valuemin="0"
      aria-valuemax="100"
      :aria-valuenow="progress"
    >
      <div class="relative h-full w-0.5">
        <div class="absolute inset-y-0 left-0 border-l-2 border-dotted border-gray-300 dark:border-slate-600"></div>
        <div
          class="absolute top-0 left-0 border-l-2 border-solid border-gray-500 dark:border-gray-400 transition-[height] duration-150"
          :style="{ height: progress + '%' }"
        ></div>
        <div
          v-for="mark in progressMarks"
          :key="mark"
          class="absolute left-1/2 -translate-x-1/2 -translate-y-1/2 flex items-center"
          :style="{ top: mark + '%' }"
        >
          <span
            class="block w-2.5 h-2.5 rounded-full border-2 transition-colors"
            :class="progress >= mark
              ? 'bg-gray-500 border-gray-500 dark:bg-gray-400 dark:border-gray-400'
              : 'bg-white dark:bg-slate-900 border-gray-300 dark:border-slate-600'"
          ></span>
          <span
            class="hidden xl:block absolute right-4 text-xs tabular-nums transition-colors"
            :class="progress >= mark ? 'text-gray-600 dark:text-gray-300 font-semibold' : 'text-gray-400 dark:text-slate-500'"
          >
            {{ mark }}%
          </span>
        </div>
      </div>
    </div>

    <!-- Mobile / tablet table of contents -->
    <button
      type="button"
      class="xl:hidden fixed bottom-5 right-5 z-30 flex items-center gap-2 rounded-full bg-gray-900 text-white dark:bg-white dark:text-gray-900 shadow-lg px-4 py-2 text-sm font-medium"
      aria-label="Open table of contents"
      @click="drawerOpen = true"
    >
      <svg class="w-4 h-4" viewBox="0 0 20 20" fill="currentColor" aria-hidden="true">
        <path d="M3 5h14v2H3V5zm0 4h14v2H3V9zm0 4h10v2H3v-2z" />
      </svg>
      Contents
    </button>

    <div v-if="drawerOpen" class="xl:hidden fixed inset-0 z-40" role="dialog" aria-modal="true" aria-label="Table of contents">
      <div class="absolute inset-0 bg-black/40" @click="drawerOpen = false"></div>
      <div class="absolute inset-y-0 right-0 w-80 max-w-[85vw] bg-white dark:bg-slate-900 shadow-xl flex flex-col">
        <div class="flex items-center justify-between px-4 py-3 border-b border-gray-200 dark:border-slate-700">
          <h2 class="text-xs tracking-wide uppercase text-gray-500 dark:text-white">Contents</h2>
          <button
            type="button"
            class="text-gray-500 hover:text-gray-900 dark:hover:text-white text-xl leading-none"
            aria-label="Close table of contents"
            @click="drawerOpen = false"
          >
            ×
          </button>
        </div>
        <div class="flex-1 overflow-y-auto px-2 py-3 text-sm">
          <TocTree
            :items="toc"
            :active-id="activeId"
            :active-path="activePath"
            :expanded="expanded"
            @navigate="onNavigate"
            @toggle="toggle"
          />
        </div>
      </div>
    </div>

    <!-- Resume reading dialog -->
    <div
      v-if="resumePosition"
      class="fixed inset-0 z-50 flex items-center justify-center p-4"
      role="dialog"
      aria-modal="true"
      aria-labelledby="resume-title"
    >
      <div class="absolute inset-0 bg-black/40"></div>
      <div class="relative w-full max-w-md rounded-lg bg-white dark:bg-slate-800 shadow-xl p-6">
        <h2 id="resume-title" class="text-lg font-bold text-gray-900 dark:text-white">Welcome back</h2>
        <p class="mt-2 text-sm text-gray-600 dark:text-gray-300">
          Would you like to continue reading from where you left off?
        </p>
        <p class="mt-3 text-sm font-semibold text-gray-900 dark:text-gray-100">
          {{ resumePosition.title }}
        </p>
        <div class="mt-6 flex flex-col-reverse sm:flex-row sm:justify-end gap-2">
          <button
            type="button"
            class="rounded-md px-4 py-2 text-sm font-medium text-gray-700 dark:text-gray-200 hover:bg-gray-100 dark:hover:bg-slate-700"
            @click="startFromBeginning"
          >
            Start from the beginning
          </button>
          <button
            type="button"
            class="rounded-md px-4 py-2 text-sm font-medium text-white bg-emerald-600 hover:bg-emerald-500"
            autofocus
            @click="continueReading"
          >
            Continue reading
          </button>
        </div>
      </div>
    </div>
  </article>
</template>
