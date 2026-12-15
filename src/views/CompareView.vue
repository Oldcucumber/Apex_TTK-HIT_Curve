<script setup>
import { computed, ref } from 'vue'
import { classOf, classVar } from '../data/meta.js'
import { GROUPS, METRICS, METRIC, byBest, display, isAbility, percentile, value, weaponById, weapons } from '../data/metrics.js'
import { store, toggleCompare, MAX_COMPARE } from '../store.js'
import { clsName, fullName, metricName, nameOf, t } from '../i18n/index.js'
import { useChart } from '../charts/useChart.js'
import { FONT, tooltip } from '../charts/theme.js'

const SLOT_VARS = ['--k1', '--k2', '--k3', '--k4']
const AXES = [
  { id: 'ttk', metric: 'ttk' },
  { id: 'ttm', metric: 'ttm' },
  { id: 'dps', metric: 'dps' },
  { id: 'reload', metric: 'reloadEmpty' },
  { id: 'ads', metric: 'ads' },
  { id: 'recoil', metric: 'recoil' },
  { id: 'hipAcc', metric: 'hipAcc' }
]

const query = ref('')
const host = ref(null)

const chosen = computed(() => store.compare.map(id => weaponById.get(id)).filter(Boolean))
const slotColor = i => `var(${SLOT_VARS[i]})`
const full = computed(() => store.compare.length >= MAX_COMPARE)

const list = computed(() => {
  const q = query.value.trim().toLowerCase()
  return weapons
    .filter(w => !q || [...w.name.zh, ...w.name.en, clsName(w.cls)].join(' ').toLowerCase().includes(q))
    .sort((a, b) => classOf(a.cls).order - classOf(b.cls).order || a.id - b.id)
})

const rows = computed(() => {
  const rowsOut = []
  for (const g of GROUPS) {
    rowsOut.push({ group: g })
    for (const m of METRICS.filter(x => x.group === g)) {
      const vals = chosen.value.map(w => value(w, m, store.armor))
      const valid = vals.filter(v => v != null)
      const best = valid.length > 1 ? (m.dir === 'low' ? Math.min(...valid) : Math.max(...valid)) : null
      rowsOut.push({
        m,
        cells: chosen.value.map((w, i) => ({
          text: display(w, m, store.armor),
          best: best != null && vals[i] === best && Math.min(...valid) !== Math.max(...valid)
        }))
      })
    }
  }
  return rowsOut
})

// Per-weapon strongest / weakest radar axes, for a quick written read of the chart
const profiles = computed(() =>
  chosen.value.map((w, i) => {
    const scores = AXES
      .map(a => ({ id: a.id, p: percentile(w, METRIC[a.metric], store.armor) }))
      .filter(s => s.p != null)
      .sort((a, b) => b.p - a.p)
    return { w, i, top: scores.slice(0, 2), low: scores.length > 3 ? scores[scores.length - 1] : null }
  })
)

const build = tk => {
  const slots = SLOT_VARS.map(v => getComputedStyle(document.documentElement).getPropertyValue(v).trim())
  return {
    animationDuration: 280,
    tooltip: { ...tooltip(tk), trigger: 'item' },
    radar: {
      indicator: AXES.map(a => {
        const name = t(`cp.ax.${a.id}`)
        return { name: store.lang === 'en' ? name.replace(' ', '\n') : name, max: 100 }
      }),
      radius: store.lang === 'en' ? '52%' : '61%',
      axisNameGap: 8,
      center: ['50%', '52%'],
      splitNumber: 5,
      axisName: { color: tk.soft, fontSize: store.mobile ? 11 : 12, fontFamily: FONT },
      axisLine: { lineStyle: { color: tk.line } },
      splitLine: { lineStyle: { color: tk.line } },
      splitArea: { areaStyle: { color: [tk.panel, tk.bg] } }
    },
    series: [{
      type: 'radar',
      symbolSize: 5,
      data: chosen.value.map((w, i) => ({
        name: fullName(w),
        value: AXES.map(a => percentile(w, METRIC[a.metric], store.armor) ?? 0),
        itemStyle: { color: slots[i] },
        lineStyle: { color: slots[i], width: 2 },
        areaStyle: { color: slots[i], opacity: 0.1 }
      }))
    }]
  }
}

useChart(host, build, [chosen, () => store.armor, () => store.mobile])
const clear = () => { store.compare.splice(0) }

// One-click starting points for an empty comparison
const PRESETS = ['ttk', 'dps', 'ttm']
const pickTop = key => {
  const m = METRIC[key]
  const top = weapons
    .filter(w => !isAbility(w) && value(w, m, store.armor) != null)
    .sort(byBest(m, store.armor))
    .slice(0, 3)
  store.compare.splice(0, store.compare.length, ...top.map(w => w.id))
}
</script>

<template>
  <section class="view compare" :class="{ vacant: !chosen.length }">
    <aside class="card picker">
      <header>
        <b>{{ t('cp.title') }}</b>
        <button v-if="chosen.length" class="btn" @click="clear">{{ t('cp.clear') }}</button>
      </header>

      <ul class="chosen">
        <li v-for="(w, i) in chosen" :key="w.id" :style="{ '--slot': slotColor(i) }">
          <i class="swatch"></i>
          <span class="nm"><b>{{ nameOf(w).base }}</b><small v-if="nameOf(w).state">{{ nameOf(w).state }}</small></span>
          <button class="icon-btn" :aria-label="t('dr.remove')" @click="toggleCompare(w.id)">
            <svg viewBox="0 0 24 24"><path d="M6 6l12 12M18 6 6 18" /></svg>
          </button>
        </li>
        <li v-if="!chosen.length" class="muted ph">{{ t('cp.pick', { n: MAX_COMPARE }) }}</li>
      </ul>

      <input v-model="query" :aria-label="t('cp.search')" class="field" type="search" :placeholder="t('cp.search')">

      <ul class="list">
        <li
          v-for="w in list"
          :key="w.id"
          :class="{ on: store.compare.includes(w.id), off: full && !store.compare.includes(w.id) }"
          :style="{ '--dot': classVar(w.cls) }"
          :title="full && !store.compare.includes(w.id) ? t('cp.full', { n: MAX_COMPARE }) : ''"
          role="button"
          :tabindex="full && !store.compare.includes(w.id) ? -1 : 0"
          :aria-pressed="store.compare.includes(w.id)"
          :aria-disabled="full && !store.compare.includes(w.id)"
          @keydown.space.prevent="toggleCompare(w.id)"
          @keydown.enter="toggleCompare(w.id)"
          @click="toggleCompare(w.id)"
        >
          <i class="dot"></i>
          <span class="nm"><b>{{ nameOf(w).base }}</b><small v-if="nameOf(w).state">{{ nameOf(w).state }}</small></span>
          <span class="num muted">{{ display(w, METRIC.ttk, store.armor) }}s</span>
        </li>
        <li v-if="!list.length" class="muted">{{ t('ov.empty') }}</li>
      </ul>
    </aside>

    <div class="card radar">
      <h3 v-if="chosen.length" class="label">{{ t('cp.radar') }}</h3>
      <div class="radar-host"><div ref="host" class="chart-host"></div></div>
      <ul v-if="chosen.length" class="profiles">
        <li v-for="pf in profiles" :key="pf.w.id" :style="{ '--slot': slotColor(pf.i) }">
          <i class="swatch"></i>
          <b>{{ nameOf(pf.w).base }}</b>
          <span class="up">{{ pf.top.map(s => `${t(`cp.ax.${s.id}`)} ${s.p}`).join(' · ') }}</span>
          <span v-if="pf.low" class="down">{{ t(`cp.ax.${pf.low.id}`) }} {{ pf.low.p }}</span>
        </li>
      </ul>
      <div v-if="!chosen.length" class="empty cover">
        <div>
          <svg class="preview" viewBox="0 0 180 150" fill="none" aria-hidden="true">
            <g stroke="var(--line-2)" stroke-linejoin="round">
              <path d="M90 9 148 42v66l-58 33-58-33V42zM90 31l39 22v44l-39 22-39-22V53zM90 53l19 11v22L90 97 71 86V64z"/>
              <path d="M90 9v132M32 42l116 66m0-66L32 108"/>
            </g>
            <g stroke-width="2" fill-opacity=".12" stroke-linejoin="round">
              <path stroke="var(--k2)" fill="var(--k2)" d="M90 40l53 5-34 41-19 36-43-22 19-39z"/>
              <path stroke="var(--accent)" fill="var(--accent)" d="M90 16l23 46 20 38-43-5-29-3-18-44z"/>
            </g>
          </svg>
          <p>{{ t('cp.empty') }}</p>
          <div class="quick">
            <button v-for="k in PRESETS" :key="k" class="btn" @click="pickTop(k)">{{ t('cp.top3', { m: metricName(METRIC[k]) }) }}</button>
          </div>
        </div>
      </div>
    </div>

    <div v-if="chosen.length" class="card detail">
      <h3 class="label">{{ t('cp.table') }}</h3>
      <div class="scroll">
        <table>
          <thead>
            <tr>
              <th></th>
              <th v-for="(w, i) in chosen" :key="w.id" :style="{ '--slot': slotColor(i) }">
                <i class="swatch"></i>{{ nameOf(w).base }}
                <small v-if="nameOf(w).state">{{ nameOf(w).state }}</small>
              </th>
            </tr>
          </thead>
          <tbody>
            <template v-for="r in rows" :key="r.group || r.m.key">
              <tr v-if="r.group" class="grp"><td :colspan="chosen.length + 1">{{ t(`preset.${r.group}`) }}</td></tr>
              <tr v-else>
                <td class="k">{{ metricName(r.m) }}</td>
                <td v-for="(c, i) in r.cells" :key="i" class="num" :class="{ best: c.best }" :title="c.best ? t('cp.best') : ''">{{ c.text }}</td>
              </tr>
            </template>
          </tbody>
        </table>
      </div>
    </div>
  </section>
</template>

<style scoped>
.compare {
  display: grid;
  grid-template-columns: 270px minmax(0, 1fr) minmax(0, 1.15fr);
  grid-template-rows: minmax(0, 1fr);
  gap: var(--space);
}

.vacant .radar { grid-column: 2 / -1; }
.vacant .radar-host { visibility: hidden; }

.preview { width: 164px; }

.cover p {
  margin: 14px 0 20px;
  color: var(--text-2);
  font-size: 16px;
  font-weight: 600;
}

.quick .btn {
  height: 36px;
  background: var(--tint);
  color: var(--accent);
  font-weight: 600;
  box-shadow: none;
}

.quick .btn:hover { background: var(--accent); color: var(--on-primary); }

.picker {
  display: flex;
  flex-direction: column;
  gap: 10px;
  padding: 12px;
  overflow: hidden;
}

.picker header {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.chosen {
  display: grid;
  gap: 6px;
  margin: 0;
  padding: 0;
  list-style: none;
}

.chosen li {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 5px 4px 5px 10px;
  border: 1px solid color-mix(in srgb, var(--slot) 35%, transparent);
  animation: reveal 180ms var(--ease);
  border-radius: 9px;
  background: color-mix(in srgb, var(--slot) 8%, transparent);
}

.chosen li.ph {
  border: 1px dashed var(--line-2);
  background: none;
  padding: 8px 10px;
}

.chosen .icon-btn {
  width: 24px;
  height: 24px;
  margin-left: auto;
}

.swatch {
  display: inline-block;
  flex-shrink: 0;
  width: 9px;
  height: 9px;
  margin-right: 5px;
  border-radius: 3px;
  background: var(--slot);
}

.chosen .swatch {
  margin: 0;
}

.nm {
  display: flex;
  flex-direction: column;
  min-width: 0;
  line-height: 1.25;
}

.nm b {
  overflow: hidden;
  font-weight: 600;
  text-overflow: ellipsis;
  white-space: nowrap;
}

small {
  overflow: hidden;
  color: var(--text-3);
  font-size: 11px;
  font-weight: 400;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.list {
  flex: 1;
  min-height: 0;
  margin: 0 -4px;
  padding: 0 4px;
  overflow: auto;
  list-style: none;
}

.list li {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 5px 8px;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 130ms ease, color 130ms ease;
}

.list li:hover {
  background: var(--hover);
}

.list li.on {
  background: var(--tint);
  color: var(--accent);
}

.list li.off {
  opacity: 0.4;
  cursor: not-allowed;
}

.list .num {
  margin-left: auto;
  font-size: 11.5px;
}

.radar,
.detail {
  position: relative;
  display: flex;
  flex-direction: column;
  padding: 14px;
}

.radar h3,
.detail h3 {
  margin: 0 0 8px;
  color: var(--text-2);
  font-size: 13px;
  letter-spacing: .015em;
}

.radar-host {
  position: relative;
  flex: 1;
  min-height: 0;
}

.profiles {
  display: grid;
  gap: 6px;
  margin: 0;
  padding: 10px 2px 0;
  border-top: 1px solid var(--line);
  list-style: none;
  font-size: 12.5px;
}

.profiles li {
  display: flex;
  align-items: center;
  gap: 8px;
  white-space: nowrap;
}

.profiles b {
  flex-shrink: 0;
  max-width: 42%;
  overflow: hidden;
  text-overflow: ellipsis;
  font-weight: 600;
}

.profiles .up {
  color: var(--text-2);
  white-space: normal;
}

.profiles .up::before {
  content: '▲ ';
  color: var(--c-sniper);
  font-size: 10px;
}

.profiles .down {
  margin-left: auto;
  white-space: normal;
  color: var(--text-3);
}

.profiles .down::before {
  content: '▼ ';
  color: var(--c-shotgun);
  font-size: 10px;
}

.cover {
  position: absolute;
  inset: 14px;
  padding: 0;
  overflow: auto;
  height: auto;
  background: var(--panel);
}


.quick {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 8px;
}

.scroll {
  flex: 1;
  min-height: 0;
  overflow: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th {
  position: sticky;
  top: 0;
  z-index: 1;
  padding: 4px 8px 8px;
  background: var(--panel);
  font-size: 12px;
  font-weight: 650;
  text-align: right;
  vertical-align: bottom;
}

th small {
  display: block;
  max-width: 130px;
  margin-left: auto;
}

td {
  padding: 5px 8px;
  border-top: 1px solid var(--grid);
  text-align: right;
  white-space: nowrap;
}

th:first-child, td.k {
  position: sticky;
  left: 0;
  z-index: 1;
  background: var(--panel);
  box-shadow: 1px 0 var(--line);
}

th:first-child { z-index: 2; }

td.k {
  color: var(--text-2);
  text-align: left;
}

td.best {
  font-weight: 700;
  color: var(--accent);
  background: var(--tint);
}

tr.grp td {
  padding-block: 7px;
  background: var(--panel-2);
  border-top: 0;
  color: var(--text-3);
  font-size: 11px;
  font-weight: 650;
  letter-spacing: 0.06em;
  text-align: left;
  text-transform: uppercase;
}

@media (min-width: 901px) and (max-width: 1100px) and (min-height: 561px) {
  .compare {
    grid-template-columns: 240px minmax(0, 1fr);
    grid-template-rows: minmax(0, 1.2fr) minmax(0, 1fr);
  }

  .picker, .vacant .radar { grid-row: 1 / -1; }
  .compare:not(.vacant) .radar {
    display: grid;
    grid-template: auto minmax(0, 1fr) / minmax(0, 1fr) minmax(0, 1fr);
  }
  .radar h3 { grid-column: 1 / -1; }
  .profiles {
    align-self: center;
    max-height: 100%;
    padding: 0 0 0 10px;
    border-top: 0;
    border-left: 1px solid var(--line);
    overflow: auto;
  }
  .profiles li { flex-wrap: wrap; gap: 3px 6px; }
  .profiles .up { order: 1; width: 100%; }
  .profiles .down { font-size: 11px; }
}

@media (max-width: 900px), (max-height: 560px) {
  .compare {
    grid-template-columns: 1fr;
    grid-template-rows: none;
  }

  .vacant .radar { grid-column: auto; }
  .picker .list {
    flex: 0 1 auto;
    max-height: 260px;
  }

  .radar-host {
    height: 360px;
    flex: none;
  }
}

@media (max-width: 760px) {
  .picker .list {
    max-height: 220px;
  }

  .radar-host {
    height: 300px;
  }

  .profiles li {
    display: grid;
    grid-template-columns: 14px minmax(0, 1fr) auto;
    gap: 2px 6px;
    white-space: normal;
  }

  .profiles b { max-width: none; }
  .preview { width: 110px; }
  .profiles .up {
    grid-column: 2 / -1;
  }

  .profiles .down {
    grid-column: 3;
    grid-row: 1;
    margin-left: 0;
  }

  td.k {
    white-space: normal;
    min-width: 82px;
    max-width: 95px;
    font-size: 12px;
  }

  th, td { padding-inline: 6px; }
  th small {
    max-width: 80px;
  }
}
</style>
