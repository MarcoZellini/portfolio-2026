<script setup lang="ts">
import { computed, ref } from 'vue'

const props = defineProps<{ modelValue: string }>()
const emit = defineEmits<{ 'update:modelValue': [value: string] }>()

const items = [
  {
    key: 'home',
    label: 'Home',
    hint: 'La pagina in cui ti trovi',
    icon: '<polyline points="4,12 12,5 20,12" /><path d="M6 11v8h5v-5h2v5h5v-8" />',
  },
  {
    key: 'about',
    label: 'About',
    hint: 'Chi sono',
    icon: '<circle cx="12" cy="9" r="3.2" /><path d="M5 20c0-3.5 3-6 7-6s7 2.5 7 6" />',
  },
  {
    key: 'projects',
    label: 'Progetti',
    hint: 'Cosa ho costruito',
    icon: '<rect x="4" y="5" width="7" height="7" rx="1"/><rect x="13" y="5" width="7" height="7" rx="1"/><rect x="4" y="14" width="7" height="7" rx="1"/><rect x="13" y="14" width="7" height="7" rx="1"/>',
  },
  {
    key: 'contact',
    label: 'Contatti',
    hint: 'Parliamone',
    icon: '<rect x="3" y="6" width="18" height="12" rx="1.5"/><polyline points="3,7 12,14 21,7"/>',
  },
]

const open = ref(false)
const hovering = ref(false)
const pointerAngle = ref(0)

const size = 260
const center = size / 2
const outerRadius = size / 2 - 4
const innerRadius = outerRadius * 0.42
const badgeRadius = (innerRadius + outerRadius) / 2

function toRad(deg: number) {
  return (deg * Math.PI) / 180
}

function pointAt(angleDeg: number, r: number) {
  const rad = toRad(angleDeg)
  return {
    x: center + r * Math.sin(rad),
    y: center - r * Math.cos(rad),
  }
}

function indexFromAngle(angleDeg: number) {
  const normalized = ((((angleDeg + 45) % 360) + 360) % 360)
  return Math.floor(normalized / 90)
}

const dividers = [-45, 45, 135, 225].map((angle) => {
  const p1 = pointAt(angle, innerRadius)
  const p2 = pointAt(angle, outerRadius)
  return { x1: p1.x, y1: p1.y, x2: p2.x, y2: p2.y }
})

const arcs = items.map((item, i) => {
  const start = -45 + i * 90
  const end = start + 90
  const p1 = pointAt(start, outerRadius)
  const p2 = pointAt(end, outerRadius)
  const path = `M ${p1.x} ${p1.y} A ${outerRadius} ${outerRadius} 0 0 1 ${p2.x} ${p2.y}`

  const mid = start + 45
  const badgePos = pointAt(mid, badgeRadius)

  return { ...item, path, mid, badgePos }
})

const hubSizePercent = ((innerRadius * 2) / size) * 100

const currentIndex = computed(() => items.findIndex((item) => item.key === props.modelValue))
const activeIndex = computed(() => (hovering.value ? indexFromAngle(pointerAngle.value) : currentIndex.value))
const activeItem = computed(() => items[activeIndex.value])
const activeKey = computed(() => activeItem.value?.key)

function angleFromEvent(event: MouseEvent) {
  const circle = event.currentTarget as SVGCircleElement
  const rect = circle.ownerSVGElement!.getBoundingClientRect()
  const localX = ((event.clientX - rect.left) / rect.width) * size
  const localY = ((event.clientY - rect.top) / rect.height) * size
  const dx = localX - center
  const dy = localY - center
  const rad = Math.atan2(dx, -dy)
  return ((rad * 180) / Math.PI + 360) % 360
}

function handleMove(event: MouseEvent) {
  pointerAngle.value = angleFromEvent(event)
  hovering.value = true
}

function handleLeave() {
  hovering.value = false
}

function handleClick(event: MouseEvent) {
  const angle = angleFromEvent(event)
  const item = items[indexFromAngle(angle)]
  emit('update:modelValue', item.key)
  open.value = false
  hovering.value = false
}

function toggle() {
  open.value = !open.value
}
</script>

<template>
  <div class="radial-nav">
    <button type="button" class="trigger" @click="toggle">Naviga</button>

    <Teleport to="body">
      <Transition name="fade">
        <div v-if="open" class="overlay" @click="open = false">
          <div class="wheel-wrap" @click.stop>
            <svg class="wheel" :viewBox="`0 0 ${size} ${size}`">
              <circle :cx="center" :cy="center" :r="outerRadius" class="ring-outer" />
              <circle :cx="center" :cy="center" :r="innerRadius" class="ring-inner" />

              <circle
                :cx="center"
                :cy="center"
                :r="outerRadius"
                class="disc"
                @mousemove="handleMove"
                @mouseleave="handleLeave"
                @click="handleClick"
              />

              <line
                v-for="(d, i) in dividers"
                :key="`divider-${i}`"
                :x1="d.x1"
                :y1="d.y1"
                :x2="d.x2"
                :y2="d.y2"
                class="divider"
              />

              <path
                v-for="arc in arcs"
                :key="`arc-${arc.key}`"
                :d="arc.path"
                class="arc"
                :class="{ active: arc.key === activeKey }"
              />

              <g
                v-for="arc in arcs"
                :key="`badge-${arc.key}`"
                :transform="`translate(${arc.badgePos.x} ${arc.badgePos.y})`"
              >
                <circle r="21" class="badge" :class="{ active: arc.key === activeKey }" />
                <g transform="translate(-12 -12)" class="badge-icon" :class="{ active: arc.key === activeKey }" v-html="arc.icon" />
              </g>
            </svg>

            <div class="hub" :style="{ width: `${hubSizePercent}%`, height: `${hubSizePercent}%` }">
              <svg class="hub-icon" viewBox="0 0 24 24" v-html="activeItem?.icon" />
              <p class="hub-label">{{ activeItem?.label }}</p>
              <p class="hub-hint">{{ activeItem?.hint }}</p>
            </div>
          </div>
        </div>
      </Transition>
    </Teleport>
  </div>
</template>

<style scoped>
.radial-nav {
  position: fixed;
  left: 50%;
  bottom: 2.5rem;
  transform: translateX(-50%);
  z-index: 5;
}

.trigger {
  border-radius: 4px;
  padding: 0.85rem 2.25rem;
  border: 1px solid var(--color-border);
  background: var(--color-surface);
  color: var(--color-heading);
  font-family: inherit;
  font-size: 0.85rem;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  cursor: pointer;
  transition:
    background 0.2s,
    color 0.2s,
    border-color 0.2s;
}

.trigger:hover {
  border-color: var(--color-accent);
  color: var(--color-accent);
}

.overlay {
  position: fixed;
  inset: 0;
  z-index: 10;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--color-background);
}

.wheel-wrap {
  position: relative;
  width: min(90vmin, 720px);
  height: min(90vmin, 720px);
}

.wheel {
  width: 100%;
  height: 100%;
  filter: drop-shadow(0 20px 40px rgba(0, 0, 0, 0.5));
}

.ring-outer,
.ring-inner {
  fill: none;
  stroke: var(--color-border);
  stroke-width: 1;
  pointer-events: none;
}

.disc {
  fill: transparent;
  cursor: pointer;
}

.divider {
  stroke: var(--color-border);
  stroke-width: 1;
  pointer-events: none;
}

.arc {
  fill: none;
  stroke: var(--color-border);
  stroke-width: 3;
  pointer-events: none;
  transition:
    stroke 0.15s,
    stroke-width 0.15s;
}

.arc.active {
  stroke: var(--color-accent);
  stroke-width: 6;
}

.badge {
  fill: var(--color-surface);
  stroke: var(--color-border);
  stroke-width: 1;
  pointer-events: none;
  transition:
    fill 0.15s,
    stroke 0.15s;
}

.badge.active {
  fill: var(--color-accent);
  stroke: var(--color-accent);
}

.badge-icon {
  fill: none;
  stroke: var(--color-text-muted);
  stroke-width: 1.6;
  stroke-linecap: round;
  stroke-linejoin: round;
  pointer-events: none;
  transition: stroke 0.15s;
}

.badge-icon.active {
  stroke: var(--color-background);
}

.hub {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 0.35rem;
  text-align: center;
  pointer-events: none;
}

.hub-icon {
  width: 28px;
  height: 28px;
  fill: none;
  stroke: var(--color-heading);
  stroke-width: 1.6;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.hub-label {
  color: var(--color-heading);
  font-family: inherit;
  font-size: 1.1rem;
  font-weight: 700;
}

.hub-hint {
  color: var(--color-text-muted);
  font-family: inherit;
  font-size: 0.7rem;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
