<template>
  <Teleport to="body">
    <div
      v-if="visible"
      :key="playKey"
      class="splash-screen"
      :class="{ 'splash-screen--leaving': leaving }"
      role="dialog"
      aria-modal="true"
      aria-label="开屏"
    >
      <div class="splash-screen__stage">
        <img class="icon-deco icon-deco--outer" src="@/assets/images/mobile/splash/3.svg" alt="" />
        <img class="icon-deco icon-deco--mid" src="@/assets/images/mobile/splash/2.svg" alt="" />
        <img class="icon-deco icon-deco--inner" src="@/assets/images/mobile/splash/1.svg" alt="" />
        <img class="icon-logo" src="@/assets/images/splash/logo.svg" alt="" />
        <img class="icon-name" src="@/assets/images/splash/name.svg" alt="" />
      </div>
    </div>
  </Teleport>
</template>

<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'

const emit = defineEmits(['done'])

const DURATION_MS = 2000
const LEAVE_MS = 220
const SPLASH_COLOR = '#7b00ff'

const visible = ref(true)
const leaving = ref(false)
const playKey = ref(0)
let closeTimer = null
let leaveTimer = null
let doneEmitted = false
let previousTheme = null
let previousHtmlBg = ''
let previousBodyBg = ''
let chromePainted = false

function setThemeColor(color) {
  document.querySelectorAll('meta[name="theme-color"]').forEach((meta) => {
    meta.remove()
  })
  const meta = document.createElement('meta')
  meta.name = 'theme-color'
  meta.content = color
  document.head.appendChild(meta)
}

function paintSplashChrome() {
  if (!chromePainted) {
    const meta = document.querySelector('meta[name="theme-color"]')
    previousTheme = meta?.getAttribute('content') ?? null
    previousHtmlBg = document.documentElement.style.backgroundColor
    previousBodyBg = document.body.style.backgroundColor
    chromePainted = true
  }
  setThemeColor(SPLASH_COLOR)
  document.documentElement.style.backgroundColor = SPLASH_COLOR
  document.body.style.backgroundColor = SPLASH_COLOR
}

function restoreSplashChrome() {
  if (!chromePainted) return
  if (previousTheme) setThemeColor(previousTheme)
  document.documentElement.style.backgroundColor = previousHtmlBg
  document.body.style.backgroundColor = previousBodyBg
  chromePainted = false
}

function emitDone() {
  if (doneEmitted) return
  doneEmitted = true
  restoreSplashChrome()
  emit('done')
}

function clearCloseTimer() {
  if (closeTimer !== null) {
    window.clearTimeout(closeTimer)
    closeTimer = null
  }
  if (leaveTimer !== null) {
    window.clearTimeout(leaveTimer)
    leaveTimer = null
  }
}

function hideSplash() {
  leaving.value = true
  leaveTimer = window.setTimeout(() => {
    visible.value = false
    leaving.value = false
    leaveTimer = null
    emitDone()
  }, LEAVE_MS)
}

function scheduleClose() {
  clearCloseTimer()
  closeTimer = window.setTimeout(() => {
    closeTimer = null
    hideSplash()
  }, DURATION_MS)
}

function startSplash() {
  clearCloseTimer()
  doneEmitted = false
  leaving.value = false
  playKey.value += 1
  visible.value = true
  paintSplashChrome()
  scheduleClose()
}

function onPageShow(event) {
  if (event.persisted) startSplash()
}

function onPrerenderingChange() {
  if (!document.prerendering) startSplash()
}

onMounted(() => {
  window.addEventListener('pageshow', onPageShow)
  paintSplashChrome()

  if (document.prerendering) {
    document.addEventListener('prerenderingchange', onPrerenderingChange, { once: true })
    return
  }

  scheduleClose()
})

onBeforeUnmount(() => {
  clearCloseTimer()
  window.removeEventListener('pageshow', onPageShow)
  document.removeEventListener('prerenderingchange', onPrerenderingChange)
  visible.value = false
  leaving.value = false
  emitDone()
})
</script>

<style lang="scss" scoped>
$stage-duration: 1s;
$stage-ease: cubic-bezier(0.33, 0, 0.2, 1);
$stage-1-delay: 0s;
$stage-2-delay: 0.18s;
$stage-3-delay: 0.36s;
$stage-4-delay: 0.58s;
$stage-5-delay: 0.78s;
$rise: 36px;

@keyframes splash-rise {
  0% {
    opacity: 0;
    transform: translate3d(0, $rise, 0);
  }
  40% {
    opacity: 1;
  }
  100% {
    opacity: 1;
    transform: translate3d(0, 0, 0);
  }
}

@keyframes splash-fade-up {
  0% {
    opacity: 0;
    transform: translate3d(0, 12px, 0);
  }
  45% {
    opacity: 1;
  }
  100% {
    opacity: 1;
    transform: translate3d(0, 0, 0);
  }
}

@keyframes splash-fade-in {
  0% {
    opacity: 0;
  }
  100% {
    opacity: 1;
  }
}

.splash-screen {
  position: fixed;
  top: 0;
  right: 0;
  bottom: 0;
  left: 0;
  z-index: 10001;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100vw;
  height: 100vh;
  height: 100dvh;
  background-color: #7b00ff;
  overflow: hidden;
  opacity: 1;
  transition: opacity 0.22s ease;

  &--leaving {
    opacity: 0;
    pointer-events: none;
  }
}

.splash-screen__stage {
  position: relative;
  width: 375px;
  height: 667px;
  flex: none;
  overflow: hidden;
}

.splash-screen img {
  position: absolute;
  max-width: none;
  opacity: 0;
  backface-visibility: hidden;
  will-change: transform, opacity;
}

.icon-deco--outer {
  left: 0;
  bottom: 0;
  width: 375px;
  height: 281.4px;
  animation: splash-rise $stage-duration $stage-ease $stage-1-delay both;
}

.icon-deco--mid {
  left: 54.4px;
  top: 339.1px;
  width: 266.2px;
  height: 169.7px;
  animation: splash-rise $stage-duration $stage-ease $stage-2-delay both;
}

.icon-deco--inner {
  left: 92.8px;
  top: 279.2px;
  width: 189.4px;
  height: 120.7px;
  animation: splash-rise $stage-duration $stage-ease $stage-3-delay both;
}

.icon-logo {
  top: 183px;
  left: 0;
  right: 0;
  width: 105.2px;
  height: auto;
  margin: 0 auto;
  animation: splash-fade-up 0.9s $stage-ease $stage-4-delay both;
}

.icon-name {
  top: 71.5px;
  left: 0;
  right: 0;
  width: 93.7px;
  height: auto;
  margin: 0 auto;
  animation: splash-fade-in 0.7s $stage-ease $stage-5-delay both;
}

@media (prefers-reduced-motion: reduce) {
  .splash-screen {
    transition: none;

    img {
      animation: none;
      opacity: 1;
      transform: none;
    }
  }
}
</style>
