<script setup lang="ts">
import { storeShots } from '~/data/site'

type Depth = 'front' | 'back1' | 'back2' | 'far' | 'out'

const DEPTH_CLASS: Record<Depth, string> = {
  front: 'z-5 cursor-pointer duration-700',
  back1: 'z-4 -translate-y-4.5 scale-94 brightness-80 duration-700 lg:-translate-y-7.5 dark:brightness-90',
  back2: 'z-3 -translate-y-9 scale-88 brightness-62 duration-700 lg:-translate-y-15 dark:brightness-78',
  far: 'pointer-events-none z-2 -translate-y-9 scale-88 opacity-0 duration-700 lg:-translate-y-15',
  out: 'pointer-events-none z-6 translate-x-[8%] translate-y-[10%] rotate-5 opacity-0 duration-300 ease-in',
}

const INTERVAL = 4200
const count = storeShots.length

const root = useTemplateRef<HTMLElement>('root')
const current = ref(0)
const playing = ref(false)
const hovered = ref(false)
const focused = ref(false)
const visible = ref(false)
let timer: ReturnType<typeof setTimeout> | undefined
let observer: IntersectionObserver | undefined

const cards = computed(() => storeShots.map((store, index) => {
  const distance = (index - current.value + count) % count
  const depth: Depth = distance === 0 ? 'front' : distance === count - 1 ? 'out' : distance === 1 ? 'back1' : distance === 2 ? 'back2' : 'far'
  return { ...store, depth, src: usePublicUrl(`/stores/full/${store.key}.webp`) }
}))

const active = computed(() => storeShots[current.value]!)
const running = computed(() => playing.value && !hovered.value && !focused.value && visible.value)

function schedule() {
  clearTimeout(timer)
  if (!running.value) return
  timer = setTimeout(() => {
    current.value = (current.value + 1) % count
    schedule()
  }, INTERVAL)
}

function step(direction: 1 | -1) {
  current.value = (current.value + direction + count) % count
  schedule()
}

function onFocusChange() {
  const target = document.activeElement
  focused.value = !!root.value && !!target && root.value.contains(target) && target.matches(':focus-visible')
}

watch(running, schedule)

onMounted(() => {
  playing.value = !matchMedia('(prefers-reduced-motion: reduce)').matches
  observer = new IntersectionObserver(([entry]) => {
    visible.value = !!entry?.isIntersecting
  }, { threshold: 0.4 })
  if (root.value) observer.observe(root.value)
})

onBeforeUnmount(() => {
  clearTimeout(timer)
  observer?.disconnect()
})

const roundButton = `grid size-11 place-items-center rounded-full border border-muted/45 bg-surface text-fg transition-[border-color] hover:border-fg ${focusRing}`
</script>

<template>
  <div
    ref="root"
    class="relative grid w-full justify-items-center gap-5"
    role="group"
    aria-roledescription="carousel"
    aria-label="Shopware stores I built"
    @pointerenter="hovered = true"
    @pointerleave="hovered = false"
    @focusin="onFocusChange"
    @focusout="focused = false"
  >
    <div
      class="mt-10 grid w-[min(100%,640px)] lg:mt-16"
      :class="scrollRise"
    >
      <div
        v-for="card in cards"
        :key="card.key"
        class="col-start-1 row-start-1 origin-top overflow-clip rounded-[14px] bg-frame shadow-[0_30px_70px_-26px_#000b] transition-[translate,scale,rotate,opacity,filter] ease-[cubic-bezier(.2,.8,.2,1)] motion-reduce:transition-none dark:shadow-[0_0_0_1px_#ffffff26,0_30px_70px_-26px_#000]"
        :class="DEPTH_CLASS[card.depth]"
        :aria-hidden="card.depth !== 'front'"
        @click="card.depth === 'front' && step(1)"
      >
        <div class="flex h-6.5 items-center gap-[7px] bg-frame-bar px-3">
          <span class="size-[7px] flex-none rounded-full bg-win-red" />
          <span class="size-[7px] flex-none rounded-full bg-win-yellow" />
          <span class="size-[7px] flex-none rounded-full bg-win-green" />
          <span class="ml-2.5 h-4 min-w-2/5 truncate rounded-sm bg-frame-url px-2 text-[0.65625rem]/4 text-frame-ink">{{ card.domain }}</span>
        </div>
        <img
          :src="card.src"
          :alt="`${card.name} home page`"
          width="1120"
          height="700"
          loading="lazy"
          decoding="async"
          class="block aspect-[16/10] h-auto w-full object-cover object-top"
        >
      </div>
    </div>

    <div class="relative z-7 flex items-center gap-3">
      <button
        type="button"
        :class="roundButton"
        aria-label="Previous store"
        @click="step(-1)"
      >
        <svg
          viewBox="0 0 16 16"
          class="size-4"
          fill="none"
          stroke="currentColor"
          stroke-width="1.8"
          aria-hidden="true"
        ><path d="M10 3 5 8l5 5" /></svg>
      </button>
      <p
        class="m-0 min-w-[150px] text-center text-[0.9375rem]"
        :aria-live="running ? 'off' : 'polite'"
      >
        <b class="font-semibold">{{ active.name }}</b>
        <span class="ml-1.5 text-muted tabular-nums">{{ current + 1 }} / {{ count }}</span>
      </p>
      <button
        type="button"
        :class="roundButton"
        aria-label="Next store"
        @click="step(1)"
      >
        <svg
          viewBox="0 0 16 16"
          class="size-4"
          fill="none"
          stroke="currentColor"
          stroke-width="1.8"
          aria-hidden="true"
        ><path d="m6 3 5 5-5 5" /></svg>
      </button>
      <button
        type="button"
        :class="roundButton"
        :aria-label="playing ? 'Pause slideshow' : 'Play slideshow'"
        @click="playing = !playing"
      >
        <svg
          v-if="playing"
          viewBox="0 0 16 16"
          class="size-4"
          fill="currentColor"
          aria-hidden="true"
        ><path d="M4.5 3h2.2v10H4.5zM9.3 3h2.2v10H9.3z" /></svg>
        <svg
          v-else
          viewBox="0 0 16 16"
          class="size-4"
          fill="currentColor"
          aria-hidden="true"
        ><path d="M5 3v10l8-5z" /></svg>
      </button>
    </div>
  </div>
</template>
