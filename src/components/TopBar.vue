<script setup>
import { computed, nextTick } from 'vue'
import { store } from '../store.js'
import { meta } from '../data/metrics.js'
import { ARMORS } from '../data/meta.js'
import { armorName, t } from '../i18n/index.js'
import ApexLogo from './ApexLogo.vue'
import Seg from './Seg.vue'

const TABS = ['overview', 'explore', 'compare', 'hitrate']
const DOC_URL = 'https://docs.qq.com/sheet/DVHRMRG9Jdm5Udm10?tab=000001'

const armorOptions = computed(() =>
  ARMORS.map(a => ({
    value: a.key,
    label: store.mobile ? t(`armor.short.${a.key}`) : armorName(a.key),
    title: `${armorName(a.key)} (${a.hp})`,
    color: `var(${a.color})`
  }))
)
const toggleTheme = () => {
  const update = () => {
    store.theme = store.theme === 'dark' ? 'light' : 'dark'
    return nextTick()
  }
  if (store.reducedMotion || !document.startViewTransition) return update()
  document.startViewTransition(update)
}

const showArmor = computed(() => store.tab !== 'hitrate')
</script>

<template>
  <header class="topbar">
    <a class="brand" aria-label="Apex Weapons Lab" href="#overview" @click.prevent="store.tab = 'overview'">
      <ApexLogo />
      <strong>Apex Weapons Lab</strong>
      <span class="season">S{{ meta.season }}</span>
    </a>

    <nav :class="store.mobile ? 'tabbar' : 'tabs'" :style="{ '--tab': TABS.indexOf(store.tab) }">
      <button
        v-for="tab in TABS"
        :key="tab"
        :aria-current="store.tab === tab ? 'page' : null"
        @click="store.tab = tab"
      >
        <svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
          <path v-if="tab === 'overview'" d="M3 3h7v7H3zM14 3h7v7h-7zM3 14h7v7H3zM14 14h7v7h-7z" />
          <path v-else-if="tab === 'explore'" d="M3 3v18h18M7 14l4-5 4 3 6-8m-5 0h5v5" />
          <path v-else-if="tab === 'compare'" d="M4 6h6v14H4zM14 3h6v17h-6z" />
          <template v-else>
            <circle cx="12" cy="12" r="8"/><circle cx="12" cy="12" r="3"/>
            <path d="M12 2v2m0 16v2M2 12h2m16 0h2"/>
          </template>
        </svg>
        <span>{{ t(`nav.${tab}`) }}</span>
        <span v-if="tab === 'compare' && store.compare.length" class="compare-count">{{ store.compare.length }}</span>
      </button>
    </nav>

    <div class="grow"></div>

    <div v-if="showArmor" class="armor">
      <span class="label">{{ t('armor.label') }}</span>
      <Seg v-model="store.armor" :options="armorOptions" />
    </div>

    <button class="btn lang" :title="t('lang.toggle')" @click="store.lang = store.lang === 'zh' ? 'en' : 'zh'">
      {{ store.lang === 'zh' ? 'EN' : '中' }}
    </button>

    <button
      class="icon-btn"
      :title="t('theme.toggle')"
      :aria-label="t('theme.toggle')"
      @click="toggleTheme"
    >
      <svg v-if="store.theme === 'dark'" viewBox="0 0 24 24"><circle cx="12" cy="12" r="4" /><path d="M12 3v2M12 19v2M3 12h2M19 12h2M5.6 5.6 7 7M17 17l1.4 1.4M5.6 18.4 7 17M17 7l1.4-1.4" /></svg>
      <svg v-else viewBox="0 0 24 24"><path d="M20 14.5A8 8 0 1 1 9.5 4a6.5 6.5 0 0 0 10.5 10.5Z" /></svg>
    </button>

    <a class="icon-btn" :href="DOC_URL" target="_blank" rel="noopener noreferrer" :title="t('nav.doc')" :aria-label="t('nav.doc')">
      <svg viewBox="0 0 24 24"><path d="M7 3h7l5 5v13H7zM14 3v5h5M10 13h6M10 17h6" /></svg>
    </a>
  </header>
</template>

<style scoped>
.topbar {
  display: flex;
  align-items: center;
  gap: 8px;
  min-height: 60px;
  padding: 0 var(--gutter);
  background: var(--panel);
  border-bottom: 1px solid var(--line);
}

.grow {
  flex: 1;
}

.brand {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-right: 10px;
  white-space: nowrap;
}

.brand strong {
  font-size: 16px;
  font-weight: 650;
  letter-spacing: -.025em;
}

.season, .compare-count {
  padding: 2px 6px;
  border-radius: 5px;
  color: var(--accent);
  background: var(--tint);
  font-size: 11px;
  font-weight: 700;
}

.compare-count {
  position: absolute;
  top: 6px;
  right: 0;
  padding: 0 4px;
}

.tabs {
  position: relative;
  display: grid;
  grid-template-columns: repeat(4, 1fr);
}

.tabs button {
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 7px;
  height: 60px;
  padding: 0 clamp(10px, 1.2vw, 24px);
  border: 0;
  background: transparent;
  white-space: nowrap;
  font-weight: 550;
  color: var(--text-2);
  transition: color 160ms ease, background-color 160ms ease;
}

.tabs button:hover {
  background: var(--hover);
}

.tabs button[aria-current] {
  color: var(--accent);
  font-weight: 650;
}

.tabs::after, .tabbar::before {
  content: '';
  position: absolute;
  bottom: -1px;
  left: 0;
  width: 25%;
  height: 3px;
  background: var(--brand);
  border-radius: 2px;
  transform: translateX(calc(var(--tab) * 100%)) scaleX(.75);
  transition: transform 240ms var(--ease);
}

.armor {
  display: flex;
  align-items: center;
  gap: 8px;
}

.lang {
  width: 38px;
  padding: 0;
  font-weight: 600;
}

.tabbar {
  position: fixed;
  right: 0;
  bottom: 0;
  left: 0;
  z-index: 40;
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  padding: 4px 0 calc(4px + env(safe-area-inset-bottom));
  border-top: 1px solid var(--line);
  background: color-mix(in srgb, var(--panel) 92%, transparent);
  backdrop-filter: blur(12px);
}

.tabbar::before {
  top: 0;
  transform: translateX(calc(var(--tab) * 100%)) scaleX(.45);
}

.tabbar button {
  position: relative;
  display: grid;
  justify-items: center;
  gap: 2px;
  padding: 6px 0 4px;
  border: 0;
  background: transparent;
  color: var(--text-3);
  font-size: 11px;
}

.tabbar svg {
  width: 22px;
  height: 22px;
  fill: none;
  stroke: currentColor;
  stroke-width: 1.7;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.tabbar button[aria-current] {
  color: var(--brand);
  font-weight: 650;
}

@media (min-width: 761px) and (max-width: 1280px) {
  .season, .armor .label { display: none; }
  :lang(en) .tabs .icon { display: none; }
  .tabs button { padding: 0 10px; }
  .topbar { gap: 4px; }
  .armor :deep(.seg button) { padding: 0 7px; }
}

@media (min-width: 761px) and (max-width: 1050px) {
  .brand strong, .tabs .icon { display: none; }
  .brand { margin-right: 0; }
}

@media (min-width: 761px) and (max-width: 860px) {
  .armor :deep(.dot) { display: none; }
  .tabs button { padding: 0 7px; font-size: 13px; }
}

@media (max-width: 760px) {
  .topbar {
    flex-wrap: wrap;
    gap: 8px;
    min-height: 0;
    padding: 8px 12px 10px;
  }

  .brand strong {
    font-size: 14px;
  }

  .armor {
    order: 5;
    width: 100%;
  }

  .armor .label {
    display: none;
  }

  .armor :deep(.seg) {
    display: grid;
    flex: 1;
    grid-template-columns: repeat(4, 1fr);
  }

  .armor :deep(.seg button) {
    justify-content: center;
    height: 30px;
  }
}

@media (max-width: 400px) {
  .season { display: none; }
  .topbar { gap: 4px; }
  .brand { gap: 6px; margin-right: 0; }
}
</style>
